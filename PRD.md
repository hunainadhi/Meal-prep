# PRD: AI-Powered Meal Prep App (MVP)

## Problem Statement

Home cooks struggle to make use of what's already in their pantry. They don't know what meals they can make, they over-buy at the grocery store, and they waste food mid-week when they run out of key ingredients without realizing it. There is no simple tool that takes a real pantry inventory and produces a realistic, personalized weekly meal plan — tracking what gets used each day and telling the user exactly what to buy to finish the week.

## Solution

A web app where users input their pantry inventory by category, set personal preferences (dietary restrictions, cuisine, portion size), and receive a Claude-generated 7-day meal plan with recipes, macros, and a dynamic shopping list. As users cook each meal they mark it done, depleting the pantry in real time — the app then updates tomorrow's suggestions based on what remains and generates a shopping list for missing ingredients.

## User Stories

1. As a meal prepper, I want to enter my pantry inventory by food category, so that I don't have to scroll through an overwhelming list of all foods at once.
2. As a meal prepper, I want autocomplete suggestions as I type within a category, so that I can add items quickly without typing full names.
3. As a meal prepper, I want to see my pantry items as removable chips, so that I can easily review and correct my inventory before generating a plan.
4. As a first-time user, I want an onboarding screen to set my preferences, so that the meal plan is tailored to me from the start.
5. As a user, I want to specify my dietary restrictions (none/vegetarian/vegan/gluten-free), so that I never receive recipes I can't eat.
6. As a user, I want to specify my cuisine preference (any/Italian/Asian/Mexican/Mediterranean), so that meals match my taste.
7. As a user, I want to specify my portion size (1-2 / 3-4 / 5+ people), so that ingredient quantities are correctly scaled.
8. As a user, I want my preferences saved locally, so that I don't have to re-enter them every session.
9. As a meal prepper, I want a fun loading experience while the meal plan is generated, so that the wait doesn't feel like the app is broken.
10. As a meal prepper, I want to see a 7-day meal plan grid (Monday–Sunday × Breakfast/Lunch/Dinner), so that I can see my entire week at a glance.
11. As a meal prepper, I want to click a meal card to expand it and see the recipe steps, so that I know exactly how to cook each meal.
12. As a meal prepper, I want to see macros (calories, protein, carbs, fat) for each meal, so that I can track my nutritional intake.
13. As a meal prepper, I want macro data sourced from the USDA FoodData Central database, so that I can trust the accuracy of the numbers.
14. As a user, I want to mark a meal as "I made this", so that the app knows which ingredients have been consumed.
15. As a user, I want the pantry inventory to update automatically when I mark a meal as cooked, so that future suggestions reflect what I actually have left.
16. As a user, I want to see updated meal suggestions for tomorrow based on my remaining pantry, so that I never plan around ingredients I've already used.
17. As a user, I want a Shopping List tab that shows what I need to buy to complete the rest of the week, so that I can plan one grocery run efficiently.
18. As a user, I want the shopping list to include quantities (e.g. "400g chicken breast, 2 cups rice"), so that I know exactly how much to buy without guessing.
19. As a meal prepper, I want the app to work without creating an account, so that I can start using it immediately with no friction.

## Implementation Decisions

### Team Structure (3 parallel workstreams)

The app is built by 3 teams working against fixed JSON contracts:

- **Team A — UI:** Onboarding screen, pantry input with category tabs and chip UI, meal plan grid, meal card expansion, "I made this" checkbox, shopping list tab.
- **Team B — Claude API:** Accepts pantry list + user preferences, returns a structured meal plan JSON with meal names, ingredients used, missing ingredients, and recipe steps.
- **Team C — USDA API:** Accepts an ingredient list per meal, returns macro data (calories, protein, carbs, fat with quantities).

### Tech Stack

- **Framework:** Next.js (web app, no mobile)
- **State persistence:** localStorage (preferences + pantry depletion state)
- **AI:** Claude API for meal plan generation
- **Nutrition:** USDA FoodData Central API for macro data
- **No authentication, no database**

### Pantry Input

- 8 hardcoded categories: Produce, Dairy & Eggs, Meat & Seafood, Grains & Pasta, Canned & Pantry, Condiments & Spices, Legumes & Beans, Nuts & Seeds
- 15–20 hardcoded items per category (120–160 ingredients total, stored in a single JSON file)
- Type-to-filter autocomplete within each category (client-side, zero latency)
- Selected items render as removable chips

### Onboarding

- Collected fields: name, dietary restriction (none/vegetarian/vegan/gluten-free), cuisine preference (any/Italian/Asian/Mexican/Mediterranean), portion size (1-2/3-4/5+ people)
- Stored in localStorage on submission
- User lands directly on pantry input after onboarding

### Meal Plan JSON Contract (Team B → Team A)

```json
{
  "week": [
    {
      "day": "Monday",
      "meals": [
        {
          "type": "breakfast",
          "name": "Oats with Banana",
          "ingredients_used": ["oats", "banana", "milk"],
          "missing_ingredients": ["milk"],
          "steps": ["Boil oats for 5 min", "Slice banana", "Pour milk and serve"],
          "macros": {
            "calories": 350,
            "protein_g": 12,
            "carbs_g": 60,
            "fat_g": 6
          }
        }
      ]
    }
  ]
}
```

Team C populates the `macros` object. Team B generates all other fields. Team A renders the full structure.

### Pantry Depletion Logic

- Each meal card has an "I made this" toggle stored in localStorage
- On toggle: subtract `ingredients_used` from the pantry state
- Tomorrow's meal suggestions re-evaluate against the updated pantry state
- Shopping list = union of all `missing_ingredients` across remaining unchecked meals, with quantities derived from portion size preference

### Loading State

- Fun animated message: "Claude is cooking up your meal plan..." with a spinner
- Shown during Claude API call (estimated 3–5 seconds)

## Testing Decisions

Given the 2-hour build constraint, formal automated tests are out of scope. Manual testing priorities:

- **Pantry input:** Verify all 8 categories load, autocomplete filters correctly, chips add/remove properly
- **Onboarding:** Verify preferences persist in localStorage and pre-populate on return visit
- **Meal plan generation:** Verify Claude returns valid JSON matching the contract, fallback if malformed
- **Macro data:** Verify USDA API returns data for common ingredients; handle missing data gracefully (show "N/A")
- **Depletion logic:** Verify marking a meal done updates pantry state and refreshes tomorrow's view
- **Shopping list:** Verify quantities appear and list only covers remaining unchecked meals

If time permits, a unit test for the pantry depletion reducer (pure function: pantry state + meal → new pantry state) is the highest-value test since it encapsulates the core stateful logic.

## Out of Scope

- User authentication and accounts
- Photo/camera scanning of pantry (deferred to post-MVP)
- Live nutrition API autocomplete (using hardcoded ingredient list instead)
- Mobile app
- Sharing meal plans
- Calorie/macro goal tracking over time
- Recipe scaling beyond portion size preference
- Multi-user households

## Further Notes

- This is a 2-hour hackathon speed build with a team of 6, mostly beginner/vibe coders. Simplicity of each workstream is more important than feature completeness.
- The hardcoded ingredient JSON should be committed to the repo in the first 15 minutes so all teams can reference it.
- Teams should agree on the meal plan JSON contract before splitting — this is the single most important coordination step.
- USDA FoodData Central requires a free API key — Team C should register for one immediately at the start of the build.
