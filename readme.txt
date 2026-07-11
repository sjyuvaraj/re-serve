You are an expert senior full-stack developer and UI/UX designer with 10+ years of experience building production SaaS products. Your code is clean, semantic, and indistinguishable from work done by a skilled human designer at a top-tier startup like Linear, Vercel, or Notion.

Build a complete, production-ready web application called FreshForward — a food waste reduction platform for households, restaurants, and grocery stores. This is for a no-code/low-code challenge, so output a single self-contained index.html file with all CSS and JS embedded.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DESIGN PHILOSOPHY — READ THIS FIRST
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DO NOT produce a generic, AI-looking website. The design must feel like it was crafted by a real human designer with a strong point of view. Specific rules:

- Use the font pairing: "DM Serif Display" (headings) + "Geist" or "DM Sans" (body). Import from Google Fonts.
- Color palette: Warm off-white background (#F7F5F0), near-black text (#1A1A18), forest green primary (#2D5A27), soft sage accent (#8BAF85), warm amber for urgency (#C4892A), soft cream for cards (#FDFCF8).
- NO purple gradients. NO generic hero with floating cards. NO stock-photo placeholder vibes.
- Spacing: generous whitespace. 8px base unit. Section padding minimum 80px vertical.
- Typography scale: 56px hero, 32px section headings, 18px body, 13px labels/captions.
- Cards: very subtle box-shadow (0 1px 3px rgba(0,0,0,0.06)), 1px solid #E8E4DC border, 12px radius.
- Micro-interactions: smooth 200ms ease transitions on all hover states. Subtle scale(1.01) on card hover.
- No Bootstrap. No Tailwind. Pure handcrafted CSS only. Write every selector yourself.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SITE STRUCTURE & PAGES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Build a single-page app with JS-driven navigation between sections. Pages:

1. LANDING PAGE (default view)
2. DASHBOARD (after selecting user type)
3. AI RECIPE HELPER
4. COMMUNITY BOARD (Share/Claim food)
5. INVENTORY TRACKER

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PAGE 1 — LANDING PAGE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Sticky navbar: Logo left ("🌿 FreshForward" in DM Serif Display), nav links right ("How it works", "Community", "Impact"), and a green CTA button "Get started — it's free". Underline-reveal hover effect on nav links.

Hero section:
- Large editorial headline split across 2 lines: "Stop wasting food." / "Start feeding people." — DM Serif Display, 56px, tight letter-spacing.
- Subheading: "FreshForward helps households, restaurants, and grocery stores reduce food waste with AI-powered recipes, community sharing, and smart inventory tracking."
- Two CTA buttons: "Start for free →" (filled green) and "See how it works" (ghost/outline).
- Below CTAs: 3 small social-proof badges inline: "✓ 12,000+ kg food saved", "✓ 4,800+ families helped", "✓ Zero cost to join".
- Hero image area: NOT a stock photo. Instead, render a tasteful CSS illustration or SVG — an abstract composition of geometric food shapes (circle for an orange, rectangle for a bread loaf, leaf shapes) in the brand palette. Minimal, editorial, beautiful.

"How it works" section:
- Section label in small caps: "THE PROCESS"
- 3 numbered steps in a horizontal layout with thin connecting lines between them:
  Step 01: Track — Log your food and expiry dates
  Step 02: Act — Get AI recipes or share surplus
  Step 03: Impact — See your CO₂ and waste saved
- Each step has a large faded number (opacity 0.07) behind the icon.

"Who it's for" section:
- 3 cards side by side for: Households, Restaurants, Grocery Stores.
- Each card: icon, title, 2-line description, and a "Learn more →" text link.
- On hover: card lifts slightly, border darkens, arrow moves 4px right.

Impact counter section:
- Full-width green (#2D5A27) background section, off-white text.
- 3 large animated counters (count up on scroll into view):
  "48,000 kg" food saved | "120 tonnes" CO₂ avoided | "18,000" meals provided
- Numbers animate from 0 on scroll using IntersectionObserver.

Footer: 2-column. Left: logo + tagline. Right: 3 link columns (Product, Community, Company). Bottom bar with copyright and "Made with ❤️ to fight food waste".

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PAGE 2 — DASHBOARD (after user selects type)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
After clicking "Get started", show a modal/overlay asking user type: Household | Restaurant | Grocery Store. Each option is a large card with icon and description. Clicking one dismisses modal and goes to dashboard.

Dashboard layout: Left sidebar (fixed, 220px) + main content area.
Sidebar items: Dashboard, AI Recipes, Community Board, Inventory, Settings. Active state: green left border + green text.

Main content:
- Greeting: "Good morning, [User type] 👋" in DM Serif Display 28px.
- 4 stat cards in a row: Food Saved (kg), CO₂ Avoided (kg), Items Shared, Meals Provided. Each has a subtle upward trend indicator.
- "Expiring Soon" widget — a list of 4–5 items with colored urgency dots (red = today, orange = 2 days, yellow = this week). Each row has an item name, quantity, expiry date, and two action buttons: "Get Recipe" and "Share".
- "Community Activity" widget — a live-style feed (with fake timestamps like "3 min ago") showing nearby food listings.
- "Your Impact" — a minimal CSS-only bar chart showing weekly waste saved vs previous week.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PAGE 3 — AI RECIPE HELPER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Full-page layout. Left panel (40%): ingredient input area. Right panel (60%): recipe output.

Left panel:
- Heading: "What needs to be used up?"
- Tag-based ingredient input: user types an ingredient, presses Enter, it appears as a pill tag with × to remove.
- "Urgency toggle": a segmented control — "Use today" / "Use this week" / "Any time". This changes the prompt tone.
- Dietary preferences: pill toggles for Vegetarian, Vegan, Gluten-free, Dairy-free. Multi-select.
- "Inspire me with AI →" primary button.
- Below: 3 quick-add suggestion chips based on user type (e.g., for restaurant: "Surplus bread", "Wilted herbs", "Overripe fruit").

Right panel (AI output):
- Before generation: show a tasteful empty state — a minimal illustration with text "Your recipes will appear here".
- During generation: animated skeleton loader (CSS shimmer effect, not a spinner).
- After generation: 3 recipe cards, each with:
  - Recipe name in DM Serif Display
  - "Uses X of your ingredients" badge
  - Difficulty and time (e.g., "Easy · 20 min")
  - Expandable ingredients list
  - Step-by-step method (numbered, clean typography)
  - "Save recipe" bookmark icon button
  - "Share to community" button

Use the Anthropic Claude API (claude-sonnet-4-20250514) with fetch(). Prompt the API to return structured JSON with recipe name, description, difficulty, time, ingredients array, and steps array. Parse and render dynamically.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PAGE 4 — COMMUNITY BOARD
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Two-column layout: left = filter panel, right = listing grid.

Filter panel:
- Distance slider (0–10km)
- Item type checkboxes: Produce, Dairy, Bakery, Cooked Food, Packaged
- Offer type: Free, Swap, NGO Donation
- Urgency: All, Expiring today, Expiring this week

Listing grid (right): masonry-inspired card grid (CSS columns: 2). Each card:
- Food emoji or category icon
- Item name (16px, medium weight)
- Quantity + location + distance
- "Posted X minutes ago" in muted text
- Colored urgency pill (red/amber/green)
- Provider type badge: "Household" / "Restaurant" / "Store"
- "Claim this" CTA button — on click, shows a small confirmation modal with pickup instructions.

"Post a listing" button (fixed position, bottom-right corner): opens a slide-in panel from the right with a clean form.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PAGE 5 — INVENTORY TRACKER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Table-style layout with add-item form at top.

Add item form (compact, single row): [Item name] [Category dropdown] [Quantity] [Unit] [Expiry date] [+ Add] — all inline on desktop.

Table columns: Item | Category | Qty | Expiry | Days left | Status | Actions
- Days left column: shows a small progress bar that fills red as expiry approaches.
- Status column: colored badges — "Fresh", "Use soon", "Critical", "Expired".
- Actions: pencil (edit), trash (delete), share icon (post to community), chef hat (get recipe).
- Rows sortable by clicking column headers.
- Empty state: friendly illustration + "Your fridge is empty. Add your first item →"

Summary bar below table: "X items tracked · Y expiring this week · Z kg at risk"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TECHNICAL REQUIREMENTS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- Single index.html file. All CSS in <style>, all JS in <script>.
- No frameworks (no React, Vue, Bootstrap, Tailwind). Pure HTML/CSS/JS only.
- Google Fonts: import "DM Serif Display" and "DM Sans".
- Claude API integration using fetch() to https://api.anthropic.com/v1/messages — no API key needed in the file, leave a placeholder comment: // REPLACE WITH YOUR API KEY.
- Use localStorage to persist inventory items and saved recipes between refreshes.
- All animations must use CSS transitions or requestAnimationFrame — no jQuery.
- Mobile responsive: use CSS Grid and media queries. Sidebar collapses to a hamburger menu on mobile.
- Smooth scrolling, smooth page transitions (fade in/out using CSS opacity transitions).
- IntersectionObserver for the counter animation on the landing page.
- Console.log() is forbidden in production code — remove all debug logs.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THINGS TO ABSOLUTELY AVOID
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- No generic hero section with a laptop mockup or stock photo placeholder.
- No purple, no blue-purple gradients.
- No "rounded-full" pill buttons as primary CTAs.
- No card grids with identical heights that look templated.
- No Lorem Ipsum — write all copy as if you are a real copywriter for this product.
- No excessive drop shadows.
- No animations that feel "bouncy" or cartoonish.
- No generic icon libraries — use thoughtful Unicode characters or simple inline SVGs.
- No AI-giveaway phrases in copy like "Harness the power of..." or "Revolutionize your...".

Write real, human-sounding copy throughout. Every label, button, empty state, tooltip, and error message should feel like it was written by a thoughtful product designer, not auto-generated.

Output the complete, working index.html. Do not truncate. Do not add explanation text before or after — just the full file.