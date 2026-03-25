# Royal Events Planner - Implementation Plan

## Goal Description
Create a visually stunning, class, and premium static website for "Royal Events Planner" located in Patna, Bihar. The goal is to build a high-converting landing page with luxurious design aesthetics (White, Gold, and Black), smooth animations, and top-tier local SEO optimization.

## Design Research & Inspiration Strategy
To achieve a "global premium" feel, the design will take cues from luxury wedding planners and high-end hospitality brands:
- **Typography:** Combining a sophisticated Serif font (`Playfair Display` or `Cormorant Garamond`) for headings with a clean Sans-Serif font (`Montserrat` or `Inter`) for body copy.
- **Color Palette:** 
  - Backgrounds: Elegant White (`#FFFFFF`) and Off-White/Pearl (`#F9F9F9`), contrasted with Deep Black (`#111111`) for premium sections (like About or Portfolio).
  - Accents: Metallic Gold (`#D4AF37` or `#C5A059`) for buttons, icons, and highlights to exude luxury.
- **Layout:** Generous whitespace (negative space) to let high-quality imagery breathe. Asymmetrical grids in the portfolio and alternating image-text blocks for a modern editorial feel.
- **Visual Storytelling:** Large hero banners, emotion-driven copy, and elegant micro-interactions (e.g., slow zoom on hover for images).

## Proposed Layout & Structure

### Files structure:
- `/index.html` - Main structure and content
- `/css/style.css` - Global styles, variables, typography, and responsive rules
- `/css/animations.css` - Keyframe animations, hover effects, and scroll transitions
- `/js/main.js` - Logic for sticky header, mobile menu, scroll observer animations, and gallery lightbox

### Sections:
1. **Header/Navbar:** Sticky, transparent to solid Gold/Black on scroll.
2. **Hero:** Full-screen background image/video with parallax, large serif headline, and dual CTA buttons.
3. **Services:** Minimalist cards with gold icons and hover elevations.
4. **Portfolio (Gallery):** CSS Grid masonry layout with a lightbox feature for full-screen viewing.
5. **Why Choose Us:** Feature list with elegant icons and short descriptions.
6. **About Us:** Image on one side with gold border accents, story on the other.
7. **Testimonials:** Elegant carousel or grid of client quotes.
8. **Packages / Pricing:** Beautiful pricing tier cards.
9. **Call to Action:** Statement text with strong conversion buttons.
10. **Contact & Footer:** Location maps, deep footer links, contact info, and SEO-rich location text (Patna).
11. **Floating Elements:** WhatsApp and Phone icons pinned to bottom corners.

## SEO Optimization Strategy
- **Keywords:** "Event planner in Patna", "Best Wedding planner in Patna", "Birthday event organizer near me". These will be distributed naturally across headers, body text, and footer.
- **Meta Tags:** Comprehensive title and meta descriptions.
- **Semantic HTML:** Strict usage of `<header>`, `<main>`, `<section>`, `<footer>`, `<article>`, and proper `H1-H6` hierarchies.

## Verification Plan
1. **Visual QA:** Ensure gold gradients, serif typography, and rich black contrasts render perfectly.
2. **Responsive Check:** Test on mobile and tablet viewport widths to ensure the "mobile-first" approach succeeds without breaking layouts.
3. **Performance Check:** Ensure animations don't cause layout thrashing and scrolling is smooth.
4. **SEO Check:** Verify headings hierarchy and keywords inclusion.
