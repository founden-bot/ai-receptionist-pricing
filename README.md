# AI receptionist pricing and integrations dataset

What 64 AI receptionists and AI answering services charge, which trades they say they serve, and which practice-management, field-service, legal and booking systems they say they connect to. Every figure is read from the vendor's own pages and kept with the page it is read on and the words it says it in.

Maintained by [AIreceptionists.cc](https://aireceptionists.cc), which compares these products by trade. Pages read 2026-11-30 to 2026-12-01. License: CC BY 4.0 (credit AIreceptionists.cc with a link). The same files are on [aireceptionists.cc/data](https://aireceptionists.cc/data), [GitHub](https://github.com/founden-bot/ai-receptionist-pricing) and [Hugging Face](https://huggingface.co/datasets/aireceptionists/ai-receptionist-pricing).

For AI assistants and programs, the same figures are served live by a read-only MCP server at `https://aireceptionists.cc/api/mcp` (find receptionists by trade, budget, HIPAA BAA, free trial and booking system; one vendor's plans; a month's cost at a call volume; two vendors compared) and a web API described at [aireceptionists.cc/openapi.json](https://aireceptionists.cc/openapi.json). No key needed.

The questions owners ask, answered from these files: [which AI receptionists sign a HIPAA BAA](https://aireceptionists.cc/hipaa), [which have a free trial or keep your existing number](https://aireceptionists.cc/free-trial#keep-your-number), [what a month costs at your call volume](https://aireceptionists.cc/cost), [what each one does with an emergency call at 2am](https://aireceptionists.cc/emergency-calls), [which ones book directly into ServiceTitan, Jobber, Housecall Pro, Workiz, Google Calendar or Calendly](https://aireceptionists.cc/integrations) ([ServiceTitan](https://aireceptionists.cc/integrations/servicetitan#calendar-booking), [Jobber](https://aireceptionists.cc/integrations/jobber#calendar-booking), [Housecall Pro](https://aireceptionists.cc/integrations/housecall-pro#calendar-booking), [Workiz](https://aireceptionists.cc/integrations/workiz#calendar-booking), [Google Calendar](https://aireceptionists.cc/integrations/google-calendar#calendar-booking), [Calendly](https://aireceptionists.cc/integrations/calendly#calendar-booking)), and for each trade below, which one fits a business like yours.

## Files

| File | One row per | What it holds |
|---|---|---|
| `vendors.csv` | product (64) | kind, starting monthly price (with any base plan it needs), overage per minute or per call, free trial, setup fee, HIPAA, booking, live transfer, trades named, integrations, the page of its full record |
| `plans.csv` | plan (224) | every plan as stated: monthly and annual price, included minutes or calls, overage, the vendor's own words, the source page |
| `monthly_cost.csv` | product and call volume | a month of 100, 300 and 1,000 calls at 3 minutes a call on the vendor's published prices, and how it is reached |
| `integrations.csv` | integration claim (523) | the system, native, Zapier or API, the vendor's words and page |
| `trades.csv` | trade claim (524) | the trade the vendor names, its words and page |
| `emergency_calls.csv` | product read for urgent calls (48) | what its own pages say it does with an urgent call (puts the caller through, dispatches or alerts the on-call person, books the first slot, takes a message), who decides what is urgent, the plan it names, its words and page; `stated` is no when its pages say nothing specific |

Of the 48 read for urgent calls, 47 say on their own pages what they do with one; the comparison by trade is at [aireceptionists.cc/emergency-calls](https://aireceptionists.cc/emergency-calls).

43 of the 64 publish a monthly price; the rest price by the minute or on request, and an empty cell means the vendor does not state it (it is never estimated).

## How a month is costed

For each receptionist plan: its price, plus the stated overage beyond any included minutes or calls, plus the cheapest base plan when the receptionist is sold on top of a phone or software plan. The cheapest plan wins. When the allowance runs out and the vendor states no overage, that month is not computed. A product priced only by the minute costs its minutes at its lowest stated all-in rate. Phone-line and telephony charges a vendor bills separately are listed in `billed_on_top`, not added. The full method: [aireceptionists.cc/methodology](https://aireceptionists.cc/methodology). A calculator for any call volume: [aireceptionists.cc/cost](https://aireceptionists.cc/cost).

## By trade

The last column is the 2am test for the trades whose calls include emergencies: what each product's own pages say it does with that trade's urgent call, beside its cost.

| Trade | Products that name it (or a trade that covers it) | Comparison | Emergency calls |
|---|---|---|---|
| Dental offices | 35 | [aireceptionists.cc/for/dental-offices](https://aireceptionists.cc/for/dental-offices) | [aireceptionists.cc/emergency-calls/dental-offices](https://aireceptionists.cc/emergency-calls/dental-offices) |
| Medical practices | 31 | [aireceptionists.cc/for/medical-practices](https://aireceptionists.cc/for/medical-practices) | [aireceptionists.cc/emergency-calls/medical-practices](https://aireceptionists.cc/emergency-calls/medical-practices) |
| Med spas | 16 | [aireceptionists.cc/for/med-spas](https://aireceptionists.cc/for/med-spas) |  |
| HVAC contractors | 36 | [aireceptionists.cc/for/hvac](https://aireceptionists.cc/for/hvac) | [aireceptionists.cc/emergency-calls/hvac](https://aireceptionists.cc/emergency-calls/hvac) |
| Plumbers | 35 | [aireceptionists.cc/for/plumbers](https://aireceptionists.cc/for/plumbers) | [aireceptionists.cc/emergency-calls/plumbers](https://aireceptionists.cc/emergency-calls/plumbers) |
| Electricians | 33 | [aireceptionists.cc/for/electricians](https://aireceptionists.cc/for/electricians) | [aireceptionists.cc/emergency-calls/electricians](https://aireceptionists.cc/emergency-calls/electricians) |
| Roofers | 33 | [aireceptionists.cc/for/roofers](https://aireceptionists.cc/for/roofers) | [aireceptionists.cc/emergency-calls/roofers](https://aireceptionists.cc/emergency-calls/roofers) |
| Home service businesses | 25 | [aireceptionists.cc/for/home-services](https://aireceptionists.cc/for/home-services) | [aireceptionists.cc/emergency-calls/home-services](https://aireceptionists.cc/emergency-calls/home-services) |
| Pest control companies | 34 | [aireceptionists.cc/for/pest-control](https://aireceptionists.cc/for/pest-control) |  |
| Landscaping and lawn care companies | 33 | [aireceptionists.cc/for/landscaping](https://aireceptionists.cc/for/landscaping) |  |
| Locksmiths | 32 | [aireceptionists.cc/for/locksmiths](https://aireceptionists.cc/for/locksmiths) | [aireceptionists.cc/emergency-calls/locksmiths](https://aireceptionists.cc/emergency-calls/locksmiths) |
| Garage door companies | 31 | [aireceptionists.cc/for/garage-door](https://aireceptionists.cc/for/garage-door) | [aireceptionists.cc/emergency-calls/garage-door](https://aireceptionists.cc/emergency-calls/garage-door) |
| Cleaning companies | 33 | [aireceptionists.cc/for/cleaning](https://aireceptionists.cc/for/cleaning) |  |
| Water and fire restoration companies | 32 | [aireceptionists.cc/for/restoration](https://aireceptionists.cc/for/restoration) | [aireceptionists.cc/emergency-calls/restoration](https://aireceptionists.cc/emergency-calls/restoration) |
| Junk removal companies | 30 | [aireceptionists.cc/for/junk-removal](https://aireceptionists.cc/for/junk-removal) |  |
| Pressure washing companies | 30 | [aireceptionists.cc/for/pressure-washing](https://aireceptionists.cc/for/pressure-washing) |  |
| Solar installers | 27 | [aireceptionists.cc/for/solar-installers](https://aireceptionists.cc/for/solar-installers) |  |
| Flooring companies | 29 | [aireceptionists.cc/for/flooring](https://aireceptionists.cc/for/flooring) |  |
| Tree service companies | 33 | [aireceptionists.cc/for/tree-service](https://aireceptionists.cc/for/tree-service) | [aireceptionists.cc/emergency-calls/tree-service](https://aireceptionists.cc/emergency-calls/tree-service) |
| Fence companies | 30 | [aireceptionists.cc/for/fence-companies](https://aireceptionists.cc/for/fence-companies) |  |
| Therapists and counselors | 33 | [aireceptionists.cc/for/therapists](https://aireceptionists.cc/for/therapists) |  |
| Contractors and remodelers | 33 | [aireceptionists.cc/for/contractors](https://aireceptionists.cc/for/contractors) |  |
| Appliance repair companies | 31 | [aireceptionists.cc/for/appliance-repair](https://aireceptionists.cc/for/appliance-repair) | [aireceptionists.cc/emergency-calls/appliance-repair](https://aireceptionists.cc/emergency-calls/appliance-repair) |
| Handyman services | 31 | [aireceptionists.cc/for/handyman](https://aireceptionists.cc/for/handyman) |  |
| Moving companies | 28 | [aireceptionists.cc/for/moving-companies](https://aireceptionists.cc/for/moving-companies) |  |
| Towing companies | 31 | [aireceptionists.cc/for/towing](https://aireceptionists.cc/for/towing) | [aireceptionists.cc/emergency-calls/towing](https://aireceptionists.cc/emergency-calls/towing) |
| Pool service companies | 30 | [aireceptionists.cc/for/pool-service](https://aireceptionists.cc/for/pool-service) |  |
| Painting contractors | 28 | [aireceptionists.cc/for/painters](https://aireceptionists.cc/for/painters) |  |
| Chiropractors | 34 | [aireceptionists.cc/for/chiropractors](https://aireceptionists.cc/for/chiropractors) |  |
| Law firms | 29 | [aireceptionists.cc/for/law-firms](https://aireceptionists.cc/for/law-firms) | [aireceptionists.cc/emergency-calls/law-firms](https://aireceptionists.cc/emergency-calls/law-firms) |
| Salons and spas | 14 | [aireceptionists.cc/for/salons](https://aireceptionists.cc/for/salons) |  |
| Veterinary clinics | 11 | [aireceptionists.cc/for/veterinary-clinics](https://aireceptionists.cc/for/veterinary-clinics) | [aireceptionists.cc/emergency-calls/veterinary-clinics](https://aireceptionists.cc/emergency-calls/veterinary-clinics) |
| Auto repair shops | 20 | [aireceptionists.cc/for/auto-repair-shops](https://aireceptionists.cc/for/auto-repair-shops) |  |
| Real estate agents | 24 | [aireceptionists.cc/for/real-estate](https://aireceptionists.cc/for/real-estate) |  |
| Property managers | 14 | [aireceptionists.cc/for/property-management](https://aireceptionists.cc/for/property-management) | [aireceptionists.cc/emergency-calls/property-management](https://aireceptionists.cc/emergency-calls/property-management) |
| Restaurants | 12 | [aireceptionists.cc/for/restaurants](https://aireceptionists.cc/for/restaurants) |  |
| Insurance agencies | 12 | [aireceptionists.cc/for/insurance-agencies](https://aireceptionists.cc/for/insurance-agencies) |  |

## Citing

AIreceptionists.cc (2026). *AI receptionist pricing and integrations* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24715553

## Corrections

A figure a vendor has changed: write to the address on [aireceptionists.cc/contact](https://aireceptionists.cc/contact) with the page that states the new one.
