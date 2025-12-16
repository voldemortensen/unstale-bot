# Unstale Bot

A GitHub Action that automatically comments on your stale issues to keep them active.

## How it works

This action:
1. Runs daily at 9 AM UTC (and can be triggered manually)
2. Searches for all open issues you've created across GitHub that have been labeled as "stale"
3. Automatically comments on those issues to prevent them from being closed by stale bots

## Setup

### 1. Create a Personal Access Token (PAT)

This is required to comment on issues across all your repositories:

1. Go to GitHub Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click "Generate new token" → "Generate new token (classic)"
3. Give it a name like "Unstale Bot"
4. Set expiration (recommend "No expiration" or 1 year)
5. Select scopes:
   - ✅ `public_repo` (if you only want to unstale issues in public repos)
   - ✅ `repo` (if you want to include private repos too)
6. Click "Generate token" and copy the token

### 2. Add the token to your repository

1. Push this repository to GitHub first
2. Go to your repository Settings → Secrets and variables → Actions
3. Click "New repository secret"
4. Name: `PAT_TOKEN`
5. Value: Paste your PAT
6. Click "Add secret"

### 3. Start using the bot

- The workflow will automatically run on the schedule
- You can also trigger it manually from the Actions tab

## Configuration

### Adjusting the schedule

Edit `.github/workflows/unstale-issues.yml` and modify the cron expression:

```yaml
schedule:
  - cron: '0 9 * * *'  # Daily at 9 AM UTC
```

Common schedules:
- Every 6 hours: `'0 */6 * * *'`
- Twice daily: `'0 9,21 * * *'`
- Weekly: `'0 9 * * 1'`

### Customizing the comment

Change the `body` field in the workflow:

```javascript
body: 'Still relevant, keeping this issue active.'
```

### Adding more stale label variants

Edit the `staleLabels` array:

```javascript
const staleLabels = ['stale', 'Stale', 'stale-bot', 'inactive'];
```

## Manual trigger

Go to the Actions tab in your repository and run the workflow manually using the "Run workflow" button.

## Permissions

The workflow uses a Personal Access Token (PAT) with `public_repo` or `repo` scope to comment on issues across all your repositories. The PAT is stored securely as a repository secret.
