# clasp-skill

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill for managing Google Apps Script projects from the terminal using [clasp](https://github.com/nicholaschiasson/clasp) CLI.

## What it does

This skill gives Claude Code full knowledge of the Google Apps Script ecosystem, enabling it to:

- **Create, develop, and deploy** Apps Script projects entirely from the terminal
- **Write TypeScript** code for any Google Workspace automation (Forms, Sheets, Docs, Slides, Gmail, Calendar, Drive, etc.)
- **Proactively suggest** Apps Script solutions when you describe a problem it can solve — even if you don't mention Google
- **Handle the full workflow**: project creation, local development, `clasp push`, versioning, and deployment

## What's included

The skill contains comprehensive knowledge of:

- **All Google services** accessible from Apps Script (20+ services with their global objects and capabilities)
- **50+ real-world use cases** organized by category (email automation, data collection, document generation, monitoring, web apps, integrations)
- **Complete OAuth scopes reference** for every Google API
- **Code patterns** for common tasks (Forms, Sheets, web apps, triggers, external APIs, JDBC, document templates)
- **Proactive suggestion guide** — a mapping of user scenarios to Apps Script solutions
- **Limits and quotas** (runtime limits, daily quotas, storage limits)
- **Troubleshooting** for common clasp/Apps Script issues

## Prerequisites

1. **Node.js** >= 20.0.0
2. **clasp CLI** installed globally:
   ```bash
   npm install -g @google/clasp
   ```
3. **Apps Script API** enabled at: https://script.google.com/home/usersettings
4. **Authenticated** with Google:
   ```bash
   clasp login
   ```

## Installation

### Claude Code skill

Copy or symlink the skill into your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/andreahaku/clasp-skill.git ~/Development/Claude/clasp-skill

# Symlink into Claude Code skills
ln -s ~/Development/Claude/clasp-skill ~/.claude/skills/clasp
```

The skill will appear as `/clasp` in Claude Code.

## Usage

### Direct invocation

```
/clasp a Google Form that collects event RSVPs with name, email, and dietary preferences
```

```
/clasp automate a Sheet that pulls crypto prices every hour
```

```
/clasp a web app that receives webhooks and logs them to a Sheet
```

### Proactive suggestions

The skill also teaches Claude to recognize scenarios where Apps Script is the right tool. For example, if you say:

> "I need to send personalized emails from a spreadsheet"

Claude will suggest:

> "This sounds like a great use case for Google Apps Script — I can build and deploy it from the terminal with `/clasp`. Want me to set it up?"

## Examples of what you can build

| Category | Examples |
|----------|----------|
| **Email** | Mail merge, auto-responders, email digests, Gmail→Sheet logger |
| **Forms** | Complex forms with branching, quiz scoring, registration systems |
| **Sheets** | Dashboard auto-refresh, data ETL, custom functions, cross-sheet sync |
| **Documents** | Invoice/contract generator, certificate creator, template-based generation |
| **Calendar** | Bulk event creation, booking systems, availability finders |
| **Monitoring** | API health checks, website change detection, price trackers |
| **Web Apps** | Landing pages, webhook receivers, REST API endpoints, internal dashboards |
| **Integrations** | Slack/Telegram notifications, Sheets↔Database sync, Zapier/Make replacement |

## Google Services accessible from Apps Script

Apps Script has native access to the entire Google ecosystem:

**Workspace:** Gmail, Sheets, Docs, Slides, Forms, Drive, Calendar, Contacts, Chat, Tasks
**Data:** BigQuery, Analytics, Looker Studio
**Cloud:** Cloud SQL (JDBC), Cloud Storage, Pub/Sub
**Utility:** UrlFetchApp (any REST API), HtmlService (web apps), PropertiesService (key-value store), CacheService, LockService
**Admin:** AdminDirectory, AdminReports
**Advanced:** YouTube, Google Ads, Classroom, People API

## License

MIT
