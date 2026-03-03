# Layout Challenges

CSS Flexbox & Grid challenges for design engineering apprentices.

## How It Works

1. Open a challenge folder
2. Open `index.html` in your browser
3. **Do not edit the HTML** — write all your CSS in `styles.css`
4. Each `styles.css` has a comment block describing the goal and hints
5. Refresh the browser to see your changes

## Challenges

| # | Challenge | Layout Tool | Difficulty |
|---|-----------|-------------|------------|
| 1 | [Navigation Bar](challenge-1-navbar/) | Flexbox | Starter |
| 2 | [Card Row](challenge-2-card-row/) | Flexbox | Starter |
| 3 | [Holy Grail — Flexbox](challenge-3-holy-grail-flex/) | Flexbox | Intermediate |
| 4 | [Holy Grail — Grid](challenge-4-holy-grail-grid/) | Grid | Intermediate |
| 5 | [Dashboard Tiles](challenge-5-dashboard/) | Grid | Intermediate |
| 6 | [Photo Gallery](challenge-6-gallery/) | Grid | Intermediate |
| 7 | [Pricing Cards](challenge-7-pricing/) | You Decide | Advanced |
| 8 | [App Layout](challenge-8-app-layout/) | You Decide | Advanced |
| ★ | [Magazine Layout](bonus-magazine/) | Advanced | Bonus |

## Rules

- **Never edit the HTML files.** All styling goes in `styles.css`.
- Each challenge imports `base.css` — this gives boxes their colors and default sizing. Don't modify it.
- The boxes already have `display: flex`, `align-items: center`, and `justify-content: center` for centering their text labels. Your job is to lay out the boxes on the page using flexbox and/or grid on the **parent containers**.

## Tips

- Start with Challenges 1 and 2 to get comfortable with flexbox basics.
- Do Challenges 3 and 4 back-to-back to feel the difference between flexbox and grid for the same layout.
- Challenges 7 and 8 have no hints — use what you've learned.
- The bonus is open-ended. Get creative.

## Quick Reference

**Flexbox** — best for one-dimensional layouts (rows or columns):
- `display: flex`
- `flex-direction`, `justify-content`, `align-items`, `gap`
- `flex: 1` to make children share space equally

**Grid** — best for two-dimensional layouts (rows AND columns):
- `display: grid`
- `grid-template-columns`, `grid-template-rows`
- `grid-template-areas` + `grid-area`
- `grid-column: span 2`, `grid-row: span 2`
- `gap`
