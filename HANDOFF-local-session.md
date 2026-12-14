# Handoff: mark-verification and mark-precheck, from the cloud session to a local Mac session

Paste the prompt below into the new local Claude Code session, started in the folder that holds
(or will hold) the two repos. Everything in this file is also in the prompt.

---

## Prompt to paste

```
I'm continuing work from a cloud Claude Code session on two Rails 8.1 apps:
SSLcom/mark-verification and SSLcom/mark-precheck. Both are fully pushed to main on GitHub;
pull first. Read each repo's CLAUDE.md, README.md and docs/architecture.md before changing
anything: they hold the rules, the design and the plan.

Ground rules (from me, still in force):
- Commit straight to main in both repos. No pull requests, no deploys.
- Never print, paste or commit secrets or tokens (USPTO_TSDR_API_KEY, USPTO_ODP_API_KEY,
  MARK_VERIFICATION_TOKEN, CLM_SIMULATION_TOKEN, SECRET_KEY_BASE, anything in .env). Write them
  to .env without echoing; check for them with grep -c, never cat.
- Every customer-supplied URL or domain is fetched by mark-verification (SafeFetcher).
  mark-precheck fetches nothing from customer URLs itself.
- No shared database, storage or credentials between the two apps. (A shared Docker network
  is fine: it is how mark-precheck reaches mark-verification.)
- SSLcom/trustservices (CLM) is read-only reference. Don't edit app/services/certificate_manager
  or vendor/svg_tiny_ps anywhere.
- Ask me before creating any GitHub repository.
- No proxy bypass or disabled TLS in committed code; generic user agents; no AI model names in
  commits.
- Stop only processes you start, by PID.

Where things stand:
- mark-verification main is at 17e0842, mark-precheck main at 1966dd4. CI is green on both
  up to the previous commits; check the latest runs.
- This Mac: Docker without the Compose plugin; the standalone `docker-compose` is installed
  (possibly Colima). The repos were cloned into /tmp. Note that macOS clears /tmp on reboot,
  so consider re-cloning into a lasting folder (e.g. ~/src) and running the setup there.
- First run on the Mac failed in two ways, both now fixed on main:
  1. `docker compose` didn't exist → bin/docker-setup now falls back to docker-compose.
  2. mark-precheck couldn't reach mark-verification (host.docker.internal doesn't reach another
     container under Colima), so organization lookups and searches came back empty and ssl.com
     said "We couldn't tell who owns ssl.com" → both compose files now join the external Docker
     network `mark-net`, and mark-precheck calls http://mark-verification:3000. The setup scripts
     create the network.
  Also new on main: the landing page's "Check my domain" button stays disabled until "I'm not a
  robot" is ticked, and when mark-verification doesn't answer, the organization step says "We
  couldn't look up who owns <domain> just now" with a "Try again" button (not "couldn't tell").

First tasks:
1. cd into mark-verification, git pull, then: bin/docker-setup --no-token
   (keeps .env and its USPTO key, issues no new tokens, joins mark-net). If .env is missing
   (fresh clone), run plain bin/docker-setup instead: it asks for the USPTO TSDR key (hidden) and
   prints MARK_VERIFICATION_TOKEN and CLM_SIMULATION_TOKEN once; I paste those into the next step
   myself, so don't echo them.
2. cd into mark-precheck, git pull, then: bin/docker-setup
   (keeps the tokens in .env; asks for them, hidden, if missing). Not --demo: that mode only knows
   four made-up sample domains.
3. Check mark-precheck reaches mark-verification (expect HTTP 200):
   docker-compose exec web ruby -rnet/http -e 'u = URI(ENV.fetch("MARK_VERIFICATION_URL") + "/up"); puts "#{u} -> HTTP #{Net::HTTP.get_response(u).code}" rescue puts "unreachable: #{$!.class}"'
   If not 200: docker ps; grep -c "^MARK_VERIFICATION_TOKEN='\?." .env (1 or 0, not the token);
   docker-compose logs --tail=200 web worker | grep -iE "organization|verification|refused|401|unavailable".
4. Then I'll test in Safari: http://localhost:3001 (customer screens), http://localhost:8025
   (Mailpit, the emails), and the simulated CLM console linked from the token screen (port 3000).
   Expected: ssl.com resolves to "SSL.com" (Wikidata, site footer); trustage.com resolves to CMFG
   Life Insurance Company (its TLS certificate says TruStage), VMC on US registration 7907259 is
   "eligible with action" (the SVG isn't SVG Tiny PS), and CMC takes 2–4 minutes because of
   archive.org.

After that, the open items (ask me which next):
- CMC finishing in the background in mark-precheck (the archive check is slow).
- Extract the code meant to move into CLM (including Clm::PrevalidationCheck) behind a clear
  library boundary in mark-verification, separate from the simulation-only code.
- Replace mark-precheck's demo copy of the eligibility logic (Demo::Eligibility).
- Naming cleanup (evaluations.dry_run, tool_* names).
- My decision is pending on the 24-hour cache of tool results (recommendation: keep it for the
  pre-check only; real validation always fetches fresh).
- A real CAPTCHA in place of the placeholder (Precheck::BotCheck), and the AWS design.
```

---

## Background the prompt leaves out (for reference)

**Design.** CLM (TrustServices) is the only audited system and keeps its own evidence.
mark-verification is unaudited and stateless: it simulates the future CLM paths
(`/api/v1/validation/*`: domains/check, marks/discover, trademarks/search, marks/compare,
marks/assess, organizations/search, organizations/resolve, jobs/:id) and a partial CLM intake
(`/api/v1/teams/:team_id/organizations` with a `prevalidation` object of hints, plus a console
at `/clm/organizations/:id`). mark-precheck is the customer-facing pre-purchase check (Hotwire,
HAML, Tailwind). Hints go to CLM in `prevalidation`; CLM checks each one automatically, and
anything it can't confirm falls back to the manual process. Weak logo matches are labelled
"manual: Lead for the specialist", and only strong archive matches are proposed as hints.

**archive.org.** It is slow, not unavailable (pages 3.5–6 s, images about 8 s each). The archive
search fetches in parallel (6 at a time, 1 s between starts, 2 captures at once) with retries
(2 s, then 5 s), and nothing is cached so real validation always sees fresh data. If every
capture fails, the outcome is an error ("try again later"), never "not found".

**Contract tests.** mark-verification's `docs/openapi.yaml` is the contract. mark-verification
checks its own request-spec answers against it, and runs a daily live job against trustage.com
(`.github/workflows/live.yml`, `LIVE=1 bundle exec rspec spec/live`). mark-precheck keeps a copy
(`spec/contract/mark-verification.openapi.yaml`) and checks every request and stubbed answer
against it. Its test answers are recorded from a running mark-verification with
`bin/record-contract` (`--contract` only refreshes the copy), listed in
`spec/contract/manifest.yml`, with 1x1 placeholder images. After any API change in
mark-verification: refresh the copy, re-record if answers changed, run mark-precheck's specs.

**Checks.** In each repo: `bundle exec rspec && bundle exec standardrb && bundle exec brakeman -q
&& bin/rails zeitwerk:check`. Both need Ruby 4.0.10 and Postgres/Redis on the host (each
compose file can start just those: `docker-compose up -d postgres redis`; mark-verification uses
5432/6379, mark-precheck 5433/6380). mark-verification's specs need `USPTO_TSDR_API_KEY` set to
any value (they're stubbed). Last results: mark-verification 229 examples, mark-precheck 151, all
passing, standardrb and brakeman clean.

**Ports.** mark-verification 3000, mark-precheck 3001, Mailpit 8025.
