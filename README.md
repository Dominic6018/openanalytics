# OpenAnalytics

OpenAnalytics is an open-source web analytics platform designed around visitor privacy. Add one small script to your website, and you can see visitors, traffic sources, popular pages, conversions and revenue in a single dashboard.

It uses no cookies and never stores visitors' IP addresses. You can install the whole system on your own server, so your analytics data does not have to be handed to an outside analytics company.

## What problem does it solve?

To run a website well, you need to know how many people visit and where they leave. Many analytics tools answer that by tracking visitors with cookies and keeping the collected data on the vendor's servers.

OpenAnalytics brings three things together:

- **The metrics you need**: visits, sources, conversions, performance and revenue in one place.
- **Protection for visitors**: by default, a visitor is not recognized for longer than a day.
- **Ownership of your data**: when you host it yourself, the data is stored on your server.

## Key features

### Traffic analytics

- **Overview**: visitors, pageviews, bounce rate and average visit time for any period you choose.
- **Sources**: where visits begin, such as search, social media or other websites. Visits from AI services such as ChatGPT, Claude and Perplexity are also reported separately.
- **Pages, locations and devices**: top pages, entry and exit pages, countries and cities, browsers and operating systems.
- **Realtime**: who is on the site now and which page they are viewing, updated without refreshing.

### Conversions and results

- **Custom events**: record actions such as sign-up clicks or downloads, using an HTML attribute, a dashboard rule or JavaScript.
- **Funnels**: define a series of steps and see how many visitors drop out at each one.
- **Revenue**: connect a Stripe or Polar account to see revenue and refunds. You can also choose to link payments to the visits that led to them.
- **Web performance**: measure the loading speed, responsiveness and visual stability that real visitors experience, based on Core Web Vitals.

### Sharing and integrations

- **Teams**: assign owner, admin or viewer access for each site.
- **Public dashboards and widgets**: share a read-only view that needs no login, or embed a metric in another web page.
- **AI access**: ask the built-in assistant about your data, or connect an external AI tool that supports MCP.
- **API and command-line tool**: read your analytics from other systems or from a terminal.
- **Data transfer**: import existing data from Plausible and Umami, and export the data you collect.

## How does it work?

Data passes through five stages between a visitor opening a page and a number appearing in your dashboard.

1. **Collect**: the tracking script on your website detects pageviews and events and sends them to the collection server. The script is kept within 10 KB when compressed.
2. **Validate and anonymize**: the collection server checks the data and filters out bots and visitors who have opted out of tracking. The IP address is used to derive an anonymous identifier and a location, and is not stored.
3. **Queue safely**: the server confirms receipt only after the validated events have been saved to a queue. If the processing server stops for a while, queued events remain there and are processed once it recovers.
4. **Process and summarize**: the processing server writes queued events to the analytics database. It starts a new visit after more than 30 minutes of inactivity and prepares summaries so that reports load quickly.
5. **Query and display**: when you open the dashboard, the system checks your permissions and returns the results. Analytics queries go through a dedicated gateway that runs only pre-approved queries.

Realtime data follows a separate path. Open pages send small, regular signals that show a visitor is present. These signals last about five minutes and are not kept as history.

## System components

Each role is handled by a separate service.

| Component         | Role                                                                                     |
| ----------------- | ---------------------------------------------------------------------------------------- |
| Tracking script   | Detects pageviews and events in the visitor's browser.                                   |
| Collection server | Validates and anonymizes events, then saves them to the queue.                           |
| Processing server | Stores and summarizes events, and handles tasks such as sending email and deleting data. |
| API server        | Manages login, permissions, site settings and integrations.                              |
| Query gateway     | Handles the application's analytics queries and runs only those that are approved.       |
| Realtime server   | Streams current visitor activity to the dashboard.                                       |
| Dashboard         | The web interface for viewing results and managing settings.                             |

Data is stored according to its purpose.

| Data store | What it holds                                                                   |
| ---------- | ------------------------------------------------------------------------------- |
| PostgreSQL | Accounts, sites, permissions and settings                                       |
| ClickHouse | Visitor events and summarized results                                           |
| Valkey     | Events waiting to be processed and realtime presence, in two separate instances |

## How visitor privacy is protected

- **No cookies.** No visitor identifier is stored on the device. The script does keep a few technical values in browser storage, such as unsent events and consent status, and you can turn this off.
- **Anonymous identifiers change daily.** They are calculated differently for each site and replaced at midnight UTC. Visits to different sites are not linked.
- **IP addresses are not stored.** Locations are looked up in a database on your own server, so IP addresses are not sent to an outside location service.
- **Opt-out signals are respected.** Global Privacy Control and Do Not Track are honored by default.
- **Sensitive input is not collected.** The script does not capture keystrokes or form values, or record visitors' screens.

Identifying signed-in users and linking payments to visits are optional features that you must enable yourself. They can recognize a visitor across several days or connect a visitor to an order, so you are responsible for obtaining any consent required.

## Getting started

1. **Install**: set up OpenAnalytics on your server.
2. **Create an account**: open the dashboard and create the first account. Do this immediately after installation, because the first person to reach the dashboard can claim it.
3. **Add a site**: register the website you want to analyze and get its tracking script.
4. **Insert the script**: paste the script into your website. Installation guides cover common platforms, including Next.js, React, Vue and WordPress.
5. **View results**: metrics appear in the dashboard as visits come in.

## Installation requirements

- A Linux server with Docker and Docker Compose
- About 4 GB of memory and 25 GB of free disk space
- Four domain names pointing to the server, for the dashboard, API, collection and realtime services

Some features need additional setup.

| Feature                          | What it needs                                 |
| -------------------------------- | --------------------------------------------- |
| Email login and team invitations | An email delivery service                     |
| Country and city reports         | A location database file                      |
| AI assistant                     | An API key for OpenAI or a compatible service |
| Data import and export           | S3-compatible storage                         |

If you skip any of these, only the related feature is unavailable. Everything else works normally. For detailed installation, backup and upgrade instructions, see the SELF-HOSTING.md file in this repository.

## License

OpenAnalytics is released under the MIT license. If you modify the source code and offer it as a network service, you must make your modified source code available to the users of that service.

The tracking script that runs on your website is licensed under MIT. Installing it does not place any MIT obligations on your website.

This repository is based on the OpenAnalytics project by OpenLabs. The OpenAnalytics name is not covered by the license.
