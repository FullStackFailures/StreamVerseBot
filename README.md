# StreamVerseBot

**Telegram media publishing, indexing, deep-link delivery, and recovery automation.**

StreamVerseBot is an administrator-operated Telegram system for organising movie and series posts, publishing searchable entries in forum topics, and delivering Telegram-hosted files through bot deep links. It combines a guided publishing workflow, automatic indexing of administrator posts, quality/season bundles, optional GPLinks shortening, persistent metadata in MongoDB Atlas, and tools for publishing and rebuilding posts across private and member-facing groups.

<p align="left">
  <a href="https://t.me/StreamVerseOG_Bot"><img src="https://img.shields.io/badge/Telegram-@StreamVerseOG__Bot-26A5E4?logo=telegram&logoColor=white" alt="Open StreamVerseOG Bot" /></a>
  <img src="https://img.shields.io/badge/Python-3.13.5-3776AB?logo=python&logoColor=white" alt="Python 3.13.5" />
  <img src="https://img.shields.io/badge/Telegram%20Library-python--telegram--bot%2022.8-26A5E4" alt="python-telegram-bot 22.8" />
  <img src="https://img.shields.io/badge/Database-MongoDB%20Atlas-47A248?logo=mongodb&logoColor=white" alt="MongoDB Atlas" />
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License" />
</p>

