# AI receptionist pricing and integrations dataset

What 40 AI receptionists and AI answering services charge, which trades they say they serve, and which practice-management, field-service, legal and booking systems they say they connect to. Every figure is read from the vendor's own pages and kept with the page it is read on and the words it says it in.

Maintained by [AIreceptionists.cc](https://aireceptionists.cc), which compares these products by trade. Pages read on 2026-11-30. License: CC BY 4.0 (credit AIreceptionists.cc with a link). The same files are on [aireceptionists.cc/data](https://aireceptionists.cc/data), [GitHub](https://github.com/founden-bot/ai-receptionist-pricing) and [Hugging Face](https://huggingface.co/datasets/aireceptionists/ai-receptionist-pricing).

The questions owners ask, answered from these files: [which AI receptionists sign a HIPAA BAA](https://aireceptionists.cc/hipaa), [which have a free trial or a free plan](https://aireceptionists.cc/free-trial), [what a month costs at your call volume](https://aireceptionists.cc/cost), and for each trade below, which one fits a business like yours.

## Files

| File | One row per | What it holds |
|---|---|---|
| `vendors.csv` | product (40) | kind, starting monthly price (with any base plan it needs), overage per minute or per call, free trial, setup fee, HIPAA, booking, live transfer, trades named, integrations, the page of its full record |
| `plans.csv` | plan (107) | every plan as stated: monthly and annual price, included minutes or calls, overage, the vendor's own words, the source page |
| `monthly_cost.csv` | product and call volume | a month of 100, 300 and 1,000 calls at 3 minutes a call on the vendor's published prices, and how it is reached |
| `integrations.csv` | integration claim (327) | the system, native, Zapier or API, the vendor's words and page |
| `trades.csv` | trade claim (211) | the trade the vendor names, its words and page |

23 of the 40 publish a monthly price; the rest price by the minute or on request, and an empty cell means the vendor does not state it (it is never estimated).

## How a month is costed

For each receptionist plan: its price, plus the stated overage beyond any included minutes or calls, plus the cheapest base plan when the receptionist is sold on top of a phone or software plan. The cheapest plan wins. When the allowance runs out and the vendor states no overage, that month is not computed. A product priced only by the minute costs its minutes at its lowest stated all-in rate. Phone-line and telephony charges a vendor bills separately are listed in `billed_on_top`, not added. The full method: [aireceptionists.cc/methodology](https://aireceptionists.cc/methodology). A calculator for any call volume: [aireceptionists.cc/cost](https://aireceptionists.cc/cost).

## By trade

| Trade | Products that name it (or a trade that covers it) | Comparison |
|---|---|---|
| Dental offices | 24 | [aireceptionists.cc/for/dental-offices](https://aireceptionists.cc/for/dental-offices) |
| Medical practices | 20 | [aireceptionists.cc/for/medical-practices](https://aireceptionists.cc/for/medical-practices) |
| Med spas | 11 | [aireceptionists.cc/for/med-spas](https://aireceptionists.cc/for/med-spas) |
| HVAC contractors | 26 | [aireceptionists.cc/for/hvac](https://aireceptionists.cc/for/hvac) |
| Plumbers | 26 | [aireceptionists.cc/for/plumbers](https://aireceptionists.cc/for/plumbers) |
| Electricians | 24 | [aireceptionists.cc/for/electricians](https://aireceptionists.cc/for/electricians) |
| Roofers | 24 | [aireceptionists.cc/for/roofers](https://aireceptionists.cc/for/roofers) |
| Home service businesses | 20 | [aireceptionists.cc/for/home-services](https://aireceptionists.cc/for/home-services) |
| Law firms | 19 | [aireceptionists.cc/for/law-firms](https://aireceptionists.cc/for/law-firms) |
| Salons and spas | 9 | [aireceptionists.cc/for/salons](https://aireceptionists.cc/for/salons) |
| Veterinary clinics | 8 | [aireceptionists.cc/for/veterinary-clinics](https://aireceptionists.cc/for/veterinary-clinics) |
| Auto repair shops | 12 | [aireceptionists.cc/for/auto-repair-shops](https://aireceptionists.cc/for/auto-repair-shops) |
| Real estate agents | 16 | [aireceptionists.cc/for/real-estate](https://aireceptionists.cc/for/real-estate) |
| Property managers | 10 | [aireceptionists.cc/for/property-management](https://aireceptionists.cc/for/property-management) |
| Restaurants | 6 | [aireceptionists.cc/for/restaurants](https://aireceptionists.cc/for/restaurants) |
| Insurance agencies | 7 | [aireceptionists.cc/for/insurance-agencies](https://aireceptionists.cc/for/insurance-agencies) |

## Corrections

A figure a vendor has changed: write to the address on [aireceptionists.cc/contact](https://aireceptionists.cc/contact) with the page that states the new one.
