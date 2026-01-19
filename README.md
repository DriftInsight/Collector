# DriftInsight Collector

A GitHub Action that collects AI usage data from OpenAI and Anthropic and syncs it to DriftInsight for cost monitoring and drift detection.

## Quick Start

Add this workflow to your repository:

```yaml
# .github/workflows/driftinsight.yml
name: DriftInsight Usage Sync
on:
  schedule:
    - cron: '0 * * * *'  # Every hour
  workflow_dispatch:      # Manual trigger for testing

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: driftinsight/collector@v1
        with:
          providers: openai,anthropic
          openai_admin_key: ${{ secrets.OPENAI_ADMIN_KEY }}
          anthropic_admin_key: ${{ secrets.ANTHROPIC_ADMIN_KEY }}
          driftinsight_token: ${{ secrets.DRIFTINSIGHT_TOKEN }}
```

## Setup

### 1. Get Your DriftInsight Token

1. Sign in at [driftinsight.dev](https://driftinsight.dev)
2. Go to Account → API Token
3. Copy your token (starts with `di_`)

### 2. Get Your Provider Admin Keys

**OpenAI:**
1. Go to [platform.openai.com/organization/admin-keys](https://platform.openai.com/organization/admin-keys)
2. Create a new Admin Key
3. Key should start with `sk-admin-`

**Anthropic:**
1. Go to [console.anthropic.com/settings/admin-keys](https://console.anthropic.com/settings/admin-keys)
2. Create a new Admin Key
3. Key should start with `sk-ant-admin`

> ⚠️ **Important:** Regular API keys (without `-admin-`) cannot access usage data.

### 3. Add Secrets to Your Repository

1. Go to your repo → Settings → Secrets → Actions
2. Add these secrets:
   - `DRIFTINSIGHT_TOKEN` - Your DriftInsight token
   - `OPENAI_ADMIN_KEY` - Your OpenAI Admin Key (if using OpenAI)
   - `ANTHROPIC_ADMIN_KEY` - Your Anthropic Admin Key (if using Anthropic)

### 4. Create the Workflow

Create `.github/workflows/driftinsight.yml` with the content from Quick Start above.

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `providers` | No | `openai,anthropic` | Comma-separated: `openai`, `anthropic`, or both |
| `openai_admin_key` | Conditional | - | Required if `openai` is in providers. Pass via `${{ secrets.* }}` |
| `anthropic_admin_key` | Conditional | - | Required if `anthropic` is in providers. Pass via `${{ secrets.* }}` |
| `driftinsight_token` | Yes | - | Your DriftInsight API token. Pass via `${{ secrets.* }}` |
| `days_back` | No | `1` | Days back to collect (1 = yesterday, max 30) |

## Outputs

| Output | Description |
|--------|-------------|
| `providers_synced` | Number of providers successfully synced |
| `total_cost_usd` | Total cost synced (USD) |
| `total_requests` | Total API requests synced |

## Examples

### OpenAI Only

```yaml
- uses: driftinsight/collector@v1
  with:
    providers: openai
    openai_admin_key: ${{ secrets.OPENAI_ADMIN_KEY }}
    driftinsight_token: ${{ secrets.DRIFTINSIGHT_TOKEN }}
```

### Anthropic Only

```yaml
- uses: driftinsight/collector@v1
  with:
    providers: anthropic
    anthropic_admin_key: ${{ secrets.ANTHROPIC_ADMIN_KEY }}
    driftinsight_token: ${{ secrets.DRIFTINSIGHT_TOKEN }}
```

### Daily Sync (instead of hourly)

```yaml
on:
  schedule:
    - cron: '0 6 * * *'  # Every day at 6am UTC
```

### Backfill Last 7 Days

```yaml
jobs:
  backfill:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        days_back: [1, 2, 3, 4, 5, 6, 7]
    steps:
      - uses: driftinsight/collector@v1
        with:
          providers: openai,anthropic
          openai_admin_key: ${{ secrets.OPENAI_ADMIN_KEY }}
          anthropic_admin_key: ${{ secrets.ANTHROPIC_ADMIN_KEY }}
          driftinsight_token: ${{ secrets.DRIFTINSIGHT_TOKEN }}
          days_back: ${{ matrix.days_back }}
```

## Troubleshooting

### "Authentication failed" Error

- Verify your token/key is correct
- Ensure you're using an **Admin Key** (not a regular API key)
- Check that the secret is properly set in GitHub

### "No data collected" Error

- Verify you had API usage on the day being synced
- Check that your Admin Key has the correct permissions
- Try running the workflow manually with `workflow_dispatch`

### Rate Limiting

The collector automatically retries with exponential backoff if rate-limited. If issues persist:
- Reduce sync frequency (e.g., every 6 hours instead of hourly)
- Check your provider's rate limits

## Development

```bash
# Install dependencies
npm install

# Build
npm run build

# Type check
npm run typecheck

# Test
npm test
```

## License

MIT