**Bot:** [@StreamVerseOG_Bot](https://t.me/StreamVerseOG_Bot)  
**Source:** [FullStackFailures/StreamVerseBot](https://github.com/FullStackFailures/StreamVerseBot)

---

## Contents

- [Project at a glance](#project-at-a-glance)
- [The Telegram system and its roles](#the-telegram-system-and-its-roles)
- [Architecture and data flow](#architecture-and-data-flow)
- [Administrator publishing: /makepost](#administrator-publishing-makepost)
- [Automatic indexing](#automatic-indexing)
- [Private quick-link generation](#private-quick-link-generation)
- [Member download experience](#member-download-experience)
- [Publishing, backup, and disaster recovery](#publishing-backup-and-disaster-recovery)
- [Administrator commands](#administrator-commands)
- [Data model and persistence](#data-model-and-persistence)
- [Technology stack](#technology-stack)
- [Run locally](#run-locally)
- [Configuration reference](#configuration-reference)
- [Telegram group setup and permissions](#telegram-group-setup-and-permissions)
- [Render deployment and health endpoints](#render-deployment-and-health-endpoints)
- [Developer code map](#developer-code-map)
- [Security, privacy, and operational limits](#security-privacy-and-operational-limits)
- [Known implementation details](#known-implementation-details)
- [Responsible use and licence](#responsible-use-and-licence)

---

## Project at a glance

StreamVerseBot solves a common operational problem in Telegram media communities: publishing content in a consistent format, organising it by topic, keeping a searchable index, and making the underlying Telegram files easy to retrieve without manually managing a separate download server.

The project has two administrator content workflows:

1. **Guided publishing** — an administrator uses `/makepost` in a private chat with the bot to create a structured movie or series post. The bot records file references, builds download bundles, publishes the finished post into the selected private MiddleMan topic, and creates a searchable entry.
2. **Automatic indexing** — the bot watches configured administrator messages in the primary MiddleMan supergroup, groups related posts, identifies titles and quality labels, and builds index entries in the `ALL_ADDED_SHOWS` topic.

Both workflows save post metadata in MongoDB. Posts can then be recreated in the configured member-facing Backup group using the administrator-only **🚀 Publish** button. Optional private MiddleMan mirrors provide additional recovery copies.

### Main capabilities

- Guided Movie and Series post creation.
- Optional poster image and formatted title, language, quality, and season metadata.
- Multiple qualities for movies and multiple seasons/qualities for series.
- Nested file bundles, including **SEND ALL** and **ALL SEASONS** links.
- Automatic indexing of administrator posts and quality variants.
- Detection and indexing support for common split-archive patterns such as `.zip.001` and `.part01.rar`.
- Telegram deep links with optional GPLinks URL shortening.
- Private-chat delivery of files and bundles.
- Configurable deletion of delivered file messages after a warning is sent.
- Manual per-post publishing and database-driven bulk republishing.
- Up to eight optional private disaster-recovery mirror groups.
- Flask health endpoints and an optional Render self-keep-alive worker.

---

## The Telegram system and its roles

The source code uses specific configuration names for each group. Understanding those roles is important because a Telegram **chat ID** identifies a group, while a **topic ID** identifies a forum thread inside that group. Topic IDs are local to each group and are not interchangeable between groups.

| Component | Code configuration | Role in the system |
|---|---|---|
| **Bot — `@StreamVerseOG_Bot`** | `BOT_TOKEN`, `BOT_USERNAME` | Receives administrator commands and media in private chat, creates links, redeems download tokens, indexes posts, and publishes/rebuilds entries. |
| **Primary private MiddleMan supergroup** | `GROUP_CHAT_ID` | The primary management/source group. The bot monitors messages from configured administrators here, publishes `/makepost` results here, and maintains the main `ALL_ADDED_SHOWS` index. |
| **Member-facing Backup supergroup** | `BACKUP_GROUP_CHAT_ID` | The member-facing destination used by the current code's **🚀 Publish** workflow. Posts are recreated here with their saved buttons; its searchable index lives in `BACKUP_ALL_ADDED_SHOWS`. |
| **Private MiddleMan recovery mirrors** | `MIDDLEMAN_MIRROR_1_*` through `MIDDLEMAN_MIRROR_8_*` | Optional private copies of posts and their Publish actions. They are designed to preserve the ability to publish/recover content if the primary MiddleMan group becomes unavailable. |
| **MongoDB Atlas** | `MONGODB_URI`, `MONGODB_DB_NAME` | Stores file references, bundle relationships, movie/series post metadata, and the latest Backup publication location. |
| **GPLinks** | `GPLINKS_API_KEY`, `GPLINKS_API_URL` | Optionally converts bot deep links into shortened URLs. The bot falls back to the original Telegram deep link if shortening is disabled or fails. |

### Important distinction: the separate owner-only file archive

The source code does **not** configure or monitor a separate owner-only Telegram archive group whose only purpose is storing the original files.

In the current implementation:

- `/makepost` expects the administrator to forward the poster and content files **directly into the administrator's private chat with the bot**, when the wizard prompts for them.
- The automatic indexer watches administrator messages in `GROUP_CHAT_ID` (the primary MiddleMan supergroup).
- The bot saves Telegram `file_id` references and metadata in MongoDB; it does not copy the media bytes into MongoDB or into a separate storage group.

An owner-only archive group can still be part of an operator's manual Telegram workflow, but it is outside the automation implemented in this repository unless the files are subsequently forwarded into one of the bot's supported input paths.

---

## Architecture and data flow

### System overview

```mermaid
flowchart TD
    A[Administrator] --> B[Private chat with StreamVerseBot]
    A --> C[Primary private MiddleMan supergroup]
    B --> D[/makepost wizard or quick-link upload]
    D --> E[Telegram file_id references]
    E --> F[(MongoDB Atlas)]
    C --> G[Admin-only message handler]
    G --> H[Debounce and batch processor]
    H --> I[Title, quality and archive detection]
    I --> F
    F --> J[Download and bundle records]
    D --> K[Post in selected MiddleMan topic]
    K --> L[ALL_ADDED_SHOWS search entry]
    H --> M[ALL_ADDED_SHOWS automatic index]
    K --> N[Optional private MiddleMan mirrors]
    M --> N
    K --> O[Admin-only Publish action]
    M --> O
    O --> P[Member-facing Backup supergroup]
    P --> Q[Member opens a quality, season or file link]
    Q --> R[GPLinks or Telegram deep link]
    R --> S[Bot /start token redemption]
    S --> F
    S --> T[File or bundle delivered in member's private chat]
    T --> U[Warning + scheduled auto-delete]
```

### The important separation of responsibilities

- **Telegram is the media layer.** The bot stores Telegram file references and asks Telegram to send the same media later.
- **MongoDB is the metadata and link layer.** It maps tokens to files and bundles, and stores the data required to recreate posts.
- **The bot is the workflow layer.** It coordinates administrator publishing, indexing, link creation, redemption, and recovery.
- **GPLinks is an optional link-shortening layer.** The actual redemption token is a Telegram bot deep-link parameter; GPLinks is not the media host.
- **The private and member-facing supergroups have different jobs.** The primary MiddleMan is the management/source side; the configured Backup group is the destination used by the Publish workflow.

---

## Administrator publishing: `/makepost`

`/makepost` is a guided, administrator-only publishing wizard. Start it in a **private chat with `@StreamVerseOG_Bot`**. The administrator's Telegram user ID must be present in `ADMIN_IDS`.

The wizard keeps a draft for the administrator and moves through one step at a time.

### Common steps

1. **Choose the post type:** `Movie` or `Series`.
2. **Add a poster:** send a Telegram photo or tap **Skip**. The poster step accepts an actual Telegram `photo`; sending an image as a generic document is not accepted for this step.
3. **Send the title:** the text becomes the post title.
4. **Send languages:** enter comma-separated values such as `Hindi, English, Korean`, or skip.
5. **Send qualities:** enter comma-separated values such as `480p, 720p, 1080p`, or skip. Skipping creates a default quality named `Main`.
6. **Upload the files:** the bot prompts for the current quality/season combination and stores each accepted file reference.
7. **Choose the destination topic:** select one of the topics configured in `TOPIC_MAP`, or use the `ALL_ADDED_SHOWS` topic.
8. **Review the preview:** choose **Post It**, **Make Changes**, or **Cancel**.

The preview/edit flow allows the administrator to revisit the poster, title, languages, qualities, seasons, files, or destination topic before publishing. Changing series seasons or qualities resets the collected series file bundles because the previous uploads may no longer match the new structure.

### Movie workflow

A movie can have one or more quality variants. The wizard asks for the file for the current quality and then advances to the next quality.

For example:

```text
Movie
  ├── 480p  → one uploaded file reference
  ├── 720p  → one uploaded file reference
  └── 1080p → one uploaded file reference
```

The final post contains a button for each saved quality and a **SEND ALL** button. `SEND ALL` resolves a bundle containing the available quality assets; it does not upload a second copy of the media.

### Series workflow

For a series, enter the season labels as a comma-separated list, for example `S01, S02, S03`. Numeric forms such as `1`, `01`, or `S1` are normalised to `S01`; custom labels are also accepted.

The wizard then walks the administrator through a nested **season → quality → episode files** sequence. For each season and quality:

1. Forward all episode files for the prompted season/quality.
2. Press **Upload Complete** when that group of episode files is finished.
3. The wizard finalises that season/quality bundle and advances to the next quality or season.

Example structure:

```text
Series
  ├── S01
  │   ├── 480p → episode file 1, episode file 2, ...
  │   └── 720p → episode file 1, episode file 2, ...
  └── S02
      ├── 480p → episode file 1, episode file 2, ...
      └── 720p → episode file 1, episode file 2, ...
```

The final series post contains a button for each completed season and an **ALL SEASONS** button. Each season button resolves a bundle containing that season's quality bundles; the all-seasons button resolves a bundle containing all saved season bundles.

**File association is based on the wizard's current prompt, not on filename parsing.** Forward files only after the bot asks for the corresponding season/quality. In series mode, remember to press **Upload Complete** before moving on.

### Where the wizard publishes

After the administrator confirms **Post It**, the bot:

- Creates a Telegram post in the selected topic inside `GROUP_CHAT_ID`.
- Attaches the poster as a photo with the formatted post text as its caption, when a poster was supplied; otherwise it sends a text post.
- Adds quality/season download buttons and an admin-only **🚀 Publish** callback button.
- Creates a lightweight search entry in `ALL_ADDED_SHOWS` with a single button pointing to the original topic post, unless the selected topic is already `ALL_ADDED_SHOWS`.
- Best-effort mirrors the full post to configured private MiddleMan mirrors. When the post is in a named topic, the mirror also gets a lightweight search stub pointing to its mirror copy.

---

## Automatic indexing

The automatic indexer is a separate input path from `/makepost`.

### What it watches

The handler processes non-command messages only when all of the following are true:

- The message is in the configured primary group, `GROUP_CHAT_ID`.
- The sender is a human administrator listed in `ADMIN_IDS`.
- The message is not in the `ALL_ADDED_SHOWS` index topic.
- The message is not in a topic listed in `IGNORED_TOPICS`.

It does not index arbitrary messages from every group or every group member.

### Batching and title matching

Related administrator messages are placed into an in-memory batch using a normalised title key. The batch waits for the configured `DEBOUNCE_SEC` inactivity window (3 seconds by default) so text/caption messages and related file messages can be collected together. Telegram media albums are associated using their `media_group_id`.

The batch processor then:

- Uses message text or captions as title/quality information.
- Normalises title strings and removes common year, episode, quality, codec, language, and archive tokens when building the duplicate-detection key.
- Builds one index entry for a group of related quality variants.
- Extracts quality labels and orders recognised qualities from higher to lower resolution (for example 4K/2160p, 1080p, 720p, 480p, 360p, then lower/unknown labels).
- Uses an existing URL from the message text when one is present; otherwise it builds a Telegram message link to the relevant source message.
- Uses a time-limited in-memory cache to reduce duplicate indexing.

### Split archives

The code has a dedicated branch for split archive uploads. It recognises patterns including:

- `.zip.001`, `.zip.002`, and similar numbered ZIP parts.
- `.rar.001` and similar numbered RAR parts.
- `.part01.rar`, `.part002.zip`, and related part naming patterns.

For a split-archive batch, the generated index entry includes the number of detected parts and a download button pointing at the first detected part. If the title has not already received a ZIP guide during the cache window, a second button links to `HOW_TO_LINK`.

**Practical input guidance:** include a meaningful title or quality label in the text/caption accompanying a normal upload. A bare ordinary document without a usable title is not a normal movie index entry; the split-archive branch is a special case.

### Search index

Automatic index posts are published into `ALL_ADDED_SHOWS` in the primary MiddleMan group. Each automatically indexed post also receives a **🚀 Publish** button so an administrator can recreate it in the configured Backup group later.

Automatic-index download buttons can point to the original message inside the primary MiddleMan group (or to a URL found in the source text). Access to a source-message link is still subject to Telegram group membership and permissions. The Publish operation recreates saved button URLs; it does not download and re-upload the underlying content to create a new file link.

---

## Private quick-link generation

When an administrator sends a supported file to the bot in a private chat **without an active `/makepost` draft**, the bot creates a standalone download token and returns:

- A GPLinks short URL when GPLinks is configured and the API call succeeds.
- The original Telegram bot deep link as a fallback.
- The source filename/caption and a copyable link in the bot reply.

This is useful when an administrator already has a Telegram file and only needs a delivery link to place in a post.

The private uploader recognises Telegram message payloads for documents, videos, audio, animations, voice messages, video notes, and photos. Generic formats such as PDF or TXT are normally sent as Telegram documents. What Telegram exposes to the bot depends on how the file was uploaded and classified by Telegram.

During an active `/makepost` draft, the wizard takes priority: media is routed to the current poster or file step. A file sent while the wizard expects a text answer is rejected as input and must be re-forwarded when the bot asks for files.

---

## Member download experience

A member uses a quality, season, or file button on a published Telegram post.

1. The button opens a GPLinks short URL, when available, or a direct Telegram bot deep link.
2. The deep link opens `@StreamVerseOG_Bot` with a token parameter.
3. The bot resolves the token from MongoDB in the private chat.
4. For a single-file token, the bot sends that Telegram file to the member. For a bundle token, it recursively resolves and sends each child file, with a bundle heading where applicable.
5. The bot sends a delivery notice telling the member to forward/save the files before the configured deletion delay expires.
6. The bot schedules the delivered file messages (and bundle heading messages) for deletion after `DELETE_DELAY_SEC` seconds. The notice itself is not scheduled for deletion.

The default `DELETE_DELAY_SEC` is **120 seconds**. The operator can change it in the environment configuration.

The bot supports the `/start <token>` and `/send <token>` redemption commands. Both resolve the same download/bundle token system. Members need to open the bot in a private chat for delivery; the bot does not send the files into the public group as part of this redemption flow.

---

## Publishing, backup, and disaster recovery

### The per-post **🚀 Publish** action

Every wizard-created post and every automatically indexed post stores a corresponding movie document in MongoDB and includes an administrator-only **🚀 Publish** button.

When an administrator presses it, the bot:

1. Checks the caller against `ADMIN_IDS`.
2. Loads the saved post metadata using the MongoDB movie ID embedded in the callback.
3. Recreates the post as a new message in `BACKUP_GROUP_CHAT_ID`, using the configured Backup topic mapping.
4. Reuses the saved poster, text, and button URLs. It recreates the message instead of forwarding it, because Telegram forwards do not retain the original inline keyboard.
5. For `/makepost` posts that belong to a named topic, creates a separate entry in `BACKUP_ALL_ADDED_SHOWS` pointing to the new Backup post. An auto-indexed post already lives in a search topic, so a second index entry is not needed.
6. Stores a small `publish_records` document and changes the button label to **✅ Published**. The callback remains active, so the administrator can press it again if the Backup destination needs to be rebuilt.

The Publish action does not re-upload media binaries to a new hosting service. It reuses Telegram file references and the download button URLs already stored for the post.

### Bulk recovery with `/republishall`

`/republishall` runs as a background task and attempts to recreate every movie document in MongoDB in the currently configured Backup group. It:

- Allows only one bulk run at a time.
- Uses the same single-post publishing routine.
- Reports progress every 25 posts.
- Adds a short delay between posts and continues after individual failures.
- Sends a final success/failure summary.

This is intended for rebuilding the member-facing Backup group after the previous Backup group is no longer usable. Update `BACKUP_GROUP_CHAT_ID`, `BACKUP_ALL_ADDED_SHOWS`, and (if required) `BACKUP_TOPIC_MAP`, restart the service, and then run `/republishall`.

### Up to eight private MiddleMan mirrors

The primary MiddleMan can be mirrored to as many as eight optional private recovery groups. Each mirror has its own chat ID, topic map, and `ALL_ADDED_SHOWS` thread ID because Telegram assigns forum topic IDs independently in each group.

The mirrors are best-effort copies. A failure in one mirror is logged but does not block the primary post. Mirrors receive the same post content and **🚀 Publish** callback, so an administrator can trigger publishing from a mirror if the primary MiddleMan is unavailable. A named-topic wizard post also gets a lightweight `ALL_ADDED_SHOWS` stub in the mirror.

### Legacy manual-forward path

A separate handler still watches for administrator-forwarded messages arriving in `BACKUP_GROUP_CHAT_ID`. When it detects a genuine forward with usable title text, it creates a simple Backup search-index entry pointing to the forwarded message.

This is retained for compatibility. It is not the preferred publishing route: Telegram forwarding strips the original inline keyboard, so the forwarded message may not retain the post's quality/season buttons. Use the **🚀 Publish** action when the complete saved post needs to be recreated.

---

## Administrator commands

All administrator commands are restricted to user IDs in `ADMIN_IDS`. The default command menu is cleared for regular users and commands are assigned to group administrators and configured administrators' private bot chats.

| Command | Where / purpose |
|---|---|
| `/makepost` | Private chat with the bot. Starts the Movie/Series publishing wizard. |
| `/status` | Shows runtime counters, pending batches, uptime, cache size, and deletion delay. |
| `/flush` | Immediately processes all currently pending automatic-indexing batches. |
| `/clearcache` | Clears the in-memory duplicate/ZIP caches and media-group mapping. |
| `/reindex <title>` | Removes a title key from the in-memory seen cache so it can be indexed again. |
| `/republishall` | Starts a background bulk recreation of MongoDB posts in the current Backup group. |
| `/testdeletemessage` | Previews the delivery warning and schedules a test message for deletion in the current chat. |
| `/help` | Shows the built-in administrator help text. |
| `/start <token>` | Member-facing redemption command opened by a Telegram deep link. |
| `/send <token>` | Alternative member-facing redemption command using the same token resolver. |

`/republishall` is registered as a command handler; the current startup command-menu list does not include it, so an administrator may need to type it manually.

---

## Data model and persistence

MongoDB Atlas is the durable store for file-link metadata, bundle relationships, movie/series post definitions, and Backup publication locations. The application creates the following collections in `MONGODB_DB_NAME`:

| Collection | Main purpose | Stored information |
|---|---|---|
| `downloads` | One record per Telegram file | Token, Telegram `file_id`, file type/name, caption, deep link, optional short URL, source chat/message IDs, creation time, and download counter. |
| `bundles` | One record per quality, season, or send-all bundle | Token, label, bundle kind, child token list, deep link, optional short URL, source metadata, creation time, and download counter. |
| `movies` | One record per published/indexed movie or series post | Title, mode, poster Telegram `file_id`, formatted text, topic ID/name, saved button labels/URLs, source chat/message IDs, and creation time. |
| `publish_records` | Latest Backup location for a movie post | Movie ID, MiddleMan message ID, Backup group/topic/message IDs, and publish timestamp. |

Unique indexes are created for download tokens, bundle tokens, and `publish_records.movie_id`.

### How bundle records are linked

- **Single file:** a `downloads` record represents one Telegram file.
- **Movie quality:** a `bundles` record can group the file token(s) for a quality.
- **Series season:** a season bundle contains the quality bundles for that season.
- **Send all / all seasons:** the top-level bundle contains the available quality or season bundle tokens.

The bot resolves bundles recursively and tracks delivered message IDs so it can schedule each file/header message for deletion.

### What is and is not stored

- **Stored in MongoDB:** token-to-file references, captions/names, bundle relationships, post metadata, and publication locations.
- **Kept by Telegram:** the actual media objects referenced by Telegram `file_id` values.
- **In memory only:** active `/makepost` drafts, pending automatic-indexing batches, duplicate/ZIP TTL caches, and media-group batching state.

A process restart therefore preserves MongoDB download and post records, but it does not preserve an in-progress wizard draft or unflushed in-memory batches.

---

## Technology stack

| Layer | Technology | Use |
|---|---|---|
| Runtime | Python 3.13.5 | Application runtime (`.python-version`). |
| Telegram Bot API | `python-telegram-bot` 22.8 | Long polling, commands, message handling, callbacks, file delivery, and forum topics. |
| Persistent data | MongoDB Atlas / PyMongo 4.10.1 | Tokens, bundles, movie/series posts, and publish records. |
| HTTP health server | Flask 3.0.2 | Health and ping endpoints alongside the Telegram polling process. |
| Configuration | `python-dotenv` 1.0.1 | Loads local `.env` values. |
| HTTP client | HTTPX 0.28.1 | GPLinks API requests. |
| WSGI utilities | Werkzeug 3.0.1 | Flask dependency. |
| MongoDB DNS | dnspython 2.7.0 | SRV connection-string support. |
| Hosting target | Render Web Service | Runs the long-polling process and Flask health server. |

The bot uses **Telegram long polling**. The current source does not configure a Telegram webhook.

---

## Run locally

### Requirements

- Python **3.13.5** (matching `.python-version`).
- A Telegram bot token.
- A Telegram account/user ID to use as an administrator.
- A primary forum supergroup and a member-facing Backup forum supergroup.
- A MongoDB Atlas database and connection URI.
- Optional GPLinks API credentials.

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

### 4. Create a local `.env`

Create `.env` in the repository root and populate the required values using the [configuration reference](#configuration-reference). Do not commit the real `.env` file.

### 5. Start the bot

```bash
python main.py
```

On startup, the application starts the Flask health server, resolves the bot username if necessary, connects to MongoDB and verifies the connection with a ping, registers administrator command scopes, and starts its background batch flush loop. MongoDB initialisation failure aborts startup rather than starting the bot without persistent link storage.

---

## Configuration reference

The application reads environment variables from `.env` locally and from the hosting provider's environment configuration when deployed.

### Minimal `.env` example

All values below are placeholders. Replace them with IDs and credentials from your own Telegram groups, bot, and MongoDB project.

```dotenv
# Telegram bot and administrator allowlist
BOT_TOKEN=YOUR_TELEGRAM_BOT_TOKEN
BOT_USERNAME=StreamVerseOG_Bot
ADMIN_IDS=123456789,987654321

# Primary private MiddleMan forum supergroup
GROUP_CHAT_ID=-1001111111111
ALL_ADDED_SHOWS=3
SEARCH_SHOWS_HERE=1
TOPIC_MAP=Movies (Hindi):10|Movies (English):11|OTT Shows:12|Series (Hindi):13
IGNORED_TOPICS=1,1796

# Member-facing Backup forum supergroup
BACKUP_GROUP_CHAT_ID=-1002222222222
BACKUP_ALL_ADDED_SHOWS=50
BACKUP_TOPIC_MAP=Movies (Hindi):20|Movies (English):21|OTT Shows:22|Series (Hindi):23

# MongoDB Atlas
MONGODB_URI=mongodb+srv://USERNAME:PASSWORD@CLUSTER.mongodb.net/?retryWrites=true&w=majority
MONGODB_DB_NAME=StreamVerseOG

# Optional GPLinks integration
GPLINKS_API_KEY=
GPLINKS_API_URL=https://api.gplinks.com/api

# Optional delivery notice links
GROUP_NAME=StreamVerseOG
GROUP_JOIN_LINK=
GROUP_NAME_2=StreamVerseOG Backup
GROUP_JOIN_LINK_2=
INSTAGRAM_LABEL=Instagram
INSTAGRAM_LINK=
HOW_TO_LINK=

# Runtime tuning
PORT=10000
DEBOUNCE_SEC=3
FLUSH_INTERVAL=1
SEEN_TTL_SEC=21600
MAX_BUTTONS=20
MAX_BUTTON_LEN=56
DELETE_DELAY_SEC=120
```

### Required variables

| Variable | Required | Description |
|---|---:|---|
| `BOT_TOKEN` | Yes | Token issued by Telegram's BotFather. |
| `ADMIN_IDS` | Yes | Comma-separated Telegram numeric user IDs permitted to run administrator actions and submit managed content. |
| `GROUP_CHAT_ID` | Yes | Primary MiddleMan supergroup chat ID. |
| `ALL_ADDED_SHOWS` | Yes | Topic ID of the primary MiddleMan searchable index. |
| `SEARCH_SHOWS_HERE` | Yes | Topic ID used by the current member-join welcome handler as its target topic. |
| `BACKUP_GROUP_CHAT_ID` | Yes | Member-facing Backup supergroup chat ID. |
| `BACKUP_ALL_ADDED_SHOWS` | Yes | Search-index topic ID inside the Backup group. |
| `MONGODB_URI` | Yes | MongoDB Atlas connection URI. |

### Optional variables and defaults

| Variable | Default | Description |
|---|---|---|
| `BOT_USERNAME` | Resolved from `get_me()` | Username used to construct `https://t.me/<username>?start=<token>` links. Leave blank to let the bot resolve it at startup. |
| `MONGODB_DB_NAME` | `StreamVerseOG` | Database name. |
| `TOPIC_MAP` | Empty | Primary MiddleMan topic map in `Name:ID\|Name:ID` format. Also supplies the topic buttons in `/makepost`. |
| `BACKUP_TOPIC_MAP` | Empty | Maps primary topic names to Backup-group topic IDs when they differ. |
| `IGNORED_TOPICS` | Empty | Comma-separated primary MiddleMan thread IDs that must not be indexed. |
| `GPLINKS_API_KEY` | Empty | GPLinks API key. If omitted, only direct Telegram deep links are used. |
| `GPLINKS_API_URL` | `https://api.gplinks.com/api` | GPLinks shortening endpoint. The implementation also tries the alternate `.com`/`.in` domain form when applicable. |
| `HOW_TO_LINK` | Built-in guide URL | Destination for the split-archive download guide button. |
| `GROUP_NAME` | `StreamVerseOG` | Primary group label in the delivery notice. |
| `GROUP_JOIN_LINK` | Empty | Primary group URL in the delivery notice. |
| `GROUP_NAME_2` | `StreamVerseOG Backup` | Secondary/Backup group label in the delivery notice. |
| `GROUP_JOIN_LINK_2` | Empty | Backup group URL in the delivery notice. |
| `INSTAGRAM_LABEL` | `Instagram` | Label used for the social link in the delivery notice. |
| `INSTAGRAM_LINK` | Empty | Instagram URL in the delivery notice. |
| `PORT` | `10000` | Flask health server port. |
| `DEBOUNCE_SEC` | `3.0` | Inactivity window before a pending indexing batch is processed. |
| `FLUSH_INTERVAL` | `1.0` | Background loop interval for checking ready batches. |
| `SEEN_TTL_SEC` | `21600` | In-memory duplicate/ZIP cache lifetime in seconds (6 hours by default). |
| `MAX_BUTTONS` | `20` | Maximum generated automatic-index buttons per post, including reserved space for extra buttons. |
| `MAX_BUTTON_LEN` | `56` | Maximum generated button-label length. |
| `DELETE_DELAY_SEC` | `120` | Delay before delivered file and bundle-header messages are deleted. |

### Topic map syntax

Topic maps use pipe-separated name-to-ID pairs:

```dotenv
TOPIC_MAP=Movies (Hindi):10|Movies (English):11|OTT Shows:12
```

Names are matched without case, punctuation, or spacing differences. The topic ID must belong to the group whose map is being configured.

If `BACKUP_TOPIC_MAP` is blank, the code reuses the primary MiddleMan topic ID in the Backup group. That is only correct when the two groups happen to use matching topic IDs. For independently created groups, configure a Backup mapping explicitly.

### Configure optional private MiddleMan mirrors

Up to eight numbered mirrors are supported. Each mirror needs its own group ID, topic map, and searchable-index topic ID:

```dotenv
MIDDLEMAN_MIRROR_1_CHAT_ID=-1003333333333
MIDDLEMAN_MIRROR_1_TOPIC_MAP=Movies (Hindi):31|Movies (English):32|OTT Shows:33
MIDDLEMAN_MIRROR_1_ALL_ADDED_SHOWS=34

MIDDLEMAN_MIRROR_2_CHAT_ID=-1004444444444
MIDDLEMAN_MIRROR_2_TOPIC_MAP=Movies (Hindi):41|Movies (English):42|OTT Shows:43
MIDDLEMAN_MIRROR_2_ALL_ADDED_SHOWS=44
```

Repeat for mirror numbers `1` through `8`. Gaps are allowed. Each mirror uses its own Telegram topic IDs; do not copy the primary group's numeric topic IDs unless they actually match.

---

## Telegram group setup and permissions

1. Create the bot with [@BotFather](https://t.me/BotFather) and set `BOT_TOKEN`.
2. Add the bot to the primary MiddleMan supergroup and enable forum topics.
3. Promote the bot to administrator in the primary MiddleMan group. Grant permissions to send messages/media and **Manage Topics**. Manage Topics is required for the automatic reopen → send → close behavior when an index topic is closed.
4. Add the bot to the member-facing Backup group and grant the permissions needed to publish messages/media and manage closed topics.
5. Add the bot to each optional private mirror group and grant the same publishing/topic-management permissions.
6. Add each human operator's Telegram user ID to `ADMIN_IDS`.
7. Record the chat ID and topic IDs for each group separately, then configure the matching environment variables.
8. Start a private conversation with the bot from each administrator account before using `/makepost` or standalone quick-link uploads.

The bot processes automatic-indexing input only from the configured primary MiddleMan group and only from users in `ADMIN_IDS`. Ordinary group members are not allowed to trigger the indexing pipeline.

### Current welcome-handler routing

The current `handle_chat_member` implementation checks member joins in `GROUP_CHAT_ID` and posts the configured welcome message into `SEARCH_SHOWS_HERE`. It does **not** currently listen for joins in `BACKUP_GROUP_CHAT_ID`. If the Backup group is the only group intended for public membership, verify this behavior against the desired member-onboarding flow before relying on the welcome feature there.

---

## Render deployment and health endpoints

The repository is designed to run as a Render Python Web Service.

| Render setting | Value |
|---|---|
| Repository | `FullStackFailures/StreamVerseBot` |
| Branch | `main` |
| Runtime | Python |
| Build command | `pip install -r requirements.txt` |
| Start command | `python main.py` |
| Root directory | Repository root |

Set all required application variables in **Render → Service → Environment**. Do not store production secrets in the repository.

### Health endpoints

The Flask server runs in a daemon thread alongside Telegram long polling.

| Endpoint | Response | Purpose |
|---|---|---|
| `GET /` | JSON containing `status: ok` and runtime counters | Health and basic process statistics. |
| `GET /ping` | `pong` | Lightweight HTTP probe. |
| `GET /_internal/keepalive` | HTTP `204` with the correct internal header; otherwise `404` | Private self-keep-alive endpoint. |

### Built-in Render self-keep-alive

When `RENDER=true` and `RENDER_EXTERNAL_URL` is present, the application starts a background thread that:

- Checks for HTTP inactivity every 10 seconds.
- Waits for 300 seconds (5 minutes) without external inbound HTTP activity before self-pinging.
- Sends a process-local random token in the `X-StreamVerse-Internal-Keepalive` header.
- Excludes correctly authenticated internal self-pings from the external-activity clock.
- Retries a failed attempt after a 60-second backoff and uses a 10-second request timeout.

The worker is disabled outside Render. It does not guarantee uptime, bypass platform policy, or wake a service after the process has already stopped. It also does not turn Telegram long polling into inbound HTTP activity; it measures requests received by the Flask service.

---

## Developer code map

The current repository is intentionally compact: most application behavior lives in `main.py`, while message templates are separated into `welcome_templates.py`.

| File / area | Responsibility |
|---|---|
| `main.py` — `Config` and environment helpers | Parses required settings, topic maps, IDs, and runtime tuning. |
| `main.py` — `_load_middleman_mirrors()` | Loads the optional numbered mirror-group configuration. |
| `main.py` — Flask health section | Exposes health routes and manages the Render self-ping worker. |
| `main.py` — MongoDB store helpers | Creates collections/indexes and persists download, bundle, movie, and publish records. |
| `main.py` — `_supported_private_payload()` | Converts supported Telegram messages into a common file payload. |
| `main.py` — `_shorten_with_gplinks()` | Creates a GPLinks short URL, falling back to the Telegram deep link. |
| `main.py` — `_deliver_token()` and `_redeem_token()` | Resolves individual/bundle tokens and sends file messages to the member. |
| `main.py` — `handle_message()` and `process_batch()` | Buffers administrator messages and builds automatic search-index posts. |
| `main.py` — `PostDraft` and wizard helpers | Holds the in-memory `/makepost` state machine, validation, bundles, preview, and editing. |
| `main.py` — `_publish_draft_to_group()` | Creates the MiddleMan post and saves the data required for future publishing. |
| `main.py` — `_publish_movie_core()` | Shared routine used by per-post Publish and bulk republishing. |
| `main.py` — `handle_private_upload()` | Routes active wizard input or creates a standalone quick link. |
| `main.py` — `handle_backup_forward()` | Legacy administrator-forward handler for the Backup group. |
| `main.py` — `on_startup()` and `main()` | Initialises locks/database/commands/background jobs, registers handlers, and starts long polling. |
| `welcome_templates.py` | HTML templates for member welcome and post-delivery deletion warnings. |
| `requirements.txt` | Pinned Python dependencies. |
| `.python-version` | Python runtime version. |
| `demo.env` | Existing environment/configuration file in the repository; review its contents before using or distributing it. |

### Runtime lifecycle

1. `main()` starts the Flask health server and conditionally starts the Render keep-alive thread.
2. `ApplicationBuilder` creates the Telegram application using `BOT_TOKEN`.
3. `on_startup()` creates the pending-batch lock, resolves `BOT_USERNAME` if empty, connects to MongoDB, and creates the required indexes.
4. The startup hook clears the global command menu and sets administrator command scopes.
5. The background flush loop drains ready batches and purges expired in-memory caches.
6. Telegram polling starts with all update types enabled and pending updates dropped.

### Implementation boundaries worth knowing

- Active `/makepost` drafts and automatic-indexing buffers are held in process memory, not in MongoDB.
- The MongoDB collections are the persistent source for download tokens, bundle hierarchies, post recreation, and publish records.
- Telegram `file_id` values are reused to send media; MongoDB is not a media-object store.
- GPLinks is optional. Link creation still works with the direct Telegram bot deep link when GPLinks is not configured or the API request fails.
- The bot uses a polling process and a Flask health thread in the same service; it is not split into independent workers/services in this repository.
- The repository currently has a single large application module rather than a multi-package architecture. The code map above identifies the main extension points.

---

## Security, privacy, and operational limits

### Secrets and deployment configuration

- Keep the production Telegram bot token, MongoDB URI/password, GPLinks API key, and invite links out of Git.
- Keep the real `.env` local or in the hosting provider's secret environment. The current `.gitignore` excludes `.env` but does not exclude `demo.env`.
- The current repository includes a tracked `demo.env` with environment-specific configuration fields. The repository inspection redacted credential values in its returned content, so their live validity could not be confirmed. Verify that the file contains placeholders only. If any committed value is active, treat it as exposed and rotate it (BotFather token, GPLinks key, MongoDB database-user credentials, and any exposed invite links as applicable).
- Do not paste production credentials into issues, screenshots, logs, or README examples.
- The logging layer includes Telegram bot-token redaction, but that is not a substitute for keeping secrets out of source control.

### Download links and access

- `ADMIN_IDS` protects administrator commands and administrator publishing callbacks.
- Member downloads are redeemed using tokenised bot deep links. The current source does not implement a separate member account, subscription, or allowlist check before delivering a valid token.
- Treat a valid download link as a bearer link: anyone who obtains it may attempt to redeem it.
- The source records creation timestamps and download counts, but the current code does not configure an automatic expiry/TTL for MongoDB download or bundle records.
- Automatic deletion removes the bot's delivered messages in the member's chat after the configured delay. It cannot retract a copy that a member has already saved, forwarded, or downloaded elsewhere.

### Content responsibility

The operator is responsible for ensuring that every file, poster, caption, link, and other item they publish or distribute is authorised for that use and complies with applicable copyright law, privacy requirements, Telegram rules, and third-party terms.

---

## Known implementation details

These points describe the current source behavior and are useful when operating or extending the project:

1. **Separate owner-only archive group:** no dedicated owner-only archive-group ID or handler is present in the current source. The `/makepost` file workflow uses the administrator's private chat with the bot, while automatic indexing uses the primary MiddleMan group.
2. **Welcome-message target:** the member-join handler listens to `GROUP_CHAT_ID`, not `BACKUP_GROUP_CHAT_ID`. Confirm that this matches the intended public-group membership model.
3. **Legacy Backup forwarding:** manual forwarding into the Backup group creates a simple index pointer, but forwarded content does not retain the original inline keyboard. The database-backed Publish action is the full-post recreation path.
4. **Automatic-index download links:** automatic posts can retain direct links to source messages in the primary MiddleMan group. Recreating those posts in Backup does not convert those source-message links into bot deep links.
5. **In-memory state:** a restart clears pending batches, seen/ZIP caches, and active drafts. MongoDB-backed token and post records remain available.
6. **Version labels:** the current source has legacy version strings in its comments and status/help messages, while the startup mode banner identifies the feature set as v6.11. Use the Git commit and dependency/runtime configuration as the authoritative source snapshot until a single release-version field is introduced.

---

## Responsible use and licence

This repository includes an MIT licence. Refer to [`LICENSE`](LICENSE) for the complete terms. The licence requires preservation of the copyright and permission notice in copies or substantial portions of the software.

Use StreamVerseBot only to index and distribute content you are authorised to share. Operators are responsible for their own deployments, group access policies, data, links, and the material distributed through their Telegram communities.

---

<p align="center">
  <strong>StreamVerseBot</strong><br />
  An automation system for Telegram media communities.<br />
  Built and maintained by <a href="https://github.com/FullStackFailures">The Fullstack Failures</a>.
</p>
