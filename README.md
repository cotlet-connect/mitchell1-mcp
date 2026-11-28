# Mitchell 1 ProDemand API integration and MCP server: connect Mitchell 1 ProDemand to ChatGPT, Claude and any AI agent

**Mitchell 1 ProDemand API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Mitchell 1 ProDemand account.** Mitchell 1 has no official MCP server and no ChatGPT or Claude app; its API goes to approved software providers and partners (checked 26 Nov 2026). Cotlet.dev connects your own signed-in Mitchell 1 ProDemand account to any AI agent, so you ask in plain words and the AI helps you build estimates, check TSBs and recalls by VIN and review bills per location.

## What you can ask

> Build a ProDemand estimate for a 2018 Ford F-150 water pump: labor time, parts and fluids, and give me the total at my labor rate.

> For these jobs, list the ProDemand labor time next to the time I give you from another guide and flag differences over 0.5 hours.

> List the TSBs, campaigns and recalls for this VIN in ProDemand, newest first, one line each.

> Open the wiring diagram for the cooling fan circuit on this car, download it, and explain symbols S309 and S310.

> For this vehicle, give me all fluid types and capacities on one page and the maintenance items due at 60,000 miles.

## What independent repair shop owners and service advisors ask their AI to do in Mitchell 1 ProDemand

From independent repair shop owners and service advisors' posts on Reddit, forums, review sites and the Mitchell 1 ProDemand help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Estimate with labor, parts and fluids | "Build a ProDemand estimate for a 2018 Ford F-150 water pump: labor time, parts and fluids, and give me the total at my labor rate." | When you ask |
| Book time next to other sources | "For these jobs, list the ProDemand labor time next to the time I give you from another guide and flag differences over 0.5 hours." | Your own endpoint, called from a sheet or n8n |
| TSBs, campaigns and recalls for a car | "List the TSBs, campaigns and recalls for this VIN in ProDemand, newest first, one line each." | When you ask |
| Wiring diagram and what the symbols mean | "Open the wiring diagram for the cooling fan circuit on this car, download it, and explain symbols S309 and S310." | When you ask |
| Fluid capacities and maintenance schedule | "For this vehicle, give me all fluid types and capacities on one page and the maintenance items due at 60,000 miles." | Your own endpoint, called from a sheet or n8n |
| Check billing against the bank | "List the Mitchell 1 statements for the last 6 months, which months show as unpaid, and the payment dates. Do not pay anything." | When you ask |
| Seats and licenses per location | "Which of my shop locations have an active ProDemand license, how many users on each, and what do we pay per location?" | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Mitchell 1 ProDemand API

Mitchell 1 gives its API to commercial software providers, enterprise customers and integration partners after a request and review, and requests from a single repair shop are not approved (checked 26 Nov 2026). With Cotlet.dev you build your own Mitchell 1 ProDemand API: show your AI agent a job once in your signed-in Mitchell 1 ProDemand account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/mitchell1

Endpoints you can build in a few minutes (none of them exists until you build it):

- `estimate-lines`: Labor, parts and fluids for a vehicle and a job
- `recalls-and-tsbs`: TSBs, campaigns and recalls for a VIN
- `fluid-capacities`: Fluid types and capacities for a vehicle
- `labor-time-compare`: ProDemand time next to the time you give, with differences flagged
- `billing-statements`: Statements, unpaid months and payment dates, read only
- `save-estimate`: Save the estimate lines in ProDemand after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/estimate-lines`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Mitchell 1 ProDemand tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"mitchell1":{"command":"uvx","args":["mitchell1-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t mitchell1-mcp .
docker run -i --rm -e COTLET_API_KEY mitchell1-mcp
```

