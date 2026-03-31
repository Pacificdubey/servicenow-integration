# ServiceNow + GitHub Actions — Production Deployment Approval

Complete setup guide for integrating ServiceNow with GitHub Actions for production deployment approvals. When a deployment is triggered, a Change Request (CHR) is automatically created in ServiceNow and assigned to the correct team(s) based on what changed. The deployment only proceeds when all required teams have approved.

---

## How It Works

```
workflow_dispatch triggered (environment=prod, release_tag=v1.x.x)
        │
        ▼
cd.yml calls servicenow-change.yml (reusable)
        │
        ▼
Detects changed files between previous tag and current tag
        ├── db/ or migrations/ changed → db-team required
        ├── api/ changed               → api-team required
        └── both changed               → both teams required
        │
        ▼
Creates ONE Change Request in ServiceNow
        ├── If one team  → CHR assigned to that team
        └── If two teams → CHR assigned to first team
                           second team added as additional approver
        │
        ▼
ServiceNow notifies team members via email
Any ONE member per team approves in ServiceNow
        │
        ▼
GitHub Actions polls every 30s
        ├── All approved → deployment proceeds ✅
        └── Any rejected → deployment blocked ❌
```

---

## Prerequisites

- ServiceNow Developer Instance (free at developer.servicenow.com)
- GitHub repository with Actions enabled
- Admin access to both ServiceNow and GitHub

---

## Part 1 — ServiceNow Setup

### Step 1 — Create API User

This is the service account GitHub Actions uses to call ServiceNow.

1. Go to your ServiceNow instance → **Filter Navigator** → type `Users`
2. Click **Users** under User Administration → click **New**
3. Fill in:

| Field | Value |
|-------|-------|
| User ID | `github-actions-api` |
| First Name | `GitHub` |
| Last Name | `Actions` |
| Password | set a strong password — you will need this later |
| Active | checked |

4. Click **Submit**
5. Open the user record → scroll to **Roles** tab → click **Edit**
6. Add these roles: `itil`, `rest_service`, `rest_api_explorer`
7. Click **Save**

---

### Step 2 — Create Approval Groups

Create one group per team that will approve deployments.

1. **Filter Navigator** → type `Groups` → click **Groups** under User Administration
2. Click **New** → fill in:

| Field | Value |
|-------|-------|
| Name | `db-team` |

3. Click **Submit**
4. Open the group → scroll to **Members** tab → click **Edit** → add relevant users → **Save**
5. Repeat for `api-team`
6. Repeat for `platform-team` (this is the fallback group)

> Group names are case sensitive and must exactly match what you configure in the GitHub workflow.

---

### Step 3 — Create the Scripted REST API

This creates the API endpoints that GitHub Actions calls.

1. **Filter Navigator** → type `Scripted REST APIs`
2. Click **Scripted REST APIs** under System Web Services → click **New**
3. Fill in:

| Field | Value |
|-------|-------|
| Name | `GitHub Deployment API` |
| API ID | `github_deployment_api` |
| Default ACL | select `Deployment Pipeline APIs` (or any available option) |

4. Click **Submit**
5. After saving note the **Base API Path** shown at the top — it looks like `/api/1960178/github_deployment_api` — copy this value, you will need it in Step 6

---

### Step 4 — Add Resource: Create Change Request

1. On the API record scroll to **Resources** tab → click **New**
2. Fill in:

| Field | Value |
|-------|-------|
| Name | `createChange` |
| HTTP Method | `POST` |
| Relative Path | `/create` |

3. Clear the Script field completely and paste this:

