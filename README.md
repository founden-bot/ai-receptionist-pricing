# 2027 SMB AI Receptionist Pricing & Integration Benchmark (149 Vendors)

What 149 AI receptionists and AI answering services charge in 2027, which trades they say they serve, and which practice-management, field-service, legal and booking systems they say they connect to. Every figure is read from the vendor's own pages and kept with the page it is read on and the words it says it in.

Maintained by [AIreceptionists.cc](https://aireceptionists.cc), which compares these products by trade. Pages read 2026-11-30 to 2026-12-12. License: CC BY 4.0 (credit AIreceptionists.cc with a link). The same files are on [aireceptionists.cc/data](https://aireceptionists.cc/data), [llms-full.txt](https://aireceptionists.cc/llms-full.txt), [GitHub](https://github.com/founden-bot/ai-receptionist-pricing) and [Hugging Face](https://huggingface.co/datasets/aireceptionists/ai-receptionist-pricing).

For AI assistants and programs, the same figures are served live by a read-only MCP server at `https://aireceptionists.cc/api/mcp` (find receptionists by trade, budget, HIPAA BAA, free trial and booking system; one vendor's plans; a month's cost at a call volume; two vendors compared; and `calculate_missed_call_loss` for annual missed-call revenue loss and Ruby/Smith.ai switch savings, registered on the Official MCP Registry as `cc.aireceptionists/ai-receptionists`) and a web API described at [aireceptionists.cc/openapi.json](https://aireceptionists.cc/openapi.json). No key needed.

The questions owners ask, answered from these files: [interactive trade call-volume & script comparator](https://aireceptionists.cc/demos), [missed-call ROI & Ruby/Smith.ai switch savings calculator](https://aireceptionists.cc/calculators/missed-call-roi), [2027 legacy answering-service alternatives (Ruby, Smith.ai, PATLive, AnswerConnect)](https://aireceptionists.cc/replace), [verified AI receptionist promo codes, discounts and partner offers](https://aireceptionists.cc/deals), [which AI receptionists sign a HIPAA BAA](https://aireceptionists.cc/hipaa), [which have a free trial or keep your existing number](https://aireceptionists.cc/free-trial#keep-your-number), [what a month costs at your call volume](https://aireceptionists.cc/cost), [what each one does with an emergency call at 2am](https://aireceptionists.cc/emergency-calls), [which ones book directly into ServiceTitan, Jobber, Housecall Pro, Cliniko, Clio, Dentrix, Google Calendar or Calendly](https://aireceptionists.cc/integrations), and for each trade below, which one fits a business like yours.

## Files

| File | One row per | What it holds |
|---|---|---|
| `benchmark.json` | structured JSON (149 vendors) | market summary, 20 trade-specific pricing benchmarks, CRM coverage matrix, and all 149 vendors' 100/300/1,000-call bills |
| `benchmark.md` | Markdown report | citation-ready pricing tables for Dental, HVAC, Plumbing, Legal, Med Spa, and all 149 vendors |
| `vendors.csv` | product (149) | kind, starting monthly price (with any base plan it needs), overage per minute or per call, free trial or a trial that costs a little (its days and price), setup fee, HIPAA, booking, live transfer, trades named, integrations, the page of its full record |
| `plans.csv` | plan (460) | every plan as stated: monthly and annual price, included minutes or calls, overage, the vendor's own words, the source page |
| `monthly_cost.csv` | product and call volume | a month of 100, 300 and 1,000 calls at 3 minutes a call on the vendor's published prices, and how it is reached |
| `integrations.csv` | integration claim (984) | the system, native, Zapier or API, the vendor's words and page |
| `trades.csv` | trade claim (1099) | the trade the vendor names, its words and page |
| `emergency_calls.csv` | product read for urgent calls (50) | what its own pages say it does with an urgent call (puts the caller through, dispatches or alerts the on-call person, books the first slot, takes a message), who decides what is urgent, the plan it names, its words and page; `stated` is no when its pages say nothing specific |

Of the 50 read for urgent calls, 48 say on their own pages what they do with one; the comparison by trade is at [aireceptionists.cc/emergency-calls](https://aireceptionists.cc/emergency-calls).

109 of the 149 publish a monthly price; the rest price by the minute or on request, and an empty cell means the vendor does not state it (it is never estimated).

## How a month is costed

For each receptionist plan: its price, plus the stated overage beyond any included minutes or calls, plus the cheapest base plan when the receptionist is sold on top of a phone or software plan. The cheapest plan wins. When the allowance runs out and the vendor states no overage, that month is not computed. A product priced only by the minute costs its minutes at its lowest stated all-in rate. Phone-line and telephony charges a vendor bills separately are listed in `billed_on_top`, not added. The full method: [aireceptionists.cc/methodology](https://aireceptionists.cc/methodology). A calculator for any call volume: [aireceptionists.cc/cost](https://aireceptionists.cc/cost).

## By trade

The last column is the 2am test for the trades whose calls include emergencies: what each product's own pages say it does with that trade's urgent call, beside its cost.

| Trade | Products that name it (or a trade that covers it) | Comparison | Emergency calls |
|---|---|---|---|
| Dental offices | 77 | [aireceptionists.cc/for/dental-offices](https://aireceptionists.cc/for/dental-offices) | [aireceptionists.cc/emergency-calls/dental-offices](https://aireceptionists.cc/emergency-calls/dental-offices) |
| Medical practices | 64 | [aireceptionists.cc/for/medical-practices](https://aireceptionists.cc/for/medical-practices) | [aireceptionists.cc/emergency-calls/medical-practices](https://aireceptionists.cc/emergency-calls/medical-practices) |
| Med spas | 37 | [aireceptionists.cc/for/med-spas](https://aireceptionists.cc/for/med-spas) |  |
| HVAC contractors | 84 | [aireceptionists.cc/for/hvac](https://aireceptionists.cc/for/hvac) | [aireceptionists.cc/emergency-calls/hvac](https://aireceptionists.cc/emergency-calls/hvac) |
| Plumbers | 84 | [aireceptionists.cc/for/plumbers](https://aireceptionists.cc/for/plumbers) | [aireceptionists.cc/emergency-calls/plumbers](https://aireceptionists.cc/emergency-calls/plumbers) |
| Electricians | 78 | [aireceptionists.cc/for/electricians](https://aireceptionists.cc/for/electricians) | [aireceptionists.cc/emergency-calls/electricians](https://aireceptionists.cc/emergency-calls/electricians) |
| Roofers | 77 | [aireceptionists.cc/for/roofers](https://aireceptionists.cc/for/roofers) | [aireceptionists.cc/emergency-calls/roofers](https://aireceptionists.cc/emergency-calls/roofers) |
| Home service businesses | 67 | [aireceptionists.cc/for/home-services](https://aireceptionists.cc/for/home-services) | [aireceptionists.cc/emergency-calls/home-services](https://aireceptionists.cc/emergency-calls/home-services) |
| Pest control companies | 77 | [aireceptionists.cc/for/pest-control](https://aireceptionists.cc/for/pest-control) |  |
| Landscaping and lawn care companies | 76 | [aireceptionists.cc/for/landscaping](https://aireceptionists.cc/for/landscaping) |  |
| Locksmiths | 75 | [aireceptionists.cc/for/locksmiths](https://aireceptionists.cc/for/locksmiths) | [aireceptionists.cc/emergency-calls/locksmiths](https://aireceptionists.cc/emergency-calls/locksmiths) |
| Garage door companies | 74 | [aireceptionists.cc/for/garage-door](https://aireceptionists.cc/for/garage-door) | [aireceptionists.cc/emergency-calls/garage-door](https://aireceptionists.cc/emergency-calls/garage-door) |
| Cleaning companies | 77 | [aireceptionists.cc/for/cleaning](https://aireceptionists.cc/for/cleaning) |  |
| Water and fire restoration companies | 74 | [aireceptionists.cc/for/restoration](https://aireceptionists.cc/for/restoration) | [aireceptionists.cc/emergency-calls/restoration](https://aireceptionists.cc/emergency-calls/restoration) |
| Junk removal companies | 72 | [aireceptionists.cc/for/junk-removal](https://aireceptionists.cc/for/junk-removal) |  |
| Pressure washing companies | 72 | [aireceptionists.cc/for/pressure-washing](https://aireceptionists.cc/for/pressure-washing) |  |
| Solar installers | 69 | [aireceptionists.cc/for/solar-installers](https://aireceptionists.cc/for/solar-installers) |  |
| Flooring companies | 71 | [aireceptionists.cc/for/flooring](https://aireceptionists.cc/for/flooring) |  |
| Tree service companies | 76 | [aireceptionists.cc/for/tree-service](https://aireceptionists.cc/for/tree-service) | [aireceptionists.cc/emergency-calls/tree-service](https://aireceptionists.cc/emergency-calls/tree-service) |
| Fence companies | 72 | [aireceptionists.cc/for/fence-companies](https://aireceptionists.cc/for/fence-companies) |  |
| Therapists and counselors | 66 | [aireceptionists.cc/for/therapists](https://aireceptionists.cc/for/therapists) |  |
| Contractors and remodelers | 75 | [aireceptionists.cc/for/contractors](https://aireceptionists.cc/for/contractors) |  |
| Appliance repair companies | 73 | [aireceptionists.cc/for/appliance-repair](https://aireceptionists.cc/for/appliance-repair) | [aireceptionists.cc/emergency-calls/appliance-repair](https://aireceptionists.cc/emergency-calls/appliance-repair) |
| Handyman services | 73 | [aireceptionists.cc/for/handyman](https://aireceptionists.cc/for/handyman) |  |
| Moving companies | 70 | [aireceptionists.cc/for/moving-companies](https://aireceptionists.cc/for/moving-companies) |  |
| Towing companies | 73 | [aireceptionists.cc/for/towing](https://aireceptionists.cc/for/towing) | [aireceptionists.cc/emergency-calls/towing](https://aireceptionists.cc/emergency-calls/towing) |
| Pool service companies | 72 | [aireceptionists.cc/for/pool-service](https://aireceptionists.cc/for/pool-service) |  |
| Painting contractors | 70 | [aireceptionists.cc/for/painters](https://aireceptionists.cc/for/painters) |  |
| Chiropractors | 68 | [aireceptionists.cc/for/chiropractors](https://aireceptionists.cc/for/chiropractors) |  |
| Law firms | 63 | [aireceptionists.cc/for/law-firms](https://aireceptionists.cc/for/law-firms) | [aireceptionists.cc/emergency-calls/law-firms](https://aireceptionists.cc/emergency-calls/law-firms) |
| Salons and spas | 31 | [aireceptionists.cc/for/salons](https://aireceptionists.cc/for/salons) |  |
| Veterinary clinics | 22 | [aireceptionists.cc/for/veterinary-clinics](https://aireceptionists.cc/for/veterinary-clinics) | [aireceptionists.cc/emergency-calls/veterinary-clinics](https://aireceptionists.cc/emergency-calls/veterinary-clinics) |
| Auto repair shops | 31 | [aireceptionists.cc/for/auto-repair-shops](https://aireceptionists.cc/for/auto-repair-shops) |  |
| Car dealerships | 34 | [aireceptionists.cc/for/car-dealerships](https://aireceptionists.cc/for/car-dealerships) |  |
| Accounting firms | 21 | [aireceptionists.cc/for/accounting-firms](https://aireceptionists.cc/for/accounting-firms) |  |
| Gyms and fitness studios | 9 | [aireceptionists.cc/for/gyms](https://aireceptionists.cc/for/gyms) |  |
| Hotels and inns | 22 | [aireceptionists.cc/for/hotels](https://aireceptionists.cc/for/hotels) |  |
| Funeral homes | 7 | [aireceptionists.cc/for/funeral-homes](https://aireceptionists.cc/for/funeral-homes) |  |
| Churches | 6 | [aireceptionists.cc/for/churches](https://aireceptionists.cc/for/churches) |  |
| Physical therapy clinics | 68 | [aireceptionists.cc/for/physical-therapy](https://aireceptionists.cc/for/physical-therapy) |  |
| Mortgage brokers | 11 | [aireceptionists.cc/for/mortgage-brokers](https://aireceptionists.cc/for/mortgage-brokers) |  |
| Financial advisors | 9 | [aireceptionists.cc/for/financial-advisors](https://aireceptionists.cc/for/financial-advisors) |  |
| Massage therapists | 33 | [aireceptionists.cc/for/massage-therapists](https://aireceptionists.cc/for/massage-therapists) |  |
| Barbershops | 32 | [aireceptionists.cc/for/barbershops](https://aireceptionists.cc/for/barbershops) |  |
| Nail salons | 32 | [aireceptionists.cc/for/nail-salons](https://aireceptionists.cc/for/nail-salons) |  |
| Pet groomers | 7 | [aireceptionists.cc/for/pet-groomers](https://aireceptionists.cc/for/pet-groomers) |  |
| Real estate agents | 52 | [aireceptionists.cc/for/real-estate](https://aireceptionists.cc/for/real-estate) |  |
| Property managers | 31 | [aireceptionists.cc/for/property-management](https://aireceptionists.cc/for/property-management) | [aireceptionists.cc/emergency-calls/property-management](https://aireceptionists.cc/emergency-calls/property-management) |
| Restaurants | 27 | [aireceptionists.cc/for/restaurants](https://aireceptionists.cc/for/restaurants) |  |
| Nonprofits | 11 | [aireceptionists.cc/for/nonprofits](https://aireceptionists.cc/for/nonprofits) |  |
| Schools | 5 | [aireceptionists.cc/for/schools](https://aireceptionists.cc/for/schools) |  |
| IT companies and MSPs | 8 | [aireceptionists.cc/for/msps](https://aireceptionists.cc/for/msps) |  |
| Insurance agencies | 23 | [aireceptionists.cc/for/insurance-agencies](https://aireceptionists.cc/for/insurance-agencies) |  |

## By product

Each product's plans, what a month costs at your call volume, the trades and systems it names, and the alternatives at a lower price, on its own page.

| Product | Kind | Starting price | Pages read |
|---|---|---|---|
| [9th Island AI (Nova)](https://aireceptionists.cc/receptionists/9th-island-ai) | AI receptionist | $500/month | 2026-12-08 |
| [Abby Connect](https://aireceptionists.cc/receptionists/abby-connect) | AI + human receptionists | $164/month | 2026-11-30 |
| [Adit](https://aireceptionists.cc/receptionists/adit) | Built into practice software | on request | 2026-11-30 |
| [AgentZap](https://aireceptionists.cc/receptionists/agentzap) | AI receptionist | $109/month | 2026-12-01 |
| [AI-Receptionist.com](https://aireceptionists.cc/receptionists/ai-receptionist-com) | AI receptionist | $14/month | 2026-12-05 |
| [Aira](https://aireceptionists.cc/receptionists/aira) | AI receptionist | $24.95/month | 2026-12-08 |
| [Aircall AI Receptionist](https://aireceptionists.cc/receptionists/aircall) | Phone system with AI add-on | no monthly fee, billed per use | 2026-12-01 |
| [Alayic](https://aireceptionists.cc/receptionists/alayic) | AI receptionist | $3/month | 2026-12-12 |
| [Alert Communications](https://aireceptionists.cc/receptionists/alert-communications) | AI + human receptionists | $240/month | 2026-12-08 |
| [Allo AI Receptionist](https://aireceptionists.cc/receptionists/allo) | Phone system with AI add-on | $32/month on top of its base plan | 2026-12-01 |
| [AnswerConnect](https://aireceptionists.cc/receptionists/answerconnect) | Live answering service | on request | 2026-11-30 |
| [AnswerFirst](https://aireceptionists.cc/receptionists/answerfirst) | Live answering service | $30/month | 2026-12-08 |
| [AnswerForce](https://aireceptionists.cc/receptionists/answerforce) | Live answering service | on request | 2026-12-08 |
| [Answering Agent](https://aireceptionists.cc/receptionists/answering-agent) | AI receptionist | $249/month | 2026-12-01 |
| [Answering Service Care](https://aireceptionists.cc/receptionists/answering-service-care) | AI + human receptionists | $25/month | 2026-12-01 |
| [AnswerNet](https://aireceptionists.cc/receptionists/answernet) | AI + human receptionists | on request | 2026-12-08 |
| [Answrr](https://aireceptionists.cc/receptionists/answrr) | AI receptionist | $49/month | 2026-12-01 |
| [Arini](https://aireceptionists.cc/receptionists/arini) | AI receptionist | on request | 2026-11-30 |
| [AutomateNexus Voice](https://aireceptionists.cc/receptionists/automatenexus-voice) | AI receptionist | $49/month | 2026-12-11 |
| [Avoca](https://aireceptionists.cc/receptionists/avoca) | AI + human receptionists | on request | 2026-11-30 |
| [BarkReply](https://aireceptionists.cc/receptionists/barkreply) | AI receptionist | $250/month | 2026-12-12 |
| [Beside](https://aireceptionists.cc/receptionists/beside) | Phone system with AI add-on | $29/month | 2026-12-01 |
| [Bland AI](https://aireceptionists.cc/receptionists/bland-ai) | Build-your-own voice agent | no monthly fee, billed per use | 2026-11-30 |
| [Booking Pro AI](https://aireceptionists.cc/receptionists/booking-pro-ai) | AI receptionist | $89/month | 2026-12-12 |
| [BookingBee](https://aireceptionists.cc/receptionists/bookingbee) | AI receptionist | $99/month | 2026-11-30 |
| [Botpress Voice](https://aireceptionists.cc/receptionists/botpress) | AI receptionist | $189/month | 2026-12-12 |
| [Boulevard AI Receptionist](https://aireceptionists.cc/receptionists/boulevard) | Built into practice software | $149/month on top of its base plan | 2026-12-01 |
| [Broccoli AI](https://aireceptionists.cc/receptionists/broccoli-ai) | AI + human receptionists | on request | 2026-11-30 |
| [BuzzWisely](https://aireceptionists.cc/receptionists/buzzwisely) | AI receptionist | $289/month | 2026-12-11 |
| [Call Agent AI](https://aireceptionists.cc/receptionists/callagentai) | AI receptionist | $19/month | 2026-12-08 |
| [Call Crew](https://aireceptionists.cc/receptionists/call-crew) | AI receptionist | $497/month | 2026-12-12 |
| [CallPad](https://aireceptionists.cc/receptionists/callpad) | AI receptionist | $150/month | 2026-12-07 |
| [CallRail Voice Assist](https://aireceptionists.cc/receptionists/callrail) | Phone system with AI add-on | $150/month | 2026-11-30 |
| [CallSetter AI](https://aireceptionists.cc/receptionists/callsetter-ai) | AI receptionist | $497/month | 2026-12-11 |
| [CallSphere](https://aireceptionists.cc/receptionists/callsphere) | AI receptionist | $19/month | 2026-12-12 |
| [Clerx](https://aireceptionists.cc/receptionists/clerx) | AI receptionist | on request | 2026-11-30 |
| [CloudTalk AI Receptionist](https://aireceptionists.cc/receptionists/cloudtalk) | Phone system with AI add-on | $99/month | 2026-12-01 |
| [ConverseNow](https://aireceptionists.cc/receptionists/conversenow) | AI receptionist | on request | 2026-12-08 |
| [Davinci Virtual](https://aireceptionists.cc/receptionists/davinci-virtual) | Live answering service | $129/month | 2026-12-08 |
| [Dentina](https://aireceptionists.cc/receptionists/dentina) | AI receptionist | $299/month | 2026-11-30 |
| [Dialpad](https://aireceptionists.cc/receptionists/dialpad) | Phone system with AI add-on | on request | 2026-11-30 |
| [Dialzara](https://aireceptionists.cc/receptionists/dialzara) | AI receptionist | $29/month | 2026-11-30 |
| [EchoCall](https://aireceptionists.cc/receptionists/echocall) | AI receptionist | no monthly fee, billed per use | 2026-12-12 |
| [echowin](https://aireceptionists.cc/receptionists/echowin) | Build-your-own voice agent | $45/month | 2026-12-08 |
| [ElevenLabs Agents](https://aireceptionists.cc/receptionists/elevenlabs-agents) | Build-your-own voice agent | no monthly fee, billed per use | 2026-11-30 |
| [Go Answer](https://aireceptionists.cc/receptionists/go-answer) | AI + human receptionists | no monthly fee, billed per use | 2026-12-08 |
| [Goodcall](https://aireceptionists.cc/receptionists/goodcall) | Build-your-own voice agent | $79/month | 2026-11-30 |
| [GoTo Connect AI Receptionist](https://aireceptionists.cc/receptionists/goto-connect) | Phone system with AI add-on | on request | 2026-12-01 |
| [Grasshopper](https://aireceptionists.cc/receptionists/grasshopper) | Phone system with AI add-on | $18/month | 2026-12-08 |
| [Hatch](https://aireceptionists.cc/receptionists/hatch) | AI + human receptionists | on request | 2026-11-30 |
| [Hello Patient](https://aireceptionists.cc/receptionists/hello-patient) | AI receptionist | on request | 2026-12-08 |
| [Heyy](https://aireceptionists.cc/receptionists/heyy) | AI receptionist | $299/month | 2026-12-05 |
| [Hostie AI](https://aireceptionists.cc/receptionists/hostie-ai) | AI receptionist | $199/month | 2026-12-08 |
| [Housecall Pro CSR AI](https://aireceptionists.cc/receptionists/housecall-pro) | Built into practice software | on request | 2026-11-30 |
| [Intercom Fin Voice](https://aireceptionists.cc/receptionists/intercom) | AI receptionist | no monthly fee, billed per use | 2026-12-11 |
| [IONOS AI Receptionist](https://aireceptionists.cc/receptionists/ionos-ai-receptionist) | AI receptionist | $39/month | 2026-12-01 |
| [Jobber Receptionist](https://aireceptionists.cc/receptionists/jobber-receptionist) | Built into practice software | $499/month | 2026-11-30 |
| [Jodie](https://aireceptionists.cc/receptionists/jodie) | AI receptionist | $49/month | 2026-12-08 |
| [JustCall](https://aireceptionists.cc/receptionists/justcall) | Phone system with AI add-on | $0.99/minute | 2026-11-30 |
| [Kate by Markate](https://aireceptionists.cc/receptionists/markate-kate) | Built into practice software | $49.95/month | 2026-12-08 |
| [Kea](https://aireceptionists.cc/receptionists/kea) | AI receptionist | on request | 2026-12-08 |
| [KickCall](https://aireceptionists.cc/receptionists/kickcall) | AI receptionist | on request | 2026-12-08 |
| [KrispCall](https://aireceptionists.cc/receptionists/krispcall) | AI receptionist | $15/month | 2026-12-12 |
| [Leadlock](https://aireceptionists.cc/receptionists/leadlock) | AI receptionist | $97/month | 2026-12-12 |
| [LeadTruffle](https://aireceptionists.cc/receptionists/leadtruffle) | AI receptionist | on request | 2026-12-12 |
| [LEX Reception](https://aireceptionists.cc/receptionists/lex-reception) | Live answering service | on request | 2026-11-30 |
| [Lexidesk](https://aireceptionists.cc/receptionists/lexidesk) | AI receptionist | on request | 2026-12-08 |
| [Lindy](https://aireceptionists.cc/receptionists/lindy) | AI receptionist | $49.99/month | 2026-12-08 |
| [LobbyStack](https://aireceptionists.cc/receptionists/lobbystack) | AI receptionist | no monthly fee, billed per use | 2026-12-09 |
| [Local Call AI](https://aireceptionists.cc/receptionists/local-call-ai) | AI receptionist | $297/month | 2026-11-30 |
| [Loman AI](https://aireceptionists.cc/receptionists/loman-ai) | AI receptionist | on request | 2026-12-01 |
| [Lucent](https://aireceptionists.cc/receptionists/lucent) | AI receptionist | on request | 2026-12-08 |
| [LucroVox](https://aireceptionists.cc/receptionists/lucrovox) | AI receptionist | $139/month | 2026-12-11 |
| [MairyAI](https://aireceptionists.cc/receptionists/mairyai) | AI receptionist | $199/month | 2026-12-12 |
| [Mangomint Mira](https://aireceptionists.cc/receptionists/mangomint) | Built into practice software | $500/month | 2026-12-01 |
| [MAP Communications](https://aireceptionists.cc/receptionists/map-communications) | Live answering service | $49/month | 2026-12-08 |
| [Maple](https://aireceptionists.cc/receptionists/maple) | AI receptionist | $150/month | 2026-12-11 |
| [Marblism](https://aireceptionists.cc/receptionists/marblism) | AI receptionist | $24/month | 2026-12-08 |
| [Marlie AI](https://aireceptionists.cc/receptionists/marlie-ai) | AI receptionist | $49/month | 2026-12-01 |
| [MedReception AI](https://aireceptionists.cc/receptionists/medreception-ai) | AI receptionist | $299/month | 2026-12-11 |
| [Merrows](https://aireceptionists.cc/receptionists/merrows) | AI receptionist | $148/month | 2026-12-07 |
| [Moneypenny](https://aireceptionists.cc/receptionists/moneypenny) | AI + human receptionists | $99/month | 2026-12-08 |
| [MooseCRM](https://aireceptionists.cc/receptionists/moosecrm) | AI receptionist | $69/month | 2026-12-12 |
| [My AI Front Desk](https://aireceptionists.cc/receptionists/my-ai-front-desk) | AI receptionist | $99/month | 2026-11-30 |
| [Netic](https://aireceptionists.cc/receptionists/netic) | AI receptionist | on request | 2026-12-08 |
| [Newo.ai](https://aireceptionists.cc/receptionists/newo-ai) | AI receptionist | no monthly fee, billed per use | 2026-12-01 |
| [Nexa Receptionists](https://aireceptionists.cc/receptionists/nexa) | AI + human receptionists | on request | 2026-12-08 |
| [Nextiva XBert](https://aireceptionists.cc/receptionists/nextiva) | Phone system with AI add-on | $15/month | 2026-11-30 |
| [NextPhone](https://aireceptionists.cc/receptionists/nextphone) | AI receptionist | $199/month | 2026-12-08 |
| [Numa](https://aireceptionists.cc/receptionists/numa) | AI receptionist | on request | 2026-12-08 |
| [NuTalk](https://aireceptionists.cc/receptionists/nutalk) | AI receptionist | no monthly fee, billed per use | 2026-12-08 |
| [OnCrew](https://aireceptionists.cc/receptionists/oncrew) | AI receptionist | $49/month | 2026-12-11 |
| [Ooma AI Receptionist](https://aireceptionists.cc/receptionists/ooma) | Phone system with AI add-on | $34.94/month | 2026-12-01 |
| [OpenCall.ai](https://aireceptionists.cc/receptionists/opencall-ai) | AI receptionist | on request | 2026-12-08 |
| [OrangeChat](https://aireceptionists.cc/receptionists/orangechat) | AI receptionist | $49/month | 2026-12-12 |
| [OutboundCalls.ai](https://aireceptionists.cc/receptionists/outboundcalls-ai) | AI receptionist | $54/month | 2026-12-12 |
| [PATLive](https://aireceptionists.cc/receptionists/patlive) | Live answering service | $49/month | 2026-12-01 |
| [Phonely](https://aireceptionists.cc/receptionists/phonely) | Build-your-own voice agent | $50/month | 2026-11-30 |
| [Podium](https://aireceptionists.cc/receptionists/podium) | Built into practice software | on request | 2026-11-30 |
| [PolyAI](https://aireceptionists.cc/receptionists/polyai) | Build-your-own voice agent | $49/month | 2026-12-08 |
| [Popmenu AI Answering](https://aireceptionists.cc/receptionists/popmenu) | Built into practice software | $149/month | 2026-12-01 |
| [Posh Virtual Receptionists](https://aireceptionists.cc/receptionists/posh) | AI + human receptionists | $65/month | 2026-12-08 |
| [Quo Sona](https://aireceptionists.cc/receptionists/quo) | Phone system with AI add-on | $19/month | 2026-11-30 |
| [QuoteIQ](https://aireceptionists.cc/receptionists/quoteiq) | Built into practice software | $29.99/month | 2026-12-08 |
| [Reception](https://aireceptionists.cc/receptionists/reception-ai) | AI receptionist | $29/month | 2026-12-08 |
| [ReceptionHQ](https://aireceptionists.cc/receptionists/receptionhq) | AI + human receptionists | $10/month | 2026-12-10 |
| [Retell AI](https://aireceptionists.cc/receptionists/retell-ai) | Build-your-own voice agent | no monthly fee, billed per use | 2026-11-30 |
| [Revmo](https://aireceptionists.cc/receptionists/revmo) | AI receptionist | on request | 2026-12-08 |
| [RingCentral AI Receptionist](https://aireceptionists.cc/receptionists/ringcentral) | Phone system with AI add-on | $49/month | 2026-11-30 |
| [Ringly](https://aireceptionists.cc/receptionists/ringly) | AI receptionist | $99/month | 2026-12-08 |
| [RingOperator](https://aireceptionists.cc/receptionists/ringoperator) | AI receptionist | $25/month | 2026-12-11 |
| [RingReady](https://aireceptionists.cc/receptionists/ringready) | AI receptionist | $39/month | 2026-12-08 |
| [Ringzy AI](https://aireceptionists.cc/receptionists/ringzy-ai) | AI receptionist | $39/month | 2026-12-10 |
| [Rosie](https://aireceptionists.cc/receptionists/rosie) | AI receptionist | $49/month | 2026-11-30 |
| [Ruby](https://aireceptionists.cc/receptionists/ruby) | Live answering service | $250/month | 2026-11-30 |
| [Sameday AI](https://aireceptionists.cc/receptionists/sameday-ai) | AI receptionist | $449/month | 2026-11-30 |
| [ServiceTitan Virtual Agent](https://aireceptionists.cc/receptionists/servicetitan-ai-virtual-agent) | Built into practice software | on request | 2026-11-30 |
| [Signius Communications](https://aireceptionists.cc/receptionists/signius) | Live answering service | $45/month | 2026-12-08 |
| [Simple Phones](https://aireceptionists.cc/receptionists/simple-phones) | AI receptionist | $97/month | 2026-12-08 |
| [Slang AI](https://aireceptionists.cc/receptionists/slang-ai) | AI receptionist | on request | 2026-12-01 |
| [Smith.ai](https://aireceptionists.cc/receptionists/smith-ai) | AI + human receptionists | no monthly fee, billed per use | 2026-11-30 |
| [smrtPhone](https://aireceptionists.cc/receptionists/smrtphone) | AI receptionist | $156/month | 2026-12-11 |
| [Sonant AI](https://aireceptionists.cc/receptionists/sonant-ai) | AI receptionist | on request | 2026-12-08 |
| [Sophiie](https://aireceptionists.cc/receptionists/sophiie) | AI receptionist | on request | 2026-12-01 |
| [SoundHound Smart Answering](https://aireceptionists.cc/receptionists/soundhound) | AI receptionist | on request | 2026-12-08 |
| [Specialty Answering Service](https://aireceptionists.cc/receptionists/specialty-answering-service) | Live answering service | $44/month | 2026-12-08 |
| [Synthflow](https://aireceptionists.cc/receptionists/synthflow) | Build-your-own voice agent | on request | 2026-11-30 |
| [Talkroute AI Receptionist](https://aireceptionists.cc/receptionists/talkroute) | Phone system with AI add-on | $58/month | 2026-12-01 |
| [Trillet Juney](https://aireceptionists.cc/receptionists/trillet) | AI receptionist | $49/month | 2026-12-01 |
| [Twine](https://aireceptionists.cc/receptionists/twine) | AI receptionist | on request | 2026-12-08 |
| [Upfirst](https://aireceptionists.cc/receptionists/upfirst) | AI receptionist | $24.95/month | 2026-11-30 |
| [VantaWeb](https://aireceptionists.cc/receptionists/vantaweb) | AI receptionist | $45/month | 2026-12-11 |
| [Vapi](https://aireceptionists.cc/receptionists/vapi) | Build-your-own voice agent | no monthly fee, billed per use | 2026-11-30 |
| [Vendasta AI Receptionist](https://aireceptionists.cc/receptionists/vendasta-ai-receptionist) | AI receptionist | on request | 2026-12-08 |
| [VetRec](https://aireceptionists.cc/receptionists/vetrec) | AI receptionist | $299/month | 2026-11-30 |
| [Vida](https://aireceptionists.cc/receptionists/vida) | Build-your-own voice agent | $250/month | 2026-12-01 |
| [Virtual Reception](https://aireceptionists.cc/receptionists/virtual-reception-ai) | AI receptionist | $49/month | 2026-12-08 |
| [Viva AI](https://aireceptionists.cc/receptionists/viva-ai) | AI receptionist | $349/month | 2026-12-08 |
| [VoiceAI Connect](https://aireceptionists.cc/receptionists/voiceai-connect) | AI receptionist | $99/month | 2026-12-12 |
| [VoiceFleet](https://aireceptionists.cc/receptionists/voicefleet) | AI receptionist | $99/month | 2026-12-08 |
| [Weave](https://aireceptionists.cc/receptionists/weave) | Built into practice software | on request | 2026-11-30 |
| [Webex AI Receptionist (Cisco)](https://aireceptionists.cc/receptionists/webex-ai-receptionist) | Phone system with AI add-on | on request | 2026-12-08 |
| [WeLoveJoe (Joe)](https://aireceptionists.cc/receptionists/welovejoe) | AI receptionist | $69/month | 2026-12-08 |
| [Workiz Genius Answering](https://aireceptionists.cc/receptionists/workiz-genius-answering) | Built into practice software | on request | 2026-11-30 |
| [Yelp Host](https://aireceptionists.cc/receptionists/yelp-host) | AI receptionist | $249/month | 2026-12-08 |
| [YourAtlas (Atlas)](https://aireceptionists.cc/receptionists/youratlas) | AI receptionist | $499/month | 2026-12-12 |
| [Zeeg](https://aireceptionists.cc/receptionists/zeeg) | AI receptionist | $59/month | 2026-12-08 |
| [Zenoti AI Receptionist](https://aireceptionists.cc/receptionists/zenoti-ai-receptionist) | Built into practice software | on request | 2026-11-30 |
| [Zoom AI Receptionist](https://aireceptionists.cc/receptionists/zoom-ai-receptionist) | Phone system with AI add-on | $29.99/month | 2026-12-01 |

## Citing

AIreceptionists.cc (2027). *2027 SMB AI Receptionist Pricing & Integration Benchmark* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24715553

## Corrections

A figure a vendor has changed: write to the address on [aireceptionists.cc/contact](https://aireceptionists.cc/contact) with the page that states the new one.

# 2027 Trade Answering-Service Cost & Missed-Call ROI Benchmarks (20 Trades, CC BY 4.0)

Published by [AIreceptionists.cc](https://aireceptionists.cc). Every figure comes from each service's own published pricing pages (read Nov 30 - Dec 12, 2026) at 100, 300, and 1,000 calls/month (3 minutes/call).

| Trade | Services | AI Median (300 calls) | Live Answering Median (300 calls) | PDF (Release) | CSV | JSON | Live Comparison |
|---|---:|---:|---:|---|---|---|---|
| Auto repair shops | 96 | $199/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-auto-repair-shops-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-auto-repair-shops-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-auto-repair-shops-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/auto-repair-shops](https://aireceptionists.cc/for/auto-repair-shops?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-auto-repair-shops) |
| Chiropractors | 102 | $180/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-chiropractors-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-chiropractors-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-chiropractors-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/chiropractors](https://aireceptionists.cc/for/chiropractors?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-chiropractors) |
| Dental offices | 104 | $215/mo | $1173/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-dental-offices-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-dental-offices-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-dental-offices-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/dental-offices](https://aireceptionists.cc/for/dental-offices?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-dental-offices) |
| Electricians | 107 | $199/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-electricians-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-electricians-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-electricians-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/electricians](https://aireceptionists.cc/for/electricians?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-electricians) |
| Garage door companies | 107 | $199/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-garage-door-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-garage-door-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-garage-door-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/garage-door](https://aireceptionists.cc/for/garage-door?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-garage-door) |
| HVAC contractors | 107 | $179.5/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-hvac-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-hvac-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-hvac-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/hvac](https://aireceptionists.cc/for/hvac?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-hvac) |
| Insurance agencies | 96 | $199/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-insurance-agencies-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-insurance-agencies-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-insurance-agencies-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/insurance-agencies](https://aireceptionists.cc/for/insurance-agencies?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-insurance-agencies) |
| Landscaping and lawn care companies | 106 | $274/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-landscaping-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-landscaping-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-landscaping-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/landscaping](https://aireceptionists.cc/for/landscaping?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-landscaping) |
| Law firms | 100 | $180/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-law-firms-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-law-firms-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-law-firms-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/law-firms](https://aireceptionists.cc/for/law-firms?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-law-firms) |
| Locksmiths | 106 | $274/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-locksmiths-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-locksmiths-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-locksmiths-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/locksmiths](https://aireceptionists.cc/for/locksmiths?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-locksmiths) |
| Med spas | 103 | $174.5/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-med-spas-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-med-spas-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-med-spas-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/med-spas](https://aireceptionists.cc/for/med-spas?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-med-spas) |
| Medical practices | 100 | $199/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-medical-practices-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-medical-practices-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-medical-practices-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/medical-practices](https://aireceptionists.cc/for/medical-practices?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-medical-practices) |
| Pest control companies | 107 | $274/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-pest-control-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-pest-control-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-pest-control-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/pest-control](https://aireceptionists.cc/for/pest-control?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-pest-control) |
| Plumbers | 107 | $189.5/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-plumbers-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-plumbers-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-plumbers-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/plumbers](https://aireceptionists.cc/for/plumbers?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-plumbers) |
| Property managers | 96 | $185.5/mo | $1161/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-property-management-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-property-management-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-property-management-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/property-management](https://aireceptionists.cc/for/property-management?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-property-management) |
| Real estate agents | 96 | $189.5/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-real-estate-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-real-estate-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-real-estate-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/real-estate](https://aireceptionists.cc/for/real-estate?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-real-estate) |
| Water and fire restoration companies | 106 | $172/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-restoration-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-restoration-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-restoration-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/restoration](https://aireceptionists.cc/for/restoration?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-restoration) |
| Roofers | 107 | $172/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-roofers-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-roofers-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-roofers-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/roofers](https://aireceptionists.cc/for/roofers?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-roofers) |
| Salons and spas | 100 | $172/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-salons-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-salons-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-salons-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/salons](https://aireceptionists.cc/for/salons?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-salons) |
| Veterinary clinics | 98 | $159.95/mo | $1185/mo | [PDF](https://github.com/founden-bot/ai-receptionist-pricing/releases/download/v2027.02/aireceptionists-veterinary-clinics-answering-service-cost-benchmark-2027.pdf) | [CSV](./aireceptionists-veterinary-clinics-answering-service-cost-benchmark-2027.csv) | [JSON](./aireceptionists-veterinary-clinics-answering-service-cost-benchmark-2027.json) | [aireceptionists.cc/for/veterinary-clinics](https://aireceptionists.cc/for/veterinary-clinics?utm_source=github&utm_medium=readme&utm_campaign=benchmark-2027-veterinary-clinics) |
