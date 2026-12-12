# StreamVerseBot

**Telegram media indexing, deep-link delivery, and backup publishing.**

StreamVerseBot is a Python application for managing a searchable media catalogue inside Telegram forum groups. It watches configured administrator posts, groups related uploads, builds index messages, stores delivery metadata in MongoDB Atlas, and provides controlled file delivery through Telegram deep links.

It also includes a guided publishing workflow, backup-group publishing, optional disaster-recovery mirrors, and a lightweight Flask health server for Render deployments.

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.13.5-3776AB?logo=python&logoColor=white" alt="Python 3.13.5" />
  <img src="https://img.shields.io/badge/Telegram-Bot-26A5E4?logo=telegram&logoColor=white" alt="Telegram Bot" />
  <img src="https://img.shields.io/badge/Database-MongoDB%20Atlas-47A248?logo=mongodb&logoColor=white" alt="MongoDB Atlas" />
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License" />
</p>

---

## Contents

- [Capabilities](#capabilities)
- [How it works](#how-it-works)
- [Technology](#technology)
- [Repository layout](#repository-layout)
- [Requirements](#requirements)
- [Local development](#local-development)
- [Configuration](#configuration)
- [Telegram setup](#telegram-setup)
- [MongoDB setup](#mongodb-setup)
- [Administrator commands](#administrator-commands)
- [Health checks and Render keep-alive](#health-checks-and-render-keep-alive)
- [Render deployment](#render-deployment)
- [Operations and troubleshooting](#operations-and-troubleshooting)
- [Security](#security)
- [License and usage responsibility](#license-and-usage-responsibility)

## Capabilities

### Automatic indexing

- Watches configured Telegram supergroups for posts from administrators.
- Groups related messages using a configurable debounce window.
- Normalizes titles and extracts available quality labels.
- Sorts quality buttons from higher to lower quality.
- Detects split archives, including patterns such as `.zip.001`, `.rar.003`, and `.part01.rar`.
- Avoids duplicate indexing using an in-memory TTL cache.
- Publishes searchable entries into configured Telegram forum topics.
- Skips topics listed in `IGNORED_TOPICS`.

### File and bundle delivery

- Generates Telegram deep links for uploaded files and bundles.
- Stores Telegram file references and metadata in MongoDB Atlas.
- Supports bundles containing multiple files, qualities, or seasons.
- Redeems links through `/start <token>` and `/send <token>`.
- Can optionally create short links through GPLinks.
- Sends a delivery notice and automatically deletes delivered Telegram messages after the configured delay.

### Guided publishing

- Provides an administrator-only `/makepost` wizard for movies and series.
- Supports optional posters, titles, languages, qualities, multiple seasons, and file bundles.
- Publishes the completed post and its searchable index entry.
- Adds an administrator-only **Publish** action to recreate a post in the configured Backup group.

### Backup and recovery

- Supports manual, per-post backup publishing.
- Provides `/republishall` for bulk republishing from MongoDB.
- Can mirror posts to up to eight optional private MiddleMan groups.
- Supports per-group topic mappings because Telegram assigns topic IDs independently in each group.
- Keeps publish locations in MongoDB so the application can track recreated backup posts.

### Member experience

- Sends a configurable welcome message when a member joins.
- Provides a link to the configured forum topic.
- Uses configurable group and social links in delivery notices.
- Keeps administrator commands scoped to administrators rather than exposing the command menu to regular members.

## How it works

The application uses Telegram long polling. It does not require a Telegram webhook.

```text
                    TELEGRAM
                       |
           Administrator media / text
                       |
                       v
              Message handlers
                       |
             debounce + grouping
                       |
                       v
                Batch processor
                       |
          +------------+------------+
          |            |            |
          v            v            v
      Metadata     Index post    Optional
      extraction   to topic      mirrors
          |
          v
       MongoDB Atlas


Administrator private chat
          |
          +---- Upload / forward media
          |           |
          |           v
          |     Store Telegram file references
          |           |
          |           v
          |     Generate deep-link token
          |
          +---- /makepost wizard
                      |
                      v
               Publish movie/series
                      |
             +--------+--------+
             |                 |
             v                 v
        Main group         Backup action
                                |
                                v
                          Backup group


Member opens a deep link
          |
          v
     /start <token>
          |
          v
   MongoDB token lookup
          |
          v
   Deliver file or bundle
          |
          v
   Delete delivered message
   after configured delay
```

## Technology

| Layer | Technology |
|---|---|
| Runtime | Python 3.13.5 |
| Telegram integration | python-telegram-bot 22.8 |
| HTTP health server | Flask 3.0.2 |
| Persistent metadata | MongoDB Atlas / PyMongo |
| Environment loading | python-dotenv |
| HTTP client | HTTPX |
| Hosting | Render Web Service |

The application is intentionally kept as a small Python service. The Telegram bot, health server, and keep-alive worker run in the same Render instance.

## Repository layout

```text
StreamVerseBot/
├── main.py                 # Telegram bot, indexing, delivery, persistence,
│                           # backup publishing, health server and keep-alive
├── welcome_templates.py    # Welcome and file-delivery message templates
├── requirements.txt        # Pinned Python dependencies
├── .python-version         # Python runtime: 3.13.5
├── demo.env                # Configuration reference; review before use
├── .gitignore
├── LICENSE
└── README.md
```

## Requirements

- Python **3.13.5**.
- A Telegram bot token created with [@BotFather](https://t.me/BotFather).
- A primary Telegram supergroup with forum topics enabled.
- A Backup supergroup with forum topics enabled.
- MongoDB Atlas database and connection string.
- Administrator Telegram user IDs.
- Optional GPLinks API credentials for shortened delivery links.

The bot must be an administrator in the configured groups. See [Telegram setup](#telegram-setup) for the required permissions.

## Local development

### 1. Clone the repository

```bash
git clone https://github.com/FullStackFailures/StreamVerseBot.git
cd StreamVerseBot
```

### 2. Create a virtual environment

**Windows PowerShell**

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, use the appropriate execution policy for your machine or run the environment's Python executable directly.

**Linux / macOS**

```bash
python3.13 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Configure environment variables

Create a local file named `.env` in the repository root. Use the template in the [Configuration](#configuration) section and replace every placeholder with your own values.

Do not commit the real `.env` file.

### 5. Run the application

```bash
python main.py
```

A successful startup should indicate that the health server has started, the Telegram bot is polling, and MongoDB Atlas has connected.

## Configuration

The application loads environment variables from `.env` through `python-dotenv`. The same variables can be configured in the Render service's **Environment** settings.

### Minimal configuration template

```dotenv
# Telegram
BOT_TOKEN=YOUR_TELEGRAM_BOT_TOKEN
ADMIN_IDS=123456789,987654321

# Primary forum supergroup
GROUP_CHAT_ID=-1001234567890
ALL_ADDED_SHOWS=3
SEARCH_SHOWS_HERE=1

# Backup forum supergroup
BACKUP_GROUP_CHAT_ID=-1009876543210
BACKUP_ALL_ADDED_SHOWS=3

# MongoDB Atlas
MONGODB_URI=mongodb+srv://USERNAME:PASSWORD@CLUSTER.mongodb.net/?retryWrites=true&w=majority
MONGODB_DB_NAME=StreamVerseOG

# Optional topic mappings
TOPIC_MAP=Movies (Hindi):1234|Movies (English):1235|OTT Shows:1236
BACKUP_TOPIC_MAP=Movies (Hindi):2234|Movies (English):2235|OTT Shows:2236
IGNORED_TOPICS=1,1796,2837

# Optional integrations and presentation
BOT_USERNAME=
GPLINKS_API_KEY=
GPLINKS_API_URL=https://api.gplinks.com/api
HOW_TO_LINK=
GROUP_NAME=StreamVerseOG
GROUP_JOIN_LINK=
GROUP_NAME_2=StreamVerseOG Backup
GROUP_JOIN_LINK_2=
INSTAGRAM_LABEL=Instagram
INSTAGRAM_LINK=

# Runtime tuning
PORT=10000
DEBOUNCE_SEC=3
FLUSH_INTERVAL=1
SEEN_TTL_SEC=21600
MAX_BUTTONS=20
MAX_BUTTON_LEN=56
DELETE_DELAY_SEC=120
```

The IDs above are examples only. Replace them with IDs from your own Telegram groups and topics.

### Environment variable reference

| Variable | Required | Default | Description |
|---|---:|---|---|
| `BOT_TOKEN` | Yes | — | Telegram bot token from BotFather. |
| `ADMIN_IDS` | Yes | — | Comma-separated Telegram user IDs authorized for administrator operations. |
| `GROUP_CHAT_ID` | Yes | — | Primary MiddleMan supergroup chat ID. |
| `ALL_ADDED_SHOWS` | Yes | — | Primary searchable index topic ID. |
| `SEARCH_SHOWS_HERE` | Yes | — | Topic ID used as the welcome/deep-link destination. |
| `BACKUP_GROUP_CHAT_ID` | Yes | — | Backup supergroup chat ID. |
| `BACKUP_ALL_ADDED_SHOWS` | Yes | — | Search/index topic ID in the Backup group. |
| `MONGODB_URI` | Yes | — | MongoDB Atlas connection URI. |
| `MONGODB_DB_NAME` | No | `StreamVerseOG` | MongoDB database name. |
| `BOT_USERNAME` | No | Auto-resolved | Bot username used when generating Telegram deep links. |
| `TOPIC_MAP` | No | Empty | Named primary topic mappings in `Name:ID|Name:ID` format. |
| `BACKUP_TOPIC_MAP` | No | Empty | Maps primary topic names to Backup group topic IDs. |
| `IGNORED_TOPICS` | No | Empty | Comma-separated topic IDs excluded from indexing. |
| `GPLINKS_API_KEY` | No | Empty | GPLinks API key. When omitted, the bot uses normal Telegram deep links. |
| `GPLINKS_API_URL` | No | GPLinks API URL | GPLinks API endpoint. |
| `HOW_TO_LINK` | No | Built-in URL | Destination for the archive/help button. |
| `PORT` | No | `10000` | Port used by the Flask health server. |
| `DEBOUNCE_SEC` | No | `3.0` | Time window for grouping related incoming messages. |
| `FLUSH_INTERVAL` | No | `1.0` | Background batch-processing loop interval. |
| `SEEN_TTL_SEC` | No | `21600` | Time-to-live for the in-memory seen cache, in seconds. |
| `MAX_BUTTONS` | No | `20` | Maximum number of inline buttons in an index post. |
| `MAX_BUTTON_LEN` | No | `56` | Maximum inline-button label length. |
| `DELETE_DELAY_SEC` | No | `120` | Delay before delivered file/bundle messages are deleted. |
| `GROUP_NAME` | No | `StreamVerseOG` | Primary group name shown in delivery notices. |
| `GROUP_JOIN_LINK` | No | Empty | Primary group invite link. |
| `GROUP_NAME_2` | No | `StreamVerseOG Backup` | Backup group name shown in delivery notices. |
| `GROUP_JOIN_LINK_2` | No | Empty | Backup group invite link. |
| `INSTAGRAM_LABEL` | No | `Instagram` | Social link label in delivery notices. |
| `INSTAGRAM_LINK` | No | Empty | Instagram URL included in delivery notices. |

### Topic mapping format

Topic maps use pipe-separated name-to-ID pairs:

```dotenv
TOPIC_MAP=Movies (Hindi):1234|Movies (English):1235|OTT Shows:1236
```

Names are normalized for matching, so differences in capitalization, punctuation, and spacing are tolerated.

The Backup group may have different topic IDs. Configure `BACKUP_TOPIC_MAP` when its forum structure does not match the primary group's IDs.

### Optional disaster-recovery mirrors

Up to eight private MiddleMan mirror groups can be configured. For each mirror, set the numbered variables below. The number must be between `1` and `8`.

```dotenv
MIDDLEMAN_MIRROR_1_CHAT_ID=-1001111111111
MIDDLEMAN_MIRROR_1_TOPIC_MAP=Movies (Hindi):11|Movies (English):12
MIDDLEMAN_MIRROR_1_ALL_ADDED_SHOWS=13
```

Each mirror has its own Telegram chat ID, topic mapping, and searchable index topic ID. Configure the bot as an administrator in every mirror group.

## Telegram setup

1. Create the bot with [@BotFather](https://t.me/BotFather) and save its token as `BOT_TOKEN`.
2. Add the bot to the primary supergroup.
3. Enable forum topics in the group.
4. Promote the bot to administrator and grant permission to send messages and **Manage Topics**. Topic management is needed when the bot must reopen and close a topic around a post.
5. Add the bot to the Backup group and grant the permissions required to publish and manage its topics.
6. Add the bot to any optional mirror groups.
7. Set the group chat IDs, forum topic IDs, and administrator user IDs in the environment.

A Telegram **chat ID** identifies a group. A **topic ID** is the forum message-thread ID inside that group. They are different values and must not be interchanged.

The application processes administrator posts from its configured groups. Making the bot an administrator is the recommended setup for this workflow.

## MongoDB setup

MongoDB Atlas is the persistent metadata store. The application connects during startup and fails startup if the database cannot be reached; the bot should not run without its persistent link store.

1. Create a MongoDB Atlas project and cluster.
2. Create a database user with access to the application's database.
3. Configure Atlas Network Access to allow connections from the deployment environment.
4. Copy the application connection string from **Connect → Drivers**.
5. Set `MONGODB_URI` and, optionally, `MONGODB_DB_NAME`.

The application uses these collections:

| Collection | Purpose |
|---|---|
| `downloads` | Individual file records and deep-link tokens. |
| `bundles` | Bundle records and their child-token references. |
| `movies` | Movie/series post metadata used by indexing and publishing workflows. |
| `publish_records` | Locations and metadata for recreated Backup posts. |

Relevant unique indexes are created by the application for download tokens, bundle tokens, and movie publish records.

**Media bytes are not stored in MongoDB.** The database stores Telegram file references and related metadata; Telegram remains the media delivery layer.

Official MongoDB guides: [Connect to an Atlas database](https://www.mongodb.com/docs/atlas/connect-to-database-deployment/) · [Connect with a driver](https://www.mongodb.com/docs/drivers/).

## Administrator commands

The following commands are restricted to configured administrators.

| Command | Purpose |
|---|---|
| `/status` | View runtime and indexing statistics. |
| `/flush` | Process pending batches immediately. |
| `/clearcache` | Clear the seen and archive-hint caches. |
| `/reindex <title>` | Remove a title from the seen cache so it can be indexed again. |
| `/makepost` | Start the guided movie/series publishing wizard in a private chat. |
| `/testdeletemessage` | Preview the file-delivery deletion notice. |
| `/republishall` | Republish stored movie posts into the configured Backup group. |
| `/help` | Display administrator help. |

The bot also responds to deep-link delivery through `/start <token>` and `/send <token>`.

## Health checks and Render keep-alive

The application starts a small Flask server in a daemon thread alongside Telegram polling.

| Endpoint | Response | Purpose |
|---|---|---|
| `GET /` | JSON health and runtime statistics | Basic service health visibility. |
| `GET /ping` | `pong` | Simple external health probe. |
| `GET /_internal/keepalive` | HTTP `204` with the valid process-local token | Internal self-keep-alive request. |

### Built-in Render self-keep-alive

When the application detects that it is running on Render and `RENDER_EXTERNAL_URL` is available, it starts an internal background thread.

- It checks HTTP inactivity every 10 seconds.
- After 300 seconds (5 minutes) without external inbound HTTP activity, it requests the service's own `/_internal/keepalive` endpoint through its public Render URL.
- The internal endpoint requires a randomly generated process-local token.
- Internal self-pings are excluded from the external-activity timestamp, so a self-ping does not incorrectly reset the inactivity measurement.
- Failed requests are logged and retried with a 60-second backoff.
- The request timeout is 10 seconds.
- The worker is disabled when running outside Render.

The self-pinger uses Python's standard library; it does not require UptimeRobot or another monitoring service.

**Important operational notes**

- This timer measures inbound HTTP activity at the Flask server. Telegram long-polling updates are not inbound HTTP requests to the Render web service.
- The worker runs inside the same process it is keeping active. It cannot wake the service if Render has already stopped that process.
- It does not prevent manual suspension, billing-related suspension, platform restarts, resource failures, or exhaustion of the workspace's included instance-hours.
- A successful self-ping is not an uptime guarantee or a substitute for monitoring application health.

## Render deployment

The repository is configured for a Render Python Web Service.

Recommended service settings:

| Setting | Value |
|---|---|
| Repository | `FullStackFailures/StreamVerseBot` |
| Branch | `main` |
| Runtime | Python |
| Build command | `pip install -r requirements.txt` |
| Start command | `python main.py` |
| Root directory | Repository root |

Set the required application environment variables in **Render → Service → Environment**. Do not put secrets in the repository.

Render provides `RENDER` and `RENDER_EXTERNAL_URL` to deployed services. The keep-alive worker uses these platform-provided values and needs no separate URL setting.

After deployment, inspect the service logs for:

```text
Health server starting on port 10000
[KEEPALIVE] Enabled: ping after 300 seconds of HTTP inactivity.
Bot polling started
[MONGO] Connected
```

After an inactivity period, a successful cycle should include a line similar to:

```text
[KEEPALIVE] Self-ping successful (HTTP 204);
next ping after 5 minutes of HTTP inactivity.
```

### Render Free plan considerations

Render's Free instance-hours are shared across Free services in the same workspace. A service that remains active continuously consumes approximately 720 hours in a 30-day month or 744 hours in a 31-day month. Check the workspace's current usage and applicable Render limits before relying on continuous operation.

The self-pinger removes the dependency on an external uptime-ping service; it does not remove Render's plan limits.

## Operations and troubleshooting

| Symptom | Checks |
|---|---|
| Bot exits during startup | Confirm all required variables are present and valid. Review the first startup exception. |
| MongoDB connection fails | Check the URI, database user credentials, Atlas Network Access list, and cluster status. |
| No posts are indexed | Confirm the bot is an administrator, the source group ID is correct, the sender is in `ADMIN_IDS`, and the topic is not ignored. |
| Posts appear in the wrong topic | Verify `ALL_ADDED_SHOWS`, `TOPIC_MAP`, and any Backup or mirror topic mappings. |
| Closed-topic publishing fails | Grant the bot the **Manage Topics** permission in the target group. |
| Deep links do not resolve | Check `BOT_TOKEN`, `BOT_USERNAME`, MongoDB connectivity, and that the token record exists. |
| GPLinks short links fail | Verify `GPLINKS_API_KEY` and `GPLINKS_API_URL`; the bot can use normal Telegram deep links when GPLinks is not configured. |
| Keep-alive is disabled | Confirm the service is running on Render and that `RENDER_EXTERNAL_URL` is present. |
| Keep-alive requests fail | Check service logs, the public Render URL, and whether the service is live. The worker logs HTTP and network failures. |

## Security

- Keep `BOT_TOKEN`, `MONGODB_URI`, GPLinks credentials, and other secrets out of Git.
- Keep local `.env` files untracked. The repository's `.gitignore` excludes `.env`.
- Use strong, unique MongoDB credentials and grant only the database permissions the application needs.
- Restrict MongoDB Atlas Network Access to trusted sources where practical. Avoid broad IP access rules unless you understand the exposure.
- Do not share Render environment-variable values in screenshots, issues, logs, or support requests.
- Rotate any credential that has been committed or otherwise exposed.
- The application includes token-redacting logging for Telegram bot request URLs; this is an additional safeguard, not a reason to expose credentials.

## License and usage responsibility

This project is distributed under the [MIT License](LICENSE), including the usage-responsibility terms in the repository's license file.

Operators are responsible for their own deployments and for ensuring that all media, files, and other content they index, publish, store, or distribute are authorized and handled in compliance with applicable law, copyright requirements, privacy obligations, Telegram policies, and third-party terms.

---

<p align="center">
  <strong>StreamVerseBot</strong><br />
  Built and maintained by <a href="https://github.com/FullStackFailures">The Fullstack Failures</a>
</p>