Tools: `mitchell1_guide`, `mitchell1_status`, `mitchell1_open`, `mitchell1_read`, `mitchell1_click`, `mitchell1_type`, `mitchell1_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install mitchell1-mcp        # or run it once: uvx mitchell1-mcp connect
mitchell1-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 mitchell1_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 mitchell1_agent.py status    # is Mitchell 1 ProDemand ready in your Cotlet.dev account
python3 mitchell1_agent.py guide     # Mitchell 1 ProDemand screens and sign-in link
python3 mitchell1_agent.py read      # open Mitchell 1 ProDemand, read the page, close the browser
python3 mitchell1_agent.py tools     # list Cotlet.dev tools
python3 mitchell1_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Mitchell 1 ProDemand

These are real jobs Mitchell 1 ProDemand users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Mitchell 1 ProDemand account.

### Estimates and labor times

#### Can ChatGPT or Claude build an estimate in Mitchell 1 ProDemand with labor, parts and fluids for me?

Yes. With Cotlet, ChatGPT or Claude opens the Estimate Guide in your signed-in ProDemand account, picks the vehicle and job, reads labor time, parts and fluids, and works out the total at the labor rate you give it.

Ask your agent: "Build a ProDemand estimate for a 2018 Ford F-150 water pump with labor time, parts and fluids, and give me the total at 140 dollars an hour."

As an API endpoint: Yes. Do the estimate once with your agent in Cotlet and save it as an endpoint that takes a vehicle and a job, then call it from n8n, Make or a script.

#### Can ChatGPT or Claude compare book time in Mitchell 1 ProDemand with other sources for me?

Yes. With Cotlet, your agent looks up each job in the Labor Times section of your signed-in ProDemand account and lists the time next to the figure you give it from another guide. It flags every gap above the limit you set.

Ask your agent: "For these jobs, list the ProDemand labor time next to the time I give you from another guide and flag differences over 0.5 hours."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet that takes a job list and returns the gaps as JSON, then call it from n8n, Make or a script.

### Repair information

#### Can ChatGPT or Claude list the TSBs, campaigns and recalls for a car in Mitchell 1 ProDemand?

Yes. With Cotlet, your agent enters the VIN in your signed-in ProDemand account, opens the technical bulletins in 1Search Plus and lists TSBs, campaigns and recalls newest first, one line each.

Ask your agent: "List the TSBs, campaigns and recalls for this VIN in ProDemand, newest first, one line each."

As an API endpoint: Yes. Save the lookup as an endpoint in Cotlet that takes a VIN and returns the list as JSON, then call it from n8n, Make or a script.

#### Can ChatGPT or Claude open a wiring diagram in Mitchell 1 ProDemand and explain what the symbols mean?

Yes. With Cotlet, your agent opens Wiring Diagrams in your signed-in ProDemand account, finds the circuit for your car, downloads the diagram and explains the symbols you name in plain words.

Ask your agent: "Open the wiring diagram for the cooling fan circuit on this car, download it, and explain symbols S309 and S310."

#### Can ChatGPT or Claude give me fluid capacities and the maintenance schedule for a car from Mitchell 1 ProDemand?

Yes. With Cotlet, your agent opens the fluid capacities and maintenance pages for the vehicle in your signed-in ProDemand account and gathers all fluid types, capacities and the items due at the mileage you name into one list.

Ask your agent: "For this vehicle, give me all fluid types and capacities on one page and the maintenance items due at 60,000 miles."

As an API endpoint: Yes. Save the lookup as an endpoint in Cotlet that takes a vehicle and returns capacities as JSON, then call it from n8n, Make or a script.

### Billing and licenses

#### Can ChatGPT or Claude check my Mitchell 1 ProDemand billing against the bank for me?

Yes. With Cotlet, your agent opens My Bill Login in your signed-in Mitchell 1 account and lists the statements for the months you name, which months show as unpaid and the payment dates. It only reads and never pays anything.

Ask your agent: "List the Mitchell 1 statements for the last 6 months, which months show as unpaid, and the payment dates. Do not pay anything."

#### Can ChatGPT or Claude show seats and licenses per location in Mitchell 1 ProDemand?

Yes. With Cotlet, your agent reads the account and bill pages in your signed-in Mitchell 1 account and lists, for each shop location, whether the ProDemand license is active, how many users it has and what you pay. It only reads.

Ask your agent: "Which of my shop locations have an active ProDemand license, how many users on each, and what do we pay per location?"

## Questions from Mitchell 1 ProDemand users

**Does Mitchell 1 ProDemand have an API?**

Mitchell 1 gives its API to commercial software providers, enterprise customers and integration partners after a request and review, and requests from a single repair shop are not approved (checked 26 Nov 2026). With Cotlet.dev you build your own Mitchell 1 ProDemand API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/mitchell1

**How do I connect Mitchell 1 ProDemand to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Mitchell 1 ProDemand once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Mitchell 1 ProDemand API key.

**Is there a way to use Claude with Mitchell 1 ProDemand?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Mitchell 1 ProDemand account.

**Is there a Mitchell 1 ProDemand MCP server?**

Mitchell 1 ProDemand has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Mitchell 1 ProDemand account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Mitchell 1 have an API I can use for my shop?**

Not for a single shop (checked 26 Nov 2026). Mitchell 1 gives its API to approved software companies and partners. Cotlet.dev works in your own ProDemand account in a browser instead.

**Can ChatGPT or Claude look things up in ProDemand for me?**

Yes. It opens ProDemand with your login, searches the same screens you use and returns the answer. Anything that reaches other people waits for your OK first.

## Find it on

- [Mitchell 1 ProDemand on Cotlet.dev](https://cotlet.dev/integrations/mcp/mitchell1?utm_source=github&utm_medium=readme&utm_campaign=mitchell1&utm_content=find)
- [PyPI package mitchell1-mcp](https://pypi.org/project/mitchell1-mcp/)
- [Odel](https://odel.app/modules/cotlet/mitchell1)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/mitchell1/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/mitchell1?utm_source=github&utm_medium=readme&utm_campaign=mitchell1

Start free: https://cotlet.dev/signup?app=mitchell1&utm_source=github&utm_medium=readme&utm_campaign=mitchell1