```javascript
(function process(request, response) {

  var body = request.body.data || request.body;

  if (!body || !body.release_version || !body.repo_name) {
    response.setStatus(400);
    response.setBody({ success: false, message: 'Missing required fields' });
    return;
  }

  var changeType     = body.change_type || 'api';
  var releaseVersion = body.release_version;
  var repoName       = body.repo_name;
  var description    = body.description || 'Production deployment via GitHub Actions';

  var groupsRaw = body.assignment_groups ||
                  ((changeType === 'db') ? 'db-team' : 'api-team');

  var groupNames = groupsRaw.split(',');

  var validGroups = [];
  for (var i = 0; i < groupNames.length; i++) {
    var name = groupNames[i].trim();
    if (!name) continue;

    var grp = new GlideRecord('sys_user_group');
    grp.addQuery('name', name);
    grp.query();

    if (!grp.next()) {
      response.setStatus(400);
      response.setBody({ success: false, message: 'Invalid group: ' + name });
      return;
    }

    validGroups.push({
      name: name,
      sys_id: grp.sys_id.toString()
    });
  }

  if (validGroups.length === 0) {
    response.setStatus(400);
    response.setBody({ success: false, message: 'No valid groups provided' });
    return;
  }

  var gr = new GlideRecord('change_request');
  gr.initialize();
  gr.short_description = 'Prod Deployment: ' + repoName + ' ' + releaseVersion;
  gr.description       = description;
  gr.category          = 'Software';
  gr.type              = 'normal';
  gr.state             = -4;
  gr.priority          = 3;
  gr.risk              = (changeType === 'db' || changeType === 'db_and_api') ? 2 : 3;
  gr.assignment_group  = validGroups[0].sys_id;

  var grUser = new GlideRecord('sys_user');
  grUser.addQuery('user_name', 'github-actions-api');
  grUser.query();
  if (grUser.next()) gr.requested_by = grUser.sys_id;

  gr.work_notes =
    'GitHub Actions deployment\nRepo: ' + repoName +
    '\nVersion: ' + releaseVersion +
    '\nChange Type: ' + changeType +
    '\nApproval Groups: ' + groupsRaw;

  var sysId = gr.insert();

  if (!sysId) {
    response.setStatus(500);
    response.setBody({ success: false, message: 'Failed to create change request' });
    return;
  }

  // Wait for ServiceNow policy to create auto approvals
  gs.sleep(2000);

  // Collect groups already covered by ServiceNow policy
  var existingGroupIds = [];

  var existingAppr = new GlideRecord('sysapproval_approver');
  existingAppr.addQuery('sysapproval', sysId);
  existingAppr.query();
  while (existingAppr.next()) {
    var agid = existingAppr.getValue('assignment_group');
    if (agid && existingGroupIds.indexOf(agid) === -1) {
      existingGroupIds.push(agid);
    }
  }

  var existingGrpAppr = new GlideRecord('sysapproval_group');
  existingGrpAppr.addQuery('parent', sysId);
  existingGrpAppr.query();
  while (existingGrpAppr.next()) {
    var ggid = existingGrpAppr.getValue('assignment_group');
    if (ggid && existingGroupIds.indexOf(ggid) === -1) {
      existingGroupIds.push(ggid);
    }
  }

  // Add additional groups not already covered
  var added = [];

  for (var j = 0; j < validGroups.length; j++) {
    var g = validGroups[j];

    if (existingGroupIds.indexOf(g.sys_id) !== -1) {
      added.push(g.name + '(policy)');
      continue;
    }

    var grpAppr = new GlideRecord('sysapproval_group');
    grpAppr.initialize();
    grpAppr.parent           = sysId;
    grpAppr.assignment_group = g.sys_id;
    grpAppr.approval         = 'requested';
    grpAppr.wait_for         = 'any';
    grpAppr.source_table     = 'change_request';

    var grpApprId = grpAppr.insert();
    if (grpApprId) {
      added.push(g.name);
    }
  }

  var grResult = new GlideRecord('change_request');
  grResult.get(sysId);

  response.setStatus(200);
  response.setBody({
    success: true,
    change_id: sysId.toString(),
    change_number: grResult.number.toString(),
    assignment_group: grResult.assignment_group.getDisplayValue(),
    approval_groups: added.join(','),
    message: 'CHR created — one approval required per group'
  });

})(request, response);
```

