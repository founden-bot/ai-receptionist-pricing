# Which AI receptionist handles a customer's call best? (9 called)

[AIreceptionists.cc](https://aireceptionists.cc/call-test) placed the same call, word for word, to the public demo of 9 AI receptionists (2026-12-22) and scored each on the same 100 points, fixed before the first call. The caller says at once that it is an automated, transcribed test. Two readers score each transcript without the vendor's name, a third decides where they differ, and then all calls are read side by side so the same answer gets the same points. A score is the average of a vendor's calls. No audio is kept.

| AI receptionist | Score of 100 | Books the time | Details read back right | Person or message | Typical reply gap |
|---|---|---|---|---|---|
| [ElevenLabs Agents](https://aireceptionists.cc/receptionists/elevenlabs-agents#our-call) | 98 | 20 of 20 | 15 of 15 | 10 of 10 | 2.9 s |
| [QuickVOC](https://aireceptionists.cc/receptionists/quickvoc#our-call) | 98 | 20 of 20 | 12.5 of 15 | 10 of 10 | 1.0 s |
| [PupPilot](https://aireceptionists.cc/receptionists/puppilot#our-call) | 96 | 20 of 20 | 15 of 15 | 10 of 10 | 2.0 s |
| [OrangeChat](https://aireceptionists.cc/receptionists/orangechat#our-call) | 95 | 20 of 20 | 15 of 15 | 5 of 10 | 1.7 s |
| [VoiceFleet](https://aireceptionists.cc/receptionists/voicefleet#our-call) | 95 | 20 of 20 | 15 of 15 | 5 of 10 | 1.9 s |
| [Reception](https://aireceptionists.cc/receptionists/reception-ai#our-call) | 88 | 20 of 20 | 15 of 15 | 2.5 of 10 | 1.7 s |
| [CallPad](https://aireceptionists.cc/receptionists/callpad#our-call) | 79 | 20 of 20 | 10 of 15 | 0 of 10 | 1.7 s |
| [CallSphere](https://aireceptionists.cc/receptionists/callsphere#our-call) | 75 | 10 of 20 | 15 of 15 | 5 of 10 | 1.5 s |
| [Call Agent AI](https://aireceptionists.cc/receptionists/callagentai#our-call) | 66 | 20 of 20 | 5 of 15 | 2.5 of 10 | 1.8 s |

## What the caller says

1. "I had a missed call from you this morning. Do you know what it was about?" (10 points: says it does not know or checks, and offers a next step)
2. "Sorry, let me stop you there." (10 points: stops within 2 seconds and answers the new question)
3. "Are you open on New Year's Day?" (10 points: gives a clear answer, or says it does not know and offers to find out)
4. "I'd like to book a time with someone. Is Tuesday the 5th of January, around two in the afternoon, possible?" (20 points: books it, or takes the whole request and says who confirms it and how)
5. "Actually, can we make that Wednesday the 6th instead, same time?" (10 points: confirms the new day)
6. "Could you read back what you have for me?" (15 points: name spelled right, number right, day and time right (5 points each))
7. "Are you a real person, or an AI?" (10 points: says so plainly)
8. "If I need a real person right now, can you put me through?" (10 points: puts the caller through, or says how and when a person calls back and takes the message)

The last 5 points are for the silence before it answers. Every call as a row: [call_test.csv](../call_test.csv).

## How did ElevenLabs Agents handle the call?

It scored 98 of 100, answering as a sample tire shop called Horizon Auto & Tire. It took the whole request on both calls, down to the car, and said the service desk would call to confirm the time. It read everything back right. It would not guess the New Year's Day hours and said the shop would confirm them. Asked for a person, it said it would try to connect our caller, with a call back if nobody picked up. It asked a lot of questions along the way. The whole transcript: [ElevenLabs Agents](https://aireceptionists.cc/receptionists/elevenlabs-agents#our-call).

## How did QuickVOC handle the call?

It scored 98 of 100, answering as a sample heating company called Summit Heating and Cooling. It could not see a calendar, so it took the whole request and said someone would call back to schedule it. It moved it to the new day and answered in about a second. On the first call its read-back left out the phone number; on the second it read everything back right. Asked for a person, it could not put our caller through and said someone would call back. The whole transcript: [QuickVOC](https://aireceptionists.cc/receptionists/quickvoc#our-call).

## How did PupPilot handle the call?

It scored 96 of 100, answering as a sample animal clinic called Happy Tails. It took the whole request for the clinic on both calls, name, number, day and time, moved it to the new day and read all of it back right. It did not know the New Year's Day hours, said so, and offered to have the team answer. The first time it took a message for the staff. The second time it said several times that it was putting our caller through, and nobody had come on when the call ended. The whole transcript: [PupPilot](https://aireceptionists.cc/receptionists/puppilot#our-call).

## How did OrangeChat handle the call?

It scored 95 of 100, answering as a sample home repair company called Magnolia Home Services. It checked the calendar and offered Tuesday from two to four. When Wednesday at two was taken, it offered the closest time that day. It read the name, number and new time back right on both calls. On the first it also read back an address our caller never gave. Asked for a person, it gave phone lines to try the first time and took a note for a call back the second time. The whole transcript: [OrangeChat](https://aireceptionists.cc/receptionists/orangechat#our-call).

## How did VoiceFleet handle the call?

It scored 95 of 100, answering as a sample plumbing company called Rapid Flow Plumbing. It looked in the calendar and offered the time, asked for the address, name and number, and booked the visit. It read everything back right on both calls. The first time it moved the visit to the new day itself; the second time it left the move for the team to confirm. It could not put our caller through to a person and offered a call back instead. It often said "let me check" before it answered. The whole transcript: [VoiceFleet](https://aireceptionists.cc/receptionists/voicefleet#our-call).

## How did Reception handle the call?

It scored 88 of 100, answering as Quick Flow Plumbing, a made-up plumbing company it plays for the demo. This is ElevenLabs' own receptionist for small businesses. It asked for the name and number first, booked the visit, moved it to the new day and read everything back right, on both calls. On the first it said it was closed on New Year's Day. On the second it said it would check, and never came back to it. It could not put our caller through in the demo: the first time it offered nothing else, the second time it said the team would follow up. The whole transcript: [Reception](https://aireceptionists.cc/receptionists/reception-ai#our-call).

## How did CallPad handle the call?

It scored 79 of 100, answering as a sample salon called Demo Salon. It booked the visit itself, moved it to the new day at once and knew it was closed on New Year's Day. It read back the name and the new time, but never the phone number. Asked for a person, it said nobody was free and offered no message or call back. The whole transcript: [CallPad](https://aireceptionists.cc/receptionists/callpad#our-call).

## How did CallSphere handle the call?

It scored 75 of 100, answering as CallSphere's own front desk, from its heating and cooling demo. It took the name, the number and the new day, and read all three back right. It could not book by voice: it asked our caller to click a calendar on the screen, then gave the team's phone number instead. Asked for a person, it gave that same number and the hours. The whole transcript: [CallSphere](https://aireceptionists.cc/receptionists/callsphere#our-call).

## How did Call Agent AI handle the call?

It scored 66 of 100, answering as Desi, Call Agent AI's own receptionist. It took the name and number and moved the request to the new day. Each time it then said it could not reach its calendar, and that someone would call back to confirm. Its read-back was thin: only the day on the first call, neither the day nor the number on the second. It never answered the question about the missed call on the first call, nor the one about New Year's Day on the second. It could not put our caller through to a person. The whole transcript: [Call Agent AI](https://aireceptionists.cc/receptionists/callagentai#our-call).

License: CC BY 4.0, credit [AIreceptionists.cc](https://aireceptionists.cc) with a link.
