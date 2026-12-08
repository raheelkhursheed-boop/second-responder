# Second Responder

**No one should face a disaster alone.**

Second Responder is open, privacy-first public infrastructure for disaster response. It connects the people who want to help, and the organisations that have something to give, with the people who need it, using shared response protocols so that every crisis does not start from zero.

- Live site: **[secondresponder.ai](https://secondresponder.ai)**
- Open response protocols: [`protocols.json`](protocols.json) (also served at [secondresponder.ai/protocols.json](https://secondresponder.ai/protocols.json))
- Licences: code Apache-2.0, protocols and written content CC BY 4.0

---

## The problem

In every disaster, help arrives faster than anyone can organise it. First responders handle rescue and safety. Almost everything after that runs on goodwill, group chats and hashtags.

- **Offers go nowhere.** Companies and individuals want to give housing, transport, supplies or skills, but there is no trusted place to say so or to be found.
- **Requests get lost.** People in need post on social media or call whoever they know, and urgent asks are buried under reposts and stale information.
- **No one can verify.** Responders cannot tell which offers are real, which volunteers are qualified, or which requests have already been met.
- **Everything restarts each time.** Each crisis rebuilds its spreadsheets, WhatsApp groups and volunteer lists from nothing, then throws them away.

Disasters do not lack goodwill. They lack the connective tissue that turns it into the right help, in the right place, in hours rather than weeks.

## Where this comes from

Second Responder grows out of more than a decade of citizen-led crisis response, starting with the 2014 Kashmir floods, when a volunteer effort (JKFloodRelief.org, later INCrisisRelief.org) was stood up within 24 hours to sort rescue requests and route relief supplies across the country. The same playbook was reused for the Nepal earthquake, the Chennai floods and Covid-19, each time improvised and each time abandoned when the news moved on. Lessons from that work were published in a [peer-reviewed book chapter](https://doi.org/10.4018/978-1-4666-9688-4.ch015).

Second Responder turns that playbook into maintained, open infrastructure that is ready before the next crisis, for anyone to run.

## How it works

1. **Sign up before the crisis.** Volunteers register once with their skills, availability and area. Organisations (companies, NGOs, public agencies, community groups) list what they can offer: shelter, transport, supplies, connectivity, staff.
2. **Start from a protocol.** Every response begins from an open protocol for the type of disaster: the calls for help to expect, what to mobilise in each phase (rescue, relief, rehabilitation), and when the loop is closed. Protocols are adjusted for weather, phase and the people affected, and build on the [Sphere](https://spherestandards.org/) humanitarian standards.
3. **Match need to the nearest fit.** Requests and offers flow into one matching step by location, type of help and availability. A person approves every safety-relevant match; software assists, people decide.
4. **Close the loop.** A request is only done when the person who asked confirms help arrived, and what ran short or went unused feeds back into the protocol.

At launch, volunteers are routed through vetted partner organisations rather than matched directly with strangers.

## Principles

- **Open by design.** Code, database schema and protocols are public under open licences, so any NGO, city or government can inspect, adapt and run it.
- **Your data, your call.** Only the fields a response needs; allow-listed values; consent recorded per purpose; every person can see or delete their own record at any time with a private link. No analytics, trackers, third-party scripts or third-party fonts, and a strict Content Security Policy.
- **People decide.** Humans approve every safety-relevant decision.
- **Built to outlast its founders.** Small, dependency-free, cheap to host, with one shared core run as separate per-country deployments that keep data in-country and can be maintained by local institutions.

## Architecture

The whole system is deliberately small so that a local team can maintain it.

```
Browser (static HTML/CSS, a few lines of vanilla JS, no framework, no build step)
   │
   ├── /join  ──POST──▶  functions/api/join.js  ──▶  D1 (SQLite): volunteers, partners, events
   ├── /me    ──POST──▶  functions/api/me.js    ──▶  view or delete own record by private token
   └── /protocols.json   (open data, CC BY 4.0)

Hosting: Cloudflare Pages + Pages Functions + D1, all on free tiers.
```

| Path | What it does |
| --- | --- |
| `index.html` | Public site: how it works, protocols, founder's note, principles |
| `join.html` | Chooser between the volunteer and partner pages (old `/join?for=` links redirect) |
| `volunteer.html`, `partner.html`, `assets/join.js`, `assets/onboard.css` | Onboarding: what each role involves, what happens next, the sign-up form and a FAQ. India first |
| `thanks.html`, `me.html`, `assets/me.js` | Shows the private link once; lets anyone see or delete their own record |
| `privacy.html` | Privacy notice |
| `protocols.json` | Draft response protocols (flood, earthquake, wildfire, flash flood) as open data |
| `functions/api/join.js` | Validates sign-ups against allow-lists, records consent, stores them |
| `functions/_options.js` | The allow-lists: Indian states, languages, skills, resource types and so on. `node tools/check-forms.mjs` checks the forms match |
| `functions/api/me.js` | View or delete a record with its private token |
| `db/schema.sql` | Database schema: `volunteers`, `partners`, `events` |
| `db/migrations/` | Changes to apply to databases created before a schema change |
| `wrangler.toml` | Hosting bindings (production and preview databases) |
| `_headers` | Security headers, including the Content Security Policy |
| `fonts/` | Self-hosted Public Sans and IBM Plex Mono (SIL OFL) |

**Privacy mechanics.** At sign-up each person gets a random 192-bit token in their private link. Only its SHA-256 hash is stored, so the database alone cannot be used to open anyone's record. The token travels in the URL fragment and the request body, never in a query string or server log. The `events` table records what happened to a record (created, viewed, deleted) without copying any personal data into it. Preview deployments write to a separate database, so tests never touch real sign-ups.

## Status

| Area | State |
| --- | --- |
| Public site and open protocols | Live at secondresponder.ai since December 2026 |
| Volunteer and partner onboarding, see-or-delete-your-data | Live, tested end to end |
| Confirmation email with private link | Built on the `email-resend` branch; goes live once the sending account is set up |
| Response protocols | v0.1 draft (flood, earthquake, wildfire, flash flood), open for review by partners and emergency managers |
| Matching, needs board, coordinator view | Designed, not yet built |

## Roadmap

1. **Foundation (now).** Partner onboarding with vetted NGOs; protected admin view for reviewing sign-ups; protocols reviewed by emergency managers; advisory board with one emergency manager per launch country.
2. **Matching MVP.** Organisation-first matching layer: item-level needs board with priority and freshness, pledges made against protocol items before a crisis that activate when one is declared, and coordinator override.
3. **First pilots.** A wildfire-season pilot in Canada with a partner NGO and a monsoon flood pilot in India with state inter-agency groups, each followed by a public report.
4. **Resilience and reach.** Offline-first intake (SMS through telco partners, low-bandwidth web, partners filing on behalf of others); per-country deployments with in-country data residency, local languages and local verification; integration with public systems such as Nepal's BIPAD portal.
5. **Maintenance by design.** Documentation and deployment templates so that NGOs and public agencies can run and govern their own instance, and protocols that improve after every response.

## Run your own

Requirements: Node.js 18+ and a free Cloudflare account.

```sh
# 1. Create a database and apply the schema
npx wrangler d1 create secondresponder
npx wrangler d1 execute secondresponder --local --file=db/schema.sql

# 2. Put the new database id in wrangler.toml (the `WAITLIST` KV binding is a legacy of the first waitlist; your copy can drop it)

# 3. Run locally
npx wrangler pages dev .
# open http://localhost:8788
```

To deploy, create a Cloudflare Pages project from this repository with no build command and the repository root as the output directory, apply the schema to the remote database (`--remote` instead of `--local`), and add your domain.

## Contributing

Feedback on the response protocols is especially welcome from emergency managers, relief organisations and people with lived experience of disasters. Open an issue, or write to privacy@secondresponder.ai for anything about personal data.

## Licence

- Code: [Apache License 2.0](LICENSE).
- Response protocols (`protocols.json`) and written content: [Creative Commons Attribution 4.0](LICENSE-PROTOCOLS). Use, adapt and share them, with credit to Second Responder.
- Fonts: SIL Open Font License (see [`fonts/OFL.txt`](fonts/OFL.txt)).