4. Click **Submit**

---

### Step 5 — Add Resource: Get Status

1. Back on the API record → **Resources** tab → click **New**
2. Fill in:

| Field | Value |
|-------|-------|
| Name | `getStatus` |
| HTTP Method | `GET` |
| Relative Path | `/status/{change_id}` |

3. Clear the Script field and paste this:

```javascript
(function process(request, response) {
  var changeId = request.pathParams.change_id;

  if (!changeId) {
    response.setStatus(400);
    response.setBody({ success: false, message: 'change_id is required' });
    return;
  }

  var gr = new GlideRecord('change_request');
  if (!gr.get(changeId)) {
    response.setStatus(404);
    response.setBody({ success: false, message: 'Change request not found' });
    return;
  }

  response.setStatus(200);
  response.setBody({
    success: true,
    change_id: changeId,
    change_number: gr.number.toString(),
    state: gr.state.toString(),
    state_label: gr.state.getDisplayValue(),
    approval: gr.approval.toString(),
    assignment_group: gr.assignment_group.getDisplayValue()
  });

})(request, response);
```

4. Click **Submit**

---

### Step 6 — Note Your Base API Path

Go back to the main **GitHub Deployment API** record. At the top you will see:

```
Base API Path: /api/1960178/github_deployment_api
```

Copy this path. You will update the GitHub workflow with it in Part 2 Step 5.

---

### Step 7 — Remove CAB Approval from Normal Change Policy

> **Important:** By default ServiceNow's Normal Change Policy requires CAB (Change Advisory Board) approval for all normal changes. This means every deployment would need CAB sign-off in addition to your team approval. Follow these steps to remove CAB.

1. **Filter Navigator** → type `Change Approval Policy Builder`
2. Click on **Normal Change Policy**
3. You will see a decision table with these rows:

| Name | Active |
|------|--------|
| Requires CAB Approval | true |
| Low Risk Manager approval | true |
| Assess Technical Approvals | true |

4. Click on the **Requires CAB Approval** row
5. Find the **Active** checkbox → uncheck it → set to **false**
6. Click **Save** or **Update**

> After this, deployments only require approval from the assigned team — no CAB involvement.

---

### Step 8 — Test the API

1. **Filter Navigator** → type `REST API Explorer`
2. Select API: **GitHub Deployment API** → resource: **createChange**
3. Test with single group:

```json
{
  "change_type": "api",
  "release_version": "v1.0.0",
  "repo_name": "your-org/your-repo",
  "assignment_groups": "api-team"
}
```

4. Test with multiple groups:

```json
{
  "change_type": "db_and_api",
  "release_version": "v1.0.0",
  "repo_name": "your-org/your-repo",
  "assignment_groups": "db-team,api-team"
}
```

5. Open the created CHR → check **Approvers** tab — you should see members from both groups with **one approval required per group**

---

## Part 2 — GitHub Setup

### Step 1 — Add GitHub Secrets

Go to your GitHub repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**

| Secret Name | Value |
|-------------|-------|
| `SNOW_INSTANCE` | your instance ID e.g. `dev123456` — just the ID from `dev123456.service-now.com` |
| `SNOW_USERNAME` | `admin` or `github-actions-api` |
| `SNOW_PASSWORD` | the password for the above user |

---

### Step 2 — Create GitHub Environment

1. Repo → **Settings** → **Environments** → **New environment**
2. Name: `prod`
3. Optionally add required reviewers as a secondary gate
4. Click **Save protection rules**

---

### Step 3 — Add CODEOWNERS File

Create `.github/CODEOWNERS`:

```
# Default fallback
*                           @global-data-analytics/platform-team

# API changes
api/                        @global-data-analytics/data-github_admin

# DB changes
db/                         @prashant-dubey_mcdcorp
migrations/                 @prashant-dubey_mcdcorp
```

