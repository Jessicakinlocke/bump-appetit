# Bump Appetit

A friendly pregnancy food-safety checker. Type a food, get an instant traffic-light answer
(green = safe, amber = in moderation, red = save for later), based on NHS guidance.

- **index.html** — the whole page (design, layout, food check)
- **foods.js** — the food list and NHS-based ratings
- **config.js** — connection settings for the database/login
- **netlify.toml** — hosting settings for Netlify

Sign-in and saving use Supabase (with Google login and per-user privacy).
Food guidance is based on the NHS: https://www.nhs.uk/pregnancy/keeping-well/foods-to-avoid/
This is general guidance, not medical advice.
