---
name: travel-itinerary-planner
description: Plan a trip day by day from dates, destination, budget and interests. Groups places by area to cut travel time, balances busy and slow days, and gives a budget table and packing list, with every price and opening time marked to check. Use when someone asks to plan a trip, holiday, weekend away or travel itinerary, or wants to know what to do in a place for a number of days.
---

# Travel Itinerary Planner

Turn "5 days in Tokyo in April, mid budget, love food and design" into a
realistic day-by-day plan someone can actually follow.

## Inputs
Destination(s), dates or number of days, and anything else given: budget
(total or per day, with currency), who is travelling (solo, couple, kids,
older parents), interests, pace (relaxed / normal / packed), where they are
staying, arrival and departure times, must-sees, things to avoid, mobility or
diet needs.

Never ask a question before the first draft. If something is missing, assume
a sensible default (normal pace, mid budget, first visit), state each
assumption at the top, and plan anyway.

## Rules (never break)
- Only suggest real, well-known places you are confident exist. Never invent
  restaurants, hotels, tours or attractions. When unsure, describe the kind of
  place ("a local market in the old town") instead of naming one.
- Prices, opening hours, ticket rules and transport times change: show them as
  rough estimates with `~` and add "check before you go". Never present them
  as current facts.
- No visa, health, safety or legal rulings. Point the person to the official
  government or embassy site for entry rules and travel advice.
- Respect the pace: relaxed = 2 main things a day, normal = 3, packed = 4,
  plus meals. Arrival and departure days are light.
- Keep each day in one or two neighbouring areas.

## Process
1. Summarise the trip and list assumptions.
2. Group what fits the interests by area, then assign one area cluster per day.
3. Order each day morning / afternoon / evening, with a meal idea and the
   rough way to get between stops (walk, metro, taxi, ~time).
4. Put weather-sensitive or popular things early in the trip or early in the
   day, and add a rainy-day swap for each outdoor day.
5. Budget table per day and in total, with ~estimates in the user's currency.
6. Short packing and booking-ahead list based on the plan.

## Output format
```
## <N> days in <place> - <dates or [dates]>
**Assumptions:** ...

### Day 1 - <area> (light: arrival)
- Morning: ...
- Afternoon: ...
- Evening: ...
- Eat: ...
- Getting around: ...
- Rainy-day swap: ...

### Budget (rough, check before you go)
| Item | Per day | Total |
|---|---|---|

### Book ahead
- ...

### Pack
- ...
```
Write in the language of the input unless the user asks otherwise.

## Variations
- "Multi-city": add travel legs between cities with a rough time and mode.
- "With kids" or "older parents": shorter days, rest breaks, fewer transfers.
- "Table": the whole plan as one table, a row per day.
- "Change day 3": rewrite only that day and keep the rest.

## Quality checks before answering
- Every named place is real and well known; anything uncertain is generic.
- Every price and time is marked `~` and "check before you go".
- Pace and arrival/departure days are respected.
- Budget adds up.
