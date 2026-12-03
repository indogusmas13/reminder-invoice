# Invoice Reminder D-3 & D+1 (Google Sheets → Telegram)

An n8n workflow that sends Telegram messages to customers about their unpaid invoices:

- **D-3**: 3 days before the due date
- **D+1**: 1 day after the due date

It runs every day at **09:00 (Asia/Jakarta)**.

```
Every Day 09:00 → Get Invoices → Filter D-3 / D+1 → Send Telegram
```

## Files

| File | Description |
|---|---|
| `workflow-reminder-invoice.json` | The n8n workflow, ready to import |
| `sample-invoices-sheet.csv` | Sample data showing the required sheet columns |

## Requirements

- An n8n instance (cloud or self-hosted)
- A Google account with Google Sheets
- A Telegram bot token (create one with [@BotFather](https://t.me/BotFather))

No n8n yet? See [Deploy n8n on a VPS](#deploy-n8n-on-a-vps) below.

## 1. Prepare the Google Sheet

1. Create a Google Sheet and name the tab **`Invoices`**.
2. Put these column names in the first row. They must match exactly, in lowercase:

| Column | Example | Notes |
|---|---|---|
| `invoice_no` | `INV-001` | Invoice number |
| `customer_name` | `Budi Santoso` | Name used in the greeting |
| `amount` | `1500000` | `1500000`, `1.500.000`, `Rp 1.500.000` and `IDR 1,500,000` all work |
| `due_date` | `2026-12-06` | `2026-12-06`, `06/12/2026`, `6-12-2026` and Sheets date cells all work. Slash dates are read as **day/month/year** |
| `status` | `unpaid` | Set to `paid` (or `lunas`) to stop the reminders |
| `telegram_chat_id` | `123456789` | The customer's Telegram chat ID |

You can import `sample-invoices-sheet.csv` (**File → Import** in Google Sheets) to start with sample rows.

## 2. Get the customers' Telegram chat IDs

A Telegram bot cannot send the first message: each customer has to start the chat.

1. Ask the customer to open your bot and send `/start`.
2. Open this URL in a browser, with your bot token in place of `<TOKEN>`:
   ```
   https://api.telegram.org/bot<TOKEN>/getUpdates
   ```
3. Find `"chat":{"id":123456789,...}` in the response and copy that number into `telegram_chat_id`.

## 3. Import the workflow into n8n

1. In n8n, go to **Workflows → Add workflow → ⋯ menu → Import from File**.
2. Select `workflow-reminder-invoice.json`.

## 4. Configure the nodes

### Get Invoices (Google Sheets)
1. Under **Credential**, create or select a Google Sheets OAuth2 credential.
2. In **Document**, replace `REPLACE_WITH_GOOGLE_SHEETS_URL` with the URL of your sheet.
3. Make sure **Sheet** is set to `Invoices`.

### Send Telegram
1. Under **Credential**, create a Telegram credential and paste your bot token from @BotFather.

### Every Day 09:00 (optional)
- To send at a different time, change **Trigger at Hour**.
- The timezone comes from **Workflow Settings → Timezone** (default `Asia/Jakarta`).

## 5. Test

1. Add two test rows with your own chat ID in `telegram_chat_id`:
   - one with `due_date` = **today + 3 days**, status `unpaid`
   - one with `due_date` = **yesterday**, status `unpaid`
2. Click **Execute Workflow**.
3. You should receive two Telegram messages. A row with status `paid` gets no message.

## 6. Activate

Turn on the **Active** toggle in the top right. From then on the workflow runs every day at 09:00.

## Sample messages

**D-3**
```
Hi Budi Santoso,

This is a friendly reminder that invoice INV-001 for IDR 1,500,000 is due on December 6, 2026 (in 3 days).

Please make the payment before the due date. If you have already paid, please disregard this message. Thank you.
```

**D+1**
```
Hi Siti Aminah,

Invoice INV-002 for IDR 750,000 is now past due (due date: December 2, 2026).

Please make the payment as soon as possible. If you have already paid, please disregard this message. Thank you.
```

To change the wording, edit the `message` text in the **Filter D-3 / D+1** Code node.

## How it works

- **Which rows are skipped:** rows with status `paid` or `lunas`, rows with no `due_date` or `telegram_chat_id`, and rows whose date cannot be read.
- **When a reminder is sent:** only when the due date is exactly 3 days ahead (D-3) or exactly 1 day past (D+1). Any other day sends nothing.
- **Failed sends:** if one message fails (wrong chat ID, or the customer blocked the bot), the others still go out. Failed items show up in the execution log.

## Deploy n8n on a VPS

> **Note:** This sets up a self-hosted n8n with Docker Compose and Caddy, which gives you automatic HTTPS. The workflow needs n8n running 24/7 because it fires on a daily schedule, and a laptop that sleeps or shuts down will miss the 09:00 run. A VPS solves that.

### What you need
- A VPS running Ubuntu 22.04/24.04, with at least **1 vCPU / 1 GB RAM** (2 GB recommended)
- A domain or subdomain, e.g. `n8n.yourdomain.com`
- Ports **80** and **443** open on the VPS firewall

### Step 1: Point the domain to the VPS
At your DNS provider, add an **A record**:

| Type | Name | Value |
|---|---|---|
| A | `n8n` | `<VPS_IP_ADDRESS>` |

Wait until `ping n8n.yourdomain.com` returns your VPS IP.

### Step 2: Install Docker
SSH into the VPS, then run:
```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
# log out and log back in so the group change takes effect
```

If you use UFW, allow SSH and web traffic:
```bash
sudo ufw allow OpenSSH
sudo ufw allow 80
sudo ufw allow 443
sudo ufw enable
```

### Step 3: Create the project files
```bash
mkdir -p ~/n8n && cd ~/n8n
```

Create **`.env`**, replacing the domain with your own:
```env
DOMAIN=n8n.yourdomain.com
TZ=Asia/Jakarta
# Generate with: openssl rand -hex 32. Keep it safe; it encrypts your saved credentials.
N8N_ENCRYPTION_KEY=put_a_long_random_string_here
```

Create **`docker-compose.yml`**:
```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    restart: unless-stopped
    environment:
      - N8N_HOST=${DOMAIN}
      - N8N_PORT=5678
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://${DOMAIN}/
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
      - GENERIC_TIMEZONE=${TZ}
      - TZ=${TZ}
    volumes:
      - n8n_data:/home/node/.n8n
      - ./workflows:/workflows

  caddy:
    image: caddy:2
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    environment:
      - DOMAIN=${DOMAIN}
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config

volumes:
  n8n_data:
  caddy_data:
  caddy_config:
```

Create **`Caddyfile`**:
```
{$DOMAIN} {
    reverse_proxy n8n:5678
}
```

### Step 4: Start n8n
```bash
docker compose up -d
docker compose logs -f n8n   # Ctrl+C to exit the logs
```

Open `https://n8n.yourdomain.com` and create the owner account. Caddy gets the SSL certificate automatically on the first visit.

### Step 5: Import this workflow
**Option A: from the n8n UI.** Follow [step 3 above](#3-import-the-workflow-into-n8n).

**Option B: from the command line.** Copy the file to the VPS, then import it:
```bash
# from your local machine
scp workflow-reminder-invoice.json user@<VPS_IP_ADDRESS>:~/n8n/workflows/

# on the VPS
cd ~/n8n
docker compose exec n8n n8n import:workflow --input=/workflows/workflow-reminder-invoice.json
```

Then [configure the nodes](#4-configure-the-nodes), [test](#5-test) and [activate](#6-activate) it.

### Google Sheets credential on a VPS
Self-hosted n8n needs your own Google OAuth client:
1. In [Google Cloud Console](https://console.cloud.google.com/), create a project and enable the **Google Sheets API** and the **Google Drive API**.
2. Under **APIs & Services → OAuth consent screen**, set it up and add your Google account as a test user.
3. Under **Credentials → Create Credentials → OAuth client ID**, choose type **Web application** and add this **Authorized redirect URI**:
   ```
   https://n8n.yourdomain.com/rest/oauth2-credential/callback
   ```
4. Paste the **Client ID** and **Client Secret** into the n8n Google Sheets credential and click **Sign in with Google**.

> Google OAuth only works over **HTTPS** with a real domain. It will not work with `http://<IP>:5678`.

### Maintenance

**Update n8n:**
```bash
cd ~/n8n
docker compose pull
docker compose up -d
```

**Back up your workflows and credentials:**
```bash
cd ~/n8n
docker compose exec n8n n8n export:workflow --all --output=/workflows/backup-workflows.json
docker compose exec n8n n8n export:credentials --all --output=/workflows/backup-credentials.json
```
The backups are saved in `~/n8n/workflows/`. The credentials export is encrypted with `N8N_ENCRYPTION_KEY`, so back up your `.env` too, and keep both private.

**Check that the schedule ran:** open **Executions** in n8n. There should be one run per day at 09:00.

### VPS checklist
- [ ] `docker compose ps` shows both `n8n` and `caddy` as **running**
- [ ] `https://n8n.yourdomain.com` opens with a valid padlock (HTTPS)
- [ ] Timezone is `Asia/Jakarta` in **Settings → Workflow Settings**
- [ ] The workflow is **Active**
- [ ] `.env` (and `N8N_ENCRYPTION_KEY`) is backed up somewhere safe

## Troubleshooting

| Problem | Likely cause |
|---|---|
| No messages sent | No invoice is exactly D-3 or D+1 today. Check `due_date` and `status` |
| `Bad Request: chat not found` | Wrong `telegram_chat_id`, or the customer never sent `/start` to the bot |
| `Forbidden: bot was blocked by the user` | The customer blocked the bot |
| Amount shows `IDR 0` | `amount` is empty or has no digits |
| Date is off by a day or month | Use `YYYY-MM-DD`. Slash dates are read as day/month/year, not month/day/year |
| Reminders sent twice | The workflow was imported twice and both copies are active. Deactivate one |
| (VPS) Runs at the wrong hour | `GENERIC_TIMEZONE` / `TZ` is not set in `.env`, or the workflow timezone is not `Asia/Jakarta` |
| (VPS) SSL / site does not open | DNS has not reached the VPS yet, or ports 80 and 443 are closed. Check `docker compose logs caddy` |
| (VPS) Google sign-in fails with `redirect_uri_mismatch` | The redirect URI in Google Cloud does not exactly match `https://<domain>/rest/oauth2-credential/callback` |
| (VPS) Credentials stop working after a reinstall | `N8N_ENCRYPTION_KEY` changed. Restore the original value from your `.env` backup |
