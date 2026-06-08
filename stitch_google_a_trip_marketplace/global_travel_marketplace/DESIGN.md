---
name: Global Travel Marketplace
colors:
  surface: '#faf8ff'
  surface-dim: '#dad9e0'
  surface-bright: '#faf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f3fa'
  surface-container: '#eeedf4'
  surface-container-high: '#e8e7ee'
  surface-container-highest: '#e2e2e9'
  on-surface: '#1a1b20'
  on-surface-variant: '#434651'
  inverse-surface: '#2f3036'
  inverse-on-surface: '#f1f0f7'
  outline: '#747782'
  outline-variant: '#c4c6d3'
  surface-tint: '#375ca8'
  primary: '#002155'
  on-primary: '#ffffff'
  primary-container: '#003580'
  on-primary-container: '#7fa1f2'
  inverse-primary: '#b0c6ff'
  secondary: '#a83900'
  on-secondary: '#ffffff'
  secondary-container: '#fd5900'
  on-secondary-container: '#501600'
  tertiary: '#451200'
  on-tertiary: '#ffffff'
  tertiary-container: '#692101'
  on-tertiary-container: '#ef875e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d9e2ff'
  primary-fixed-dim: '#b0c6ff'
  on-primary-fixed: '#001945'
  on-primary-fixed-variant: '#1a438e'
  secondary-fixed: '#ffdbcf'
  secondary-fixed-dim: '#ffb59a'
  on-secondary-fixed: '#380d00'
  on-secondary-fixed-variant: '#802900'
  tertiary-fixed: '#ffdbcf'
  tertiary-fixed-dim: '#ffb59a'
  on-tertiary-fixed: '#380d00'
  on-tertiary-fixed-variant: '#7b2e0d'
  background: '#faf8ff'
  on-background: '#1a1b20'
  surface-variant: '#e2e2e9'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: '600'
    lineHeight: 38px
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 16px
  price-display:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 24px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  section-gap: 64px
  stack-sm: 4px
  stack-md: 12px
  stack-lg: 24px
---

## Brand & Style

The design system is engineered for a high-trust, high-volume travel marketplace catering to both individual travelers and B2B organizers. The brand personality is **reliable, professional, and effortless**. It aims to reduce the cognitive load of planning complex group departures by utilizing a "Clean Corporate Modernism" aesthetic—drawing inspiration from industry leaders like Airbnb for its approachability and MakeMyTrip for its functional density.

The visual language focuses on clarity and "beginner-friendliness." This is achieved through a structured hierarchy, generous whitespace to prevent information overload, and a sophisticated professional tone that ensures B2B partners feel the platform is a robust tool for business.

The emotional response is one of **confidence and momentum**. By using a structured layout and high-contrast call-to-actions, the UI guides the user from exploration to booking without friction.

## Colors

This design system utilizes a high-contrast palette designed for legibility and clear action mapping.

- **Primary (Dark Blue):** Used for brand presence, headers, navigation backgrounds, and primary interactive states. It conveys stability and institutional trust.
- **Secondary/CTA (Orange):** Reserved strictly for conversion points (Book Now, Search, Primary Buttons). This high-energy hue ensures the "money-making" actions are never missed.
- **Surface & Background:** A pure white background provides the "breathability" seen in premium travel apps, while the Light Gray surface is used to demarcate card containers and secondary content areas.
- **Text:** Deep Charcoal is used instead of pure black to reduce eye strain while maintaining maximum accessibility for long-form itineraries.

## Typography

The typography system relies exclusively on **Inter**, a typeface designed for user interfaces. It provides exceptional legibility at small sizes (essential for itinerary details) and a clean, neutral character at large sizes.

- **Pricing:** Currency symbols (₹) should be rendered with the same weight as the price value but can be scaled down by 15% to emphasize the numerical value.
- **Hierarchy:** Use semi-bold (600) for section headers and bold (700) for trip titles and pricing to ensure they anchor the page layout.
- **Labels:** Small caps or bold labels in `body-sm` should be used for metadata like "DEPARTURE DATE" or "SLOTS LEFT."

## Layout & Spacing

The design system follows a 12-column fluid grid for desktop and a single-column layout for mobile. 

- **The 8px Rule:** All spacing increments must be multiples of 8px. This creates a rhythmic, predictable layout that feels professional.
- **Card Grids:** Trip listings should be displayed in a 3-column grid on desktop (approx. 400px per card) and a 1-column stack on mobile.
- **Sticky Elements:** The "Booking Bar" on trip detail pages must be sticky—at the top for desktop (integrated with nav) and at the bottom for mobile—to keep the price and "Book Now" CTA accessible at all times.
- **Whitespace:** Increase vertical spacing between sections (`section-gap`) to 64px on desktop to ensure the "clean" Airbnb-style feel.

## Elevation & Depth

To maintain a clean and professional look, the design system uses **Tonal Layers** supplemented by very soft, modern shadows.

- **Level 0 (Base):** Background (#FFFFFF).
- **Level 1 (Cards):** Surface (#F5F7FA) or White with a 1px border (#E2E8F0).
- **Level 2 (Hover/Active):** A soft, diffused shadow (`0 4px 12px rgba(0, 0, 0, 0.05)`) to indicate interactivity.
- **Floating Elements:** Modals and sticky booking bars use a more pronounced shadow (`0 12px 24px rgba(0, 53, 128, 0.08)`) to separate them from the content layer.
- **Dividers:** Use 1px hair-lines in `#E2E8F0` for separating list items or itinerary days.

## Shapes

The shape language is "Soft Professional." A standard corner radius of **8px** (Level 2) is applied to all primary components to balance the friendliness of a consumer app with the structure of a B2B tool.

- **Standard (8px):** Primary buttons, input fields, and product cards.
- **Large (16px):** Featured promotional banners and modal containers.
- **Pill (100px):** Tags, chips (e.g., "Best Seller", "Group Full"), and search bar containers.

## Components

### Buttons
- **Primary:** Orange (#FF5A00) background, white text, 8px radius. High-emphasis for "Book Now."
- **Secondary:** Dark Blue (#003580) border (2px), white background, Dark Blue text. Used for "View Details."
- **Ghost:** No background, Dark Blue text. Used for less important actions like "Add to Wishlist."

### Trip Cards
- **Image:** 4:3 aspect ratio with 8px top-corner radius.
- **Content:** Trip title (Headline-md), Location/Duration (Body-sm + Icon), Price (Price-display).
- **Badge:** Floating "Pill" badge in the top-left for status (e.g., "Trending").

### Input Fields
- **Search Bar:** Large, pill-shaped container with shadow. Includes distinct sections for "Where to?", "Dates", and "Guests" separated by vertical dividers.
- **Forms:** 8px radius, 1px border (#E2E8F0), with `body-md` text size. Focus state uses a 2px Primary Blue border.

### Itinerary Accordion
- **Header:** Bold day number (e.g., Day 01) with a summary of the destination.
- **Body:** Bulleted lists of inclusions/activities using `body-md`.

### Status Chips
- **Success (Green):** Used for "Verified Organizer" or "Booking Confirmed."
- **Alert (Orange):** Used for "Only 2 slots left."