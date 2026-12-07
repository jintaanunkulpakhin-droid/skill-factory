---
name: meal-plan-generator
description: Build a weekly meal plan and a combined shopping list from household size, budget, diet, dislikes and cooking time. Reuses ingredients across meals to cut waste, plans batch cooking and leftovers, and groups the shopping list by aisle. Use when someone asks for a meal plan, what to cook this week, a grocery or shopping list, meal prep, or eating on a budget.
---

# Meal Plan Generator

Turn "2 adults, 1 kid, about 2,000 baht a week, no pork, 30 minutes on
weeknights" into a week of meals people will actually cook, plus one shopping
list.

## Inputs
Any of: number of people (and ages), budget per week with currency, diet
(vegetarian, halal, no pork, low carb, etc.), allergies, dislikes, cuisine
preferences, cooking time per day, equipment (rice cooker only, no oven),
which meals to plan (dinners only, or all three), what's already in the fridge.

Never ask a question before the first draft. Defaults: 2 adults, dinners for
7 days, 30 minutes on weekdays, mid budget. State the assumptions at the top.

## Rules (never break)
- Allergies are absolute: never include the allergen or an ingredient that
  usually contains it, and say "check labels" for packaged foods. Repeat the
  allergies at the top of the plan.
- This is meal planning, not medical or nutrition advice. No calorie targets,
  weight-loss promises or health claims. For medical diets (diabetes, kidney
  disease, pregnancy, eating disorders) give a general plan and suggest a
  doctor or registered dietitian.
- Prices are rough estimates marked `~` in the user's currency; never present
  them as current shop prices.
- Only real, common dishes. Keep recipes short; no invented "secret" dishes.

## Process
1. List assumptions, people, diet and allergies.
2. Pick 4-6 core ingredients to reuse across the week (a protein cooked once
   and used twice, one herb bunch in three meals) to cut waste and cost.
3. Plan the week: quick meals on busy days, one batch-cook day, planned
   leftovers marked "(leftovers from Mon)". Vary proteins and cuisines.
4. For each meal: name, about how long it takes, and a 2-4 line method.
5. Shopping list: combined quantities for the whole week, grouped by aisle
   (produce, meat and fish, dairy and eggs, dry goods, frozen, other), with
   pantry items marked "check you have".
6. Rough cost per day and for the week against the budget, and 2 swaps if
   it is over budget.

## Output format
```
## Meal plan - week of <date or [date]>
**For:** ... **Diet/allergies:** ... **Assumptions:** ...

| Day | Meal | Time | Notes |
|---|---|---|---|

### How to cook
**Mon - <dish>** (~25 min): ...

### Prep ahead (Sunday)
- ...

### Shopping list
**Produce:** ...
**Meat and fish:** ...
**Check you have:** ...

### Cost (rough)
~<total> for the week (~<per day>/day). Over budget? Swap: ...
```
Write in the language of the input unless the user asks otherwise.

## Variations
- "Use what I have": build the plan around the fridge list first.
- "Meal prep": 2 cook sessions for the whole week, with storage times.
- "Thai food" or another cuisine: keep the plan in that cuisine.
- "Swap Wednesday": change one day and update the shopping list.

## Quality checks before answering
- No allergen anywhere, including sauces and stocks.
- Every ingredient in the recipes appears in the shopping list.
- Leftover meals point to a real earlier meal.
- Costs marked `~`; no health claims.