---

### Step 4 — Add Workflow Files

#### `.github/workflows/servicenow-change.yml`

```yaml
name: ServiceNow - Change Request Gate

on:
  workflow_call:
    inputs:
      release_version:
        required: true
        type: string
    outputs:
      change_numbers:
        value: ${{ jobs.change-gate.outputs.change_numbers }}
      approval_status:
        value: ${{ jobs.change-gate.outputs.approval_status }}
      change_type:
        value: ${{ jobs.change-gate.outputs.change_type }}
    secrets:
      SNOW_INSTANCE:
        required: true
      SNOW_USERNAME:
        required: true
      SNOW_PASSWORD:
        required: true

jobs:
  change-gate:
    name: "ServiceNow Change Gate"
    runs-on: ubuntu-latest
    timeout-minutes: 480
    outputs:
      change_numbers: ${{ steps.create-change.outputs.change_numbers }}
      approval_status: ${{ steps.poll-approval.outputs.approval_status }}
      change_type: ${{ steps.detect.outputs.change_type }}

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Detect Change Type
        id: detect
        run: |
          VERSION="${{ inputs.release_version }}"
          PREV_TAG=$(git tag --sort=-version:refname | grep -v "^${VERSION}$" | head -1)

          if [ -z "$PREV_TAG" ]; then
            PREV_TAG=$(git rev-list --max-parents=0 HEAD)
          fi

          CHANGED_FILES=$(git diff --name-only $PREV_TAG $VERSION)

          echo "Changed files:"
          echo "$CHANGED_FILES"

          DB=false
          API=false

          if echo "$CHANGED_FILES" | grep -qiE "migrations/|^db/|\.sql$|flyway|liquibase|alembic"; then
            DB=true
            echo "DB change detected"
          fi

          if echo "$CHANGED_FILES" | grep -qiE "^api/|src/api/|controllers/|routes/|handlers/"; then
            API=true
            echo "API change detected"
          fi

          GROUPS=""
          CHANGE_TYPE=""

          if [ "$DB" = "true" ] && [ "$API" = "true" ]; then
            GROUPS="db-team,api-team"
            CHANGE_TYPE="db_and_api"
          elif [ "$DB" = "true" ]; then
            GROUPS="db-team"
            CHANGE_TYPE="db"
          elif [ "$API" = "true" ]; then
            GROUPS="api-team"
            CHANGE_TYPE="api"
          else
            GROUPS="api-team"
            CHANGE_TYPE="api"
          fi

          echo "groups=${GROUPS}" >> $GITHUB_OUTPUT
          echo "change_type=${CHANGE_TYPE}" >> $GITHUB_OUTPUT
          echo "Groups: ${GROUPS}"

      - name: Create ServiceNow Change Request
        id: create-change
        env:
          SNOW_INSTANCE: ${{ secrets.SNOW_INSTANCE }}
          SNOW_USERNAME: ${{ secrets.SNOW_USERNAME }}
          SNOW_PASSWORD: ${{ secrets.SNOW_PASSWORD }}
        run: |
          SNOW_BASE_URL="https://${SNOW_INSTANCE}.service-now.com"
          CHANGE_TYPE="${{ steps.detect.outputs.change_type }}"
          ALL_GROUPS="${{ steps.detect.outputs.groups }}"
          REPO="${{ github.repository }}"
          RUN_URL="${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"

          PAYLOAD=$(cat <<EOF
          {
            "change_type": "${CHANGE_TYPE}",
            "release_version": "${{ inputs.release_version }}",
            "repo_name": "${REPO}",
            "assignment_groups": "${ALL_GROUPS}",
            "description": "Production deployment via GitHub Actions\nRepo: ${REPO}\nVersion: ${{ inputs.release_version }}\nApproval Groups: ${ALL_GROUPS}\nRun: ${RUN_URL}"
          }
          EOF
          )

          RESPONSE=$(curl -s -w "\n%{http_code}" \
            -X POST \
            -H "Content-Type: application/json" \
            -H "Accept: application/json" \
            -u "${SNOW_USERNAME}:${SNOW_PASSWORD}" \
            "${SNOW_BASE_URL}/api/1960178/github_deployment_api/create" \
            -d "${PAYLOAD}")

          HTTP_CODE=$(echo "$RESPONSE" | tail -n1)
          BODY=$(echo "$RESPONSE" | sed '$d')

          echo "HTTP: $HTTP_CODE | Body: $BODY"

          if [ "$HTTP_CODE" != "200" ]; then
            echo "❌ Failed to create CHR. HTTP: $HTTP_CODE"
            exit 1
          fi

          CHANGE_ID=$(echo "$BODY" | python3 -c "import sys,json; print(json.load(sys.stdin)['result']['change_id'])")
          CHANGE_NUMBER=$(echo "$BODY" | python3 -c "import sys,json; print(json.load(sys.stdin)['result']['change_number'])")

          echo "change_id=${CHANGE_ID}" >> $GITHUB_OUTPUT
          echo "change_numbers=${CHANGE_NUMBER}" >> $GITHUB_OUTPUT

          echo "✅ Created: ${CHANGE_NUMBER} — approval required from: ${ALL_GROUPS}"

          echo "## ServiceNow Change Request" >> $GITHUB_STEP_SUMMARY
          echo "| Field | Value |" >> $GITHUB_STEP_SUMMARY
          echo "|-------|-------|" >> $GITHUB_STEP_SUMMARY
          echo "| Number | ${CHANGE_NUMBER} |" >> $GITHUB_STEP_SUMMARY
          echo "| Approval Groups | ${ALL_GROUPS} |" >> $GITHUB_STEP_SUMMARY
          echo "| Release | ${{ inputs.release_version }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Link | [Open](${SNOW_BASE_URL}/nav_to.do?uri=change_request.do?sys_id=${CHANGE_ID}) |" >> $GITHUB_STEP_SUMMARY
          echo "" >> $GITHUB_STEP_SUMMARY
          echo "> ⏳ Waiting for ALL groups to approve: **${ALL_GROUPS}**" >> $GITHUB_STEP_SUMMARY

      - name: Poll for Approval
        id: poll-approval
        env:
          SNOW_INSTANCE: ${{ secrets.SNOW_INSTANCE }}
          SNOW_USERNAME: ${{ secrets.SNOW_USERNAME }}
          SNOW_PASSWORD: ${{ secrets.SNOW_PASSWORD }}
        run: |
          SNOW_BASE_URL="https://${SNOW_INSTANCE}.service-now.com"
          CHANGE_ID="${{ steps.create-change.outputs.change_id }}"
          CHANGE_NUMBER="${{ steps.create-change.outputs.change_numbers }}"

          ATTEMPT=0
          MAX_ATTEMPTS=960

          echo "⏳ Polling every 30s for ${CHANGE_NUMBER}..."

          while [ $ATTEMPT -lt $MAX_ATTEMPTS ]; do
            ATTEMPT=$((ATTEMPT + 1))
            ELAPSED_MIN=$(( (ATTEMPT * 30) / 60 ))

            RESPONSE=$(curl -s -w "\n%{http_code}" \
              -X GET \
              -H "Accept: application/json" \
              -u "${SNOW_USERNAME}:${SNOW_PASSWORD}" \
              "${SNOW_BASE_URL}/api/1960178/github_deployment_api/status/${CHANGE_ID}")

            HTTP_CODE=$(echo "$RESPONSE" | tail -n1)
            BODY=$(echo "$RESPONSE" | sed '$d')

            if [ "$HTTP_CODE" != "200" ]; then
              echo "[${ATTEMPT}] HTTP ${HTTP_CODE} — retrying..."
              sleep 30
              continue
            fi

            APPROVAL=$(echo "$BODY" | python3 -c "import sys,json; print(json.load(sys.stdin)['result'].get('approval',''))")
            STATE=$(echo "$BODY" | python3 -c "import sys,json; print(json.load(sys.stdin)['result'].get('state_label',''))")

            echo "[${ATTEMPT} | ${ELAPSED_MIN}m] State: ${STATE} | Approval: ${APPROVAL}"

            if [ "$APPROVAL" = "approved" ]; then
              echo "✅ ALL groups APPROVED after ${ELAPSED_MIN}m"
              echo "approval_status=approved" >> $GITHUB_OUTPUT
              echo "## ✅ Approved after ${ELAPSED_MIN} minutes" >> $GITHUB_STEP_SUMMARY
              exit 0
            fi

            if [ "$APPROVAL" = "rejected" ]; then
              echo "❌ REJECTED after ${ELAPSED_MIN}m"
              echo "approval_status=rejected" >> $GITHUB_OUTPUT
              echo "## ❌ Rejected after ${ELAPSED_MIN} minutes" >> $GITHUB_STEP_SUMMARY
              exit 1
            fi

            sleep 30
          done

          echo "❌ TIMEOUT after 480 minutes"
          echo "approval_status=timeout" >> $GITHUB_OUTPUT
          exit 1
```

