<div align="center">

# Awesome Self-Hosted Alternatives

**Cancel the subscription. Keep your data.**

109 self-hosted apps (mostly open source), listed by the paid service they replace.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
![Apps](https://img.shields.io/badge/apps-109-blue)

</div>

---

## Why this list?

[awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) is great, but it's huge, and it's sorted by software category. I wanted something that starts from the other end: I'm paying for X, what can I run instead?

So that's how this is organized. Find the service you use today in the "Instead of" column and you'll see a few good replacements next to it.

A few rules I try to stick to:

- Only projects that are still being worked on. Everything here had recent commits when it was added, and stale ones get removed.
- License labels on every entry. A lot of "open source alternatives" are actually open core or source-available, and you should know that before you move your data.
- Live star badges, so you can see at a glance how big each project is.

### License labels

| Label | Meaning |
|:-:|---|
| 🟢 | Open source under an OSI-approved license. |
| 🟡 | Open core: the main app is open source, some features are under a commercial license. |
| 🟠 | Source-available: free to self-host, but the license limits some uses (such as reselling it as a service). |

## Contents

- [Start here](#start-here)
- [📸 Photos, Video and Music](#-photos-video-and-music)
- [📁 Files, Sync and Backup](#-files-sync-and-backup)
- [🔐 Passwords, Security and Network](#-passwords-security-and-network)
- [📝 Notes, Docs and Knowledge](#-notes-docs-and-knowledge)
- [✅ Productivity and Planning](#-productivity-and-planning)
- [💬 Chat, Email and Social](#-chat-email-and-social)
- [🔖 Reading, Bookmarks and Search](#-reading-bookmarks-and-search)
- [🏠 Home and Money](#-home-and-money)
- [🤖 AI](#-ai)
- [🛠️ Developer and Business Tools](#-developer-and-business-tools)
- [Related lists](#related-lists)
- [Contributing](#contributing)

## Start here

If you're new to this, these five are a good place to start. They're popular, well documented, and each one replaces something a lot of people pay for:

1. **[Immich](https://github.com/immich-app/immich)** to stop paying for photo storage.
2. **[Vaultwarden](https://github.com/dani-garcia/vaultwarden)** for a password manager that works with the Bitwarden apps you may already know.
3. **[Jellyfin](https://github.com/jellyfin/jellyfin)** to stream your own movies and shows anywhere.
4. **[Pi-hole](https://github.com/pi-hole/pi-hole)** to block ads on every device at home.
5. **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** to know when any of the above goes down.

You don't need much hardware: an old laptop, a mini PC, a Raspberry Pi or a cheap cloud server is plenty for most of these. Almost everything here runs in [Docker](https://docs.docker.com/get-started/). Set up backups early (see [Kopia](https://github.com/kopia/kopia)), before you have data you'd hate to lose. [Caddy](https://github.com/caddyserver/caddy) is the easiest way to get HTTPS in front of your apps. And if you'd rather not open anything to the internet, use [Headscale](https://github.com/juanfont/headscale) or [NetBird](https://github.com/netbirdio/netbird) to reach your stuff over a private network.

## 📸 Photos, Video and Music

Your memories and your media library, on your own disks.

| Instead of | Use | What it does | License | Stars |
|---|---|---|---|---|
| Google Photos, iCloud Photos | [**Immich**](https://github.com/immich-app/immich) | Phone backup, face recognition, maps, shared albums. The closest thing to Google Photos. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/immich-app/immich?style=flat&label=) |
| Google Photos | [**PhotoPrism**](https://github.com/photoprism/photoprism) | AI-tagged photo library with search by place, color and subject. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/photoprism/photoprism?style=flat&label=) |
| Google Photos | [**LibrePhotos**](https://github.com/LibrePhotos/librephotos) | Photo manager with face clustering and an event timeline. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/LibrePhotos/librephotos?style=flat&label=) |
| Netflix, Plex | [**Jellyfin**](https://github.com/jellyfin/jellyfin) | Stream your movies and shows to any TV, phone or browser. No account, no tracking. | 🟢 GPL-2.0 | ![stars](https://img.shields.io/github/stars/jellyfin/jellyfin?style=flat&label=) |
| Spotify, Apple Music | [**Navidrome**](https://github.com/navidrome/navidrome) | Music server for your own collection. Works with dozens of Subsonic apps. | 🟢 GPL-3.0 | ![stars](https://img.shields.io/github/stars/navidrome/navidrome?style=flat&label=) |
| Audible | [**Audiobookshelf**](https://github.com/advplyr/audiobookshelf) | Audiobook and podcast server with progress sync and mobile apps. | 🟢 GPL-3.0 | ![stars](https://img.shields.io/github/stars/advplyr/audiobookshelf?style=flat&label=) |
| Kindle library | [**Calibre-Web**](https://github.com/janeczku/calibre-web) | Browse, read and send your ebooks from a Calibre library. | 🟢 GPL-3.0 | ![stars](https://img.shields.io/github/stars/janeczku/calibre-web?style=flat&label=) |
| Kindle, ComiXology | [**Kavita**](https://github.com/Kareadita/Kavita) | Reader for manga, comics and books, with a built-in web reader. | 🟢 GPL-3.0 | ![stars](https://img.shields.io/github/stars/Kareadita/Kavita?style=flat&label=) |
| ComiXology | [**Komga**](https://github.com/gotson/komga) | Comics and manga server with OPDS support. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/gotson/komga?style=flat&label=) |
| YouTube | [**PeerTube**](https://github.com/Chocobozzz/PeerTube) | Video hosting that federates with other instances. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/Chocobozzz/PeerTube?style=flat&label=) |

<div align="right"><a href="#contents">⬆ back to top</a></div>

## 📁 Files, Sync and Backup

Stop paying per gigabyte.

| Instead of | Use | What it does | License | Stars |
|---|---|---|---|---|
| Google Drive, Dropbox, OneDrive | [**Nextcloud**](https://github.com/nextcloud/server) | Files, calendar, contacts and an app store of add-ons. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/nextcloud/server?style=flat&label=) |
| Google Drive, Dropbox | [**ownCloud Infinite Scale**](https://github.com/owncloud/ocis) | Fast file sync and sharing, written in Go. | 🟢 Apache-2.0 | ![stars](https://img.shields.io/github/stars/owncloud/ocis?style=flat&label=) |
| Dropbox | [**Seafile**](https://github.com/haiwen/seafile) | File sync focused on speed and reliability for large libraries. | 🟢 GPL-2.0 | ![stars](https://img.shields.io/github/stars/haiwen/seafile?style=flat&label=) |
| iCloud Drive sync | [**Syncthing**](https://github.com/syncthing/syncthing) | Sync folders between your devices directly, with no server in the middle. | 🟢 MPL-2.0 | ![stars](https://img.shields.io/github/stars/syncthing/syncthing?style=flat&label=) |
| WeTransfer | [**PsiTransfer**](https://github.com/psi-4ward/psitransfer) | Share big files with a link, no sign-up for the receiver. | 🟢 BSD-2-Clause | ![stars](https://img.shields.io/github/stars/psi-4ward/psitransfer?style=flat&label=) |
| Backblaze, iCloud Backup | [**Kopia**](https://github.com/kopia/kopia) | Encrypted, deduplicated backups to any storage you choose. | 🟢 Apache-2.0 | ![stars](https://img.shields.io/github/stars/kopia/kopia?style=flat&label=) |
| Pastebin | [**PrivateBin**](https://github.com/PrivateBin/PrivateBin) | Pastebin where the server never sees your text (encrypted in the browser). | 🟢 Zlib | ![stars](https://img.shields.io/github/stars/PrivateBin/PrivateBin?style=flat&label=) |

<div align="right"><a href="#contents">⬆ back to top</a></div>

## 🔐 Passwords, Security and Network

The services that guard everything else.

| Instead of | Use | What it does | License | Stars |
|---|---|---|---|---|
| 1Password, Bitwarden cloud | [**Vaultwarden**](https://github.com/dani-garcia/vaultwarden) | Lightweight server that works with all the official Bitwarden apps. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/dani-garcia/vaultwarden?style=flat&label=) |
| LastPass Teams | [**Passbolt**](https://github.com/passbolt/passbolt_api) | Password manager built for teams to share credentials. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/passbolt/passbolt_api?style=flat&label=) |
| Okta, Auth0 | [**Authentik**](https://github.com/goauthentik/authentik) | Single sign-on for all your self-hosted apps. | 🟡 MIT + enterprise | ![stars](https://img.shields.io/github/stars/goauthentik/authentik?style=flat&label=) |
| Okta | [**Authelia**](https://github.com/authelia/authelia) | Login portal and two-factor auth in front of your reverse proxy. | 🟢 Apache-2.0 | ![stars](https://img.shields.io/github/stars/authelia/authelia?style=flat&label=) |
| Auth0 | [**Keycloak**](https://github.com/keycloak/keycloak) | Enterprise-grade identity and access management. | 🟢 Apache-2.0 | ![stars](https://img.shields.io/github/stars/keycloak/keycloak?style=flat&label=) |
| Tailscale | [**Headscale**](https://github.com/juanfont/headscale) | Your own Tailscale control server. | 🟢 BSD-3-Clause | ![stars](https://img.shields.io/github/stars/juanfont/headscale?style=flat&label=) |
| Tailscale, Zerotier | [**NetBird**](https://github.com/netbirdio/netbird) | WireGuard mesh network with access controls. | 🟢 BSD-3 / AGPL-3.0 | ![stars](https://img.shields.io/github/stars/netbirdio/netbird?style=flat&label=) |
| Paid VPN apps (for reaching home) | [**wg-easy**](https://github.com/wg-easy/wg-easy) | WireGuard VPN with a simple web UI to reach your home network. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/wg-easy/wg-easy?style=flat&label=) |
| TeamViewer, AnyDesk | [**RustDesk**](https://github.com/rustdesk/rustdesk) | Remote desktop with your own relay server. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/rustdesk/rustdesk?style=flat&label=) |
| NextDNS, browser ad blockers | [**Pi-hole**](https://github.com/pi-hole/pi-hole) | Blocks ads and trackers for every device on your network. | 🟢 EUPL-1.2 | ![stars](https://img.shields.io/github/stars/pi-hole/pi-hole?style=flat&label=) |
| NextDNS | [**AdGuard Home**](https://github.com/AdguardTeam/AdGuardHome) | Network-wide ad blocking with encrypted DNS built in. | 🟢 GPL-3.0 | ![stars](https://img.shields.io/github/stars/AdguardTeam/AdGuardHome?style=flat&label=) |

<div align="right"><a href="#contents">⬆ back to top</a></div>

## 📝 Notes, Docs and Knowledge

Write, organize and sign without a subscription.

| Instead of | Use | What it does | License | Stars |
|---|---|---|---|---|
| Notion | [**AppFlowy**](https://github.com/AppFlowy-IO/AppFlowy) | Docs, wikis and databases with an offline-first desktop app. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/AppFlowy-IO/AppFlowy?style=flat&label=) |
| Notion, Miro | [**AFFiNE**](https://github.com/toeverything/AFFiNE) | Docs and whiteboard in one canvas. | 🟡 MIT + proprietary backend | ![stars](https://img.shields.io/github/stars/toeverything/AFFiNE?style=flat&label=) |
| Confluence, Notion | [**Outline**](https://github.com/outline/outline) | Fast, good-looking team wiki. | 🟠 BSL-1.1 | ![stars](https://img.shields.io/github/stars/outline/outline?style=flat&label=) |
| Confluence | [**BookStack**](https://github.com/BookStackApp/BookStack) | Wiki organized as shelves, books and pages. Very easy to run. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/BookStackApp/BookStack?style=flat&label=) |
| Confluence | [**Wiki.js**](https://github.com/requarks/wiki) | Modern wiki with Markdown, Git sync and many auth options. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/requarks/wiki?style=flat&label=) |
| Confluence, Notion | [**Docmost**](https://github.com/docmost/docmost) | Collaborative wiki with real-time editing. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/docmost/docmost?style=flat&label=) |
| Evernote | [**Joplin**](https://github.com/laurent22/joplin) | Notes and to-dos with end-to-end encrypted sync to your own server. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/laurent22/joplin?style=flat&label=) |
| Evernote, Obsidian | [**Trilium Notes**](https://github.com/TriliumNext/Trilium) | Hierarchical notes for building a large personal knowledge base. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/TriliumNext/Trilium?style=flat&label=) |
| Google Keep, Apple Notes | [**Memos**](https://github.com/usememos/memos) | Quick notes and a private timeline, like a personal Twitter. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/usememos/memos?style=flat&label=) |
| Google Docs | [**CryptPad**](https://github.com/cryptpad/cryptpad) | End-to-end encrypted office suite: docs, sheets, forms and more. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/cryptpad/cryptpad?style=flat&label=) |
| Miro | [**Excalidraw**](https://github.com/excalidraw/excalidraw) | Hand-drawn style whiteboard with live collaboration. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/excalidraw/excalidraw?style=flat&label=) |
| Lucidchart, Visio | [**draw.io**](https://github.com/jgraph/drawio) | Diagrams and flowcharts. | 🟢 Apache-2.0 | ![stars](https://img.shields.io/github/stars/jgraph/drawio?style=flat&label=) |
| Adobe Acrobat | [**Stirling-PDF**](https://github.com/Stirling-Tools/Stirling-PDF) | Merge, split, sign, convert and OCR PDFs in your browser. | 🟡 MIT + proprietary | ![stars](https://img.shields.io/github/stars/Stirling-Tools/Stirling-PDF?style=flat&label=) |
| Scanner apps, filing cabinets | [**Paperless-ngx**](https://github.com/paperless-ngx/paperless-ngx) | Scan, OCR and auto-tag every document you own. | 🟢 GPL-3.0 | ![stars](https://img.shields.io/github/stars/paperless-ngx/paperless-ngx?style=flat&label=) |
| DocuSign | [**Documenso**](https://github.com/documenso/documenso) | Document signing with a clean UI and an API. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/documenso/documenso?style=flat&label=) |
| DocuSign, PandaDoc | [**DocuSeal**](https://github.com/docusealco/docuseal) | Build fillable forms and collect signatures. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/docusealco/docuseal?style=flat&label=) |

<div align="right"><a href="#contents">⬆ back to top</a></div>

## ✅ Productivity and Planning

Projects, tasks, calendars and forms.

| Instead of | Use | What it does | License | Stars |
|---|---|---|---|---|
| Jira, Linear | [**Plane**](https://github.com/makeplane/plane) | Issues, sprints and roadmaps for software teams. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/makeplane/plane?style=flat&label=) |
| Trello | [**WeKan**](https://github.com/wekan/wekan) | Kanban boards with swimlanes and checklists. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/wekan/wekan?style=flat&label=) |
| Trello | [**Kanboard**](https://github.com/kanboard/kanboard) | Minimal Kanban board. Tiny and fast. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/kanboard/kanboard?style=flat&label=) |
| Todoist, Microsoft To Do | [**Vikunja**](https://github.com/go-vikunja/vikunja) | To-do lists with list, Kanban, Gantt and table views. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/go-vikunja/vikunja?style=flat&label=) |
| Calendly | [**Cal.com**](https://github.com/calcom/cal.com) | Booking pages and scheduling links. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/calcom/cal.com?style=flat&label=) |
| Google Calendar and Contacts sync | [**Radicale**](https://github.com/Kozea/Radicale) | Small CalDAV and CardDAV server for your calendars and contacts. | 🟢 GPL-3.0 | ![stars](https://img.shields.io/github/stars/Kozea/Radicale?style=flat&label=) |
| Typeform, SurveyMonkey | [**Formbricks**](https://github.com/formbricks/formbricks) | Surveys and in-app feedback forms. | 🟡 AGPL-3.0 + enterprise | ![stars](https://img.shields.io/github/stars/formbricks/formbricks?style=flat&label=) |
| Typeform, Google Forms | [**HeyForm**](https://github.com/heyform/heyform) | Conversational forms with a drag-and-drop builder. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/heyform/heyform?style=flat&label=) |
| Toggl, Harvest | [**Kimai**](https://github.com/kimai/kimai) | Time tracking with timesheets and invoices. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/kimai/kimai?style=flat&label=) |
| Airtable | [**NocoDB**](https://github.com/nocodb/nocodb) | Turns any database into a smart spreadsheet. | 🟠 Sustainable Use | ![stars](https://img.shields.io/github/stars/nocodb/nocodb?style=flat&label=) |
| Airtable | [**Teable**](https://github.com/teableio/teable) | Spreadsheet-style database built on Postgres. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/teableio/teable?style=flat&label=) |

<div align="right"><a href="#contents">⬆ back to top</a></div>

## 💬 Chat, Email and Social

Talk to people without renting the room.

| Instead of | Use | What it does | License | Stars |
|---|---|---|---|---|
| Slack | [**Mattermost**](https://github.com/mattermost/mattermost) | Team chat with channels, threads and integrations. | 🟡 AGPL-3.0 + enterprise | ![stars](https://img.shields.io/github/stars/mattermost/mattermost?style=flat&label=) |
| Slack, Microsoft Teams | [**Rocket.Chat**](https://github.com/RocketChat/Rocket.Chat) | Team and customer chat with federation. | 🟡 MIT + enterprise | ![stars](https://img.shields.io/github/stars/RocketChat/Rocket.Chat?style=flat&label=) |
| Slack | [**Zulip**](https://github.com/zulip/zulip) | Chat organized by topics, great for async teams. | 🟢 Apache-2.0 | ![stars](https://img.shields.io/github/stars/zulip/zulip?style=flat&label=) |
| Discord, WhatsApp | [**Synapse (Matrix)**](https://github.com/element-hq/synapse) | Matrix homeserver. Use it with the Element apps for encrypted chat. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/element-hq/synapse?style=flat&label=) |
| Zoom, Google Meet | [**Jitsi Meet**](https://github.com/jitsi/jitsi-meet) | Video meetings in the browser, no account needed. | 🟢 Apache-2.0 | ![stars](https://img.shields.io/github/stars/jitsi/jitsi-meet?style=flat&label=) |
| Gmail, Outlook | [**Stalwart**](https://github.com/stalwartlabs/stalwart) | All-in-one mail server (JMAP, IMAP, SMTP) written in Rust. | 🟡 AGPL-3.0 + enterprise | ![stars](https://img.shields.io/github/stars/stalwartlabs/stalwart?style=flat&label=) |
| Gmail, Outlook | [**mailcow**](https://github.com/mailcow/mailcow-dockerized) | Full mail server suite with webmail, in Docker. | 🟢 GPL-3.0 | ![stars](https://img.shields.io/github/stars/mailcow/mailcow-dockerized?style=flat&label=) |
| Mailchimp, Substack mailing | [**listmonk**](https://github.com/knadh/listmonk) | Newsletter and mailing list manager. One binary, very fast. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/knadh/listmonk?style=flat&label=) |
| Intercom, Zendesk | [**Chatwoot**](https://github.com/chatwoot/chatwoot) | Customer support inbox for chat, email and social. | 🟡 MIT + enterprise | ![stars](https://img.shields.io/github/stars/chatwoot/chatwoot?style=flat&label=) |
| X (Twitter) | [**Mastodon**](https://github.com/mastodon/mastodon) | Social network server in the fediverse. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/mastodon/mastodon?style=flat&label=) |
| Reddit | [**Lemmy**](https://github.com/LemmyNet/lemmy) | Link aggregator and forums in the fediverse. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/LemmyNet/lemmy?style=flat&label=) |

<div align="right"><a href="#contents">⬆ back to top</a></div>

## 🔖 Reading, Bookmarks and Search

Save things for later, read them, find more.

| Instead of | Use | What it does | License | Stars |
|---|---|---|---|---|
| Pocket (shut down in 2025) | [**Karakeep**](https://github.com/karakeep-app/karakeep) | Bookmarks, notes and images with AI auto-tagging. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/karakeep-app/karakeep?style=flat&label=) |
| Pocket, Raindrop.io | [**Linkwarden**](https://github.com/linkwarden/linkwarden) | Bookmarks with full-page archives so links never rot. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/linkwarden/linkwarden?style=flat&label=) |
| Pocket, Instapaper | [**wallabag**](https://github.com/wallabag/wallabag) | Read-it-later app with browser extensions and mobile apps. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/wallabag/wallabag?style=flat&label=) |
| Feedly, Inoreader | [**FreshRSS**](https://github.com/FreshRSS/FreshRSS) | Feature-rich RSS reader. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/FreshRSS/FreshRSS?style=flat&label=) |
| Feedly | [**Miniflux**](https://github.com/miniflux/v2) | Minimalist, very fast RSS reader. | 🟢 Apache-2.0 | ![stars](https://img.shields.io/github/stars/miniflux/v2?style=flat&label=) |
| Google Search | [**SearXNG**](https://github.com/searxng/searxng) | Private metasearch engine that combines many sources. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/searxng/searxng?style=flat&label=) |
| Google Translate, DeepL | [**LibreTranslate**](https://github.com/LibreTranslate/LibreTranslate) | Machine translation API that runs fully offline. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/LibreTranslate/LibreTranslate?style=flat&label=) |

<div align="right"><a href="#contents">⬆ back to top</a></div>

## 🏠 Home and Money

Your house, your budget, your recipes.

| Instead of | Use | What it does | License | Stars |
|---|---|---|---|---|
| Mint (shut down in 2024), YNAB | [**Actual Budget**](https://github.com/actualbudget/actual) | Envelope budgeting that syncs across devices. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/actualbudget/actual?style=flat&label=) |
| Mint, Quicken | [**Firefly III**](https://github.com/firefly-iii/firefly-iii) | Personal finance manager with rules and reports. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/firefly-iii/firefly-iii?style=flat&label=) |
| Paprika, recipe sites | [**Mealie**](https://github.com/mealie-recipes/mealie) | Recipe manager: import from any URL, plan meals, make shopping lists. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/mealie-recipes/mealie?style=flat&label=) |
| Paprika | [**Tandoor Recipes**](https://github.com/TandoorRecipes/recipes) | Recipes, meal plans and shopping lists for families. | 🟠 AGPL-3.0 + Commons Clause | ![stars](https://img.shields.io/github/stars/TandoorRecipes/recipes?style=flat&label=) |
| Google Maps Timeline | [**Dawarich**](https://github.com/Freika/dawarich) | Your location history, imported and kept by you. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/Freika/dawarich?style=flat&label=) |
| Google Home, SmartThings | [**Home Assistant**](https://github.com/home-assistant/core) | Smart home hub that works with thousands of devices, locally. | 🟢 Apache-2.0 | ![stars](https://img.shields.io/github/stars/home-assistant/core?style=flat&label=) |
| Browser start pages | [**Homepage**](https://github.com/gethomepage/homepage) | Dashboard for all your self-hosted services, with live widgets. | 🟢 GPL-3.0 | ![stars](https://img.shields.io/github/stars/gethomepage/homepage?style=flat&label=) |
| iGoogle-style dashboards | [**Glance**](https://github.com/glanceapp/glance) | Feeds, weather, markets and more on one fast page. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/glanceapp/glance?style=flat&label=) |

<div align="right"><a href="#contents">⬆ back to top</a></div>

## 🤖 AI

Chat with AI models that run on your own hardware.

| Instead of | Use | What it does | License | Stars |
|---|---|---|---|---|
| ChatGPT | [**Open WebUI**](https://github.com/open-webui/open-webui) | ChatGPT-style interface for local or API models. | 🟠 Open WebUI License | ![stars](https://img.shields.io/github/stars/open-webui/open-webui?style=flat&label=) |
| ChatGPT, OpenAI API | [**Ollama**](https://github.com/ollama/ollama) | Run open models locally with one command. Pairs with Open WebUI. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/ollama/ollama?style=flat&label=) |

<div align="right"><a href="#contents">⬆ back to top</a></div>

## 🛠️ Developer and Business Tools

Ship, monitor and run a business.

| Instead of | Use | What it does | License | Stars |
|---|---|---|---|---|
| GitHub, GitLab | [**Gitea**](https://github.com/go-gitea/gitea) | Lightweight Git hosting with issues, pull requests and CI. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/go-gitea/gitea?style=flat&label=) |
| GitHub Actions, CircleCI | [**Woodpecker CI**](https://github.com/woodpecker-ci/woodpecker) | Simple container-based CI engine. | 🟢 Apache-2.0 | ![stars](https://img.shields.io/github/stars/woodpecker-ci/woodpecker?style=flat&label=) |
| Heroku, Vercel, Netlify | [**Coolify**](https://github.com/coollabsio/coolify) | Deploy apps, databases and services to your own servers. | 🟢 Apache-2.0 | ![stars](https://img.shields.io/github/stars/coollabsio/coolify?style=flat&label=) |
| Heroku, Vercel | [**Dokploy**](https://github.com/Dokploy/dokploy) | Deploy apps with Docker and Traefik from a web UI. | 🟡 Apache-2.0 + proprietary | ![stars](https://img.shields.io/github/stars/Dokploy/dokploy?style=flat&label=) |
| Heroku | [**CapRover**](https://github.com/caprover/caprover) | One-click apps and git-push deploys. | 🟢 Apache-2.0 | ![stars](https://img.shields.io/github/stars/caprover/caprover?style=flat&label=) |
| Firebase | [**Supabase**](https://github.com/supabase/supabase) | Postgres database, auth, storage and realtime APIs. | 🟢 Apache-2.0 | ![stars](https://img.shields.io/github/stars/supabase/supabase?style=flat&label=) |
| Firebase | [**PocketBase**](https://github.com/pocketbase/pocketbase) | Backend in a single file: database, auth, files and admin UI. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/pocketbase/pocketbase?style=flat&label=) |
| Firebase | [**Appwrite**](https://github.com/appwrite/appwrite) | Backend for web and mobile apps: auth, database, functions. | 🟢 BSD-3-Clause | ![stars](https://img.shields.io/github/stars/appwrite/appwrite?style=flat&label=) |
| Google Analytics | [**Plausible**](https://github.com/plausible/analytics) | Simple, cookie-free web analytics. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/plausible/analytics?style=flat&label=) |
| Google Analytics | [**Umami**](https://github.com/umami-software/umami) | Privacy-friendly analytics with a clean dashboard. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/umami-software/umami?style=flat&label=) |
| Google Analytics | [**Matomo**](https://github.com/matomo-org/matomo) | Full-featured analytics with heatmaps and funnels. | 🟢 GPL-3.0 | ![stars](https://img.shields.io/github/stars/matomo-org/matomo?style=flat&label=) |
| Mixpanel, Amplitude | [**PostHog**](https://github.com/PostHog/posthog) | Product analytics, session replay and feature flags. | 🟡 MIT + enterprise | ![stars](https://img.shields.io/github/stars/PostHog/posthog?style=flat&label=) |
| Sentry SaaS | [**Sentry (self-hosted)**](https://github.com/getsentry/self-hosted) | Error tracking, the same Sentry, on your servers. | 🟠 FSL-1.1 | ![stars](https://img.shields.io/github/stars/getsentry/self-hosted?style=flat&label=) |
| Datadog, New Relic | [**SigNoz**](https://github.com/SigNoz/signoz) | Logs, metrics and traces built on OpenTelemetry. | 🟡 MIT + enterprise | ![stars](https://img.shields.io/github/stars/SigNoz/signoz?style=flat&label=) |
| Datadog | [**Netdata**](https://github.com/netdata/netdata) | Real-time server monitoring with zero configuration. | 🟢 GPL-3.0 | ![stars](https://img.shields.io/github/stars/netdata/netdata?style=flat&label=) |
| UptimeRobot, Statuspage | [**Uptime Kuma**](https://github.com/louislam/uptime-kuma) | Uptime monitoring with alerts and status pages. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=flat&label=) |
| UptimeRobot | [**Gatus**](https://github.com/TwiN/gatus) | Health checks and status page, configured in YAML. | 🟢 Apache-2.0 | ![stars](https://img.shields.io/github/stars/TwiN/gatus?style=flat&label=) |
| LaunchDarkly | [**Unleash**](https://github.com/Unleash/unleash) | Feature flags and gradual rollouts. | 🟢 AGPL-3.0 | ![stars](https://img.shields.io/github/stars/Unleash/unleash?style=flat&label=) |
| Zapier, Make | [**n8n**](https://github.com/n8n-io/n8n) | Workflow automation with 400+ integrations and AI nodes. | 🟠 Sustainable Use | ![stars](https://img.shields.io/github/stars/n8n-io/n8n?style=flat&label=) |
| Zapier | [**Activepieces**](https://github.com/activepieces/activepieces) | No-code automation with a friendly builder. | 🟡 MIT + enterprise | ![stars](https://img.shields.io/github/stars/activepieces/activepieces?style=flat&label=) |
| IFTTT | [**Huginn**](https://github.com/huginn/huginn) | Agents that watch the web and act for you. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/huginn/huginn?style=flat&label=) |
| Bitly | [**Shlink**](https://github.com/shlinkio/shlink) | URL shortener with stats and an API. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/shlinkio/shlink?style=flat&label=) |
| Bitly | [**Dub**](https://github.com/dubinc/dub) | Link management with analytics and custom domains. | 🟡 AGPL-3.0 + enterprise | ![stars](https://img.shields.io/github/stars/dubinc/dub?style=flat&label=) |
| Salesforce, HubSpot | [**Twenty**](https://github.com/twentyhq/twenty) | Modern CRM that feels like Notion. | 🟡 AGPL-3.0 + enterprise | ![stars](https://img.shields.io/github/stars/twentyhq/twenty?style=flat&label=) |
| FreshBooks, QuickBooks invoicing | [**Invoice Ninja**](https://github.com/invoiceninja/invoiceninja) | Invoices, quotes, payments and expenses. | 🟠 Elastic-2.0 | ![stars](https://img.shields.io/github/stars/invoiceninja/invoiceninja?style=flat&label=) |
| Medium, Substack | [**Ghost**](https://github.com/TryGhost/Ghost) | Publishing platform with built-in newsletters and memberships. | 🟢 MIT | ![stars](https://img.shields.io/github/stars/TryGhost/Ghost?style=flat&label=) |

<div align="right"><a href="#contents">⬆ back to top</a></div>

## Related lists

- [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) - the big catalog. Go here when you want every option, not just the main ones.
- [r/selfhosted](https://www.reddit.com/r/selfhosted/) - good place to ask questions and see what other people run.

## Contributing

Missing something good? Spotted a project that's gone quiet? PRs are welcome. Have a quick look at [CONTRIBUTING.md](CONTRIBUTING.md) first.

If this saved you a subscription, a ⭐ helps other people find it.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this list. Each linked project has its own license.