#### `.github/workflows/cd.yml`

```yaml
name: Deploy Workflow

on:
  workflow_dispatch:
    inputs:
      environment:
        required: true
        default: prod
        type: choice
        options:
          - dev
          - staging
          - prod
      release_tag:
        required: true
        description: "Release tag to deploy (e.g. v1.2.0)"

concurrency:
  group: deploy-${{ inputs.environment }}
  cancel-in-progress: false

permissions:
  contents: read
  deployments: write

jobs:
  servicenow-gate:
    name: "ServiceNow Gate"
    if: inputs.environment == 'prod'
    uses: ./.github/workflows/servicenow-change.yml
    with:
      release_version: ${{ inputs.release_tag }}
    secrets:
      SNOW_INSTANCE: ${{ secrets.SNOW_INSTANCE }}
      SNOW_USERNAME: ${{ secrets.SNOW_USERNAME }}
      SNOW_PASSWORD: ${{ secrets.SNOW_PASSWORD }}

  deploy:
    name: "Deploy to ${{ inputs.environment }}"
    needs: servicenow-gate
    if: |
      always() &&
      (
        needs.servicenow-gate.result == 'success' ||
        needs.servicenow-gate.result == 'skipped'
      )
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          ref: ${{ inputs.release_tag }}

      - name: Run DB Migrations
        if: needs.servicenow-gate.outputs.change_type == 'db' || needs.servicenow-gate.outputs.change_type == 'db_and_api'
        run: |
          echo "Running DB migrations..."
          # npx prisma migrate deploy
          # alembic upgrade head

      - name: Deploy Application
        run: |
          echo "Deploying ${{ inputs.release_tag }} to ${{ inputs.environment }}..."
          # your deploy command here
          echo "✅ Deployed"

      - name: Health Check
        run: |
          echo "Running health checks..."
          # curl -f https://your-app.com/health

      - name: Summary
        run: |
          echo "## Deployed to ${{ inputs.environment }}" >> $GITHUB_STEP_SUMMARY
          echo "| Field | Value |" >> $GITHUB_STEP_SUMMARY
          echo "|-------|-------|" >> $GITHUB_STEP_SUMMARY
          echo "| Release | ${{ inputs.release_tag }} |" >> $GITHUB_STEP_SUMMARY
          echo "| Environment | ${{ inputs.environment }} |" >> $GITHUB_STEP_SUMMARY
          echo "| CHR | ${{ needs.servicenow-gate.outputs.change_numbers }} |" >> $GITHUB_STEP_SUMMARY

  blocked:
    name: "Blocked"
    needs: servicenow-gate
    if: needs.servicenow-gate.outputs.approval_status != 'approved' && needs.servicenow-gate.result != 'skipped'
    runs-on: ubuntu-latest
    steps:
      - run: |
          echo "❌ Deployment blocked: ${{ needs.servicenow-gate.outputs.approval_status }}"
          exit 1
```

---

### Step 5 — Update the API URL in the Workflow

In `servicenow-change.yml` find this line in both the **Create** and **Poll** steps and replace `1960178` with your actual namespace from the Base API Path:

```bash
# Before
"${SNOW_BASE_URL}/api/1960178/github_deployment_api/create"

# After — use your actual path
"${SNOW_BASE_URL}/api/YOUR_NAMESPACE/github_deployment_api/create"
```

---

## Part 3 — How Approvers Action a Request

When a deployment is triggered, team members receive an email from ServiceNow. To approve:

1. Log into ServiceNow
2. **Filter Navigator** → type `My Approvals` → click **My Approvals**
3. Find the Change Request (e.g. `CHG0030001`) → open it
4. Review the details — repo, version, groups, GitHub run link
5. Click **Approve** or **Reject** at the top of the record

GitHub Actions detects the decision within 30 seconds.

> Only ONE member per group needs to approve. When one member approves, other members of the same group are automatically marked `No Longer Required` by ServiceNow.

---

## Part 4 — Onboarding a New Team

### ServiceNow Admin
1. **Groups** → create a new group → add team members

### Platform Team
Update detection logic in `servicenow-change.yml`:

```bash
# Add new folder detection
if echo "$CHANGED_FILES" | grep -qiE "^new-folder/"; then
  NEW_TEAM=true
fi

# Add to groups
if [ "$NEW_TEAM" = "true" ]; then
  if [ -z "$GROUPS" ]; then
    GROUPS="new-team"
  else
    GROUPS="${GROUPS},new-team"
  fi
fi
```

---

## File Structure

```
your-repo/
└── .github/
    ├── CODEOWNERS
    └── workflows/
        ├── cd.yml
        └── servicenow-change.yml
```

---

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| HTTP 403 on API call | API user missing roles | Add `rest_service` role to user |
| CAB approval required | CAB row still active | Deactivate **Requires CAB Approval** in Normal Change Policy |
| Only one team in approvers | Timing issue | Verify `gs.sleep(2000)` is in createChange script |
| Group not found error | Name mismatch | Group names are case sensitive |
| Approval never detected | Wrong API URL | Verify Base API Path in workflow matches ServiceNow |
| Timeout after 8 hours | No one approved | Check ServiceNow My Approvals |

---

## Summary Checklist

### ServiceNow (one time)
- [ ] Create `github-actions-api` user with roles `itil`, `rest_service`, `rest_api_explorer`
- [ ] Create `db-team` group with members
- [ ] Create `api-team` group with members
- [ ] Create `platform-team` group with members (fallback)
- [ ] Create Scripted REST API with `createChange` (POST) and `getStatus` (GET) resources
- [ ] Note the Base API Path
- [ ] Deactivate **Requires CAB Approval** row in Normal Change Policy

### GitHub (one time)
- [ ] Add secrets: `SNOW_INSTANCE`, `SNOW_USERNAME`, `SNOW_PASSWORD`
- [ ] Create `prod` environment
- [ ] Add `.github/CODEOWNERS`
- [ ] Add `.github/workflows/servicenow-change.yml`
- [ ] Add `.github/workflows/cd.yml`
- [ ] Update API URL in both workflow steps with your Base API Path

### Per deployment (automatic)
- [ ] Trigger `cd.yml` via `workflow_dispatch` with `environment=prod` and `release_tag`
- [ ] ServiceNow CHR created automatically
- [ ] Team member approves in **My Approvals** in ServiceNow
- [ ] Deployment proceeds automatically
