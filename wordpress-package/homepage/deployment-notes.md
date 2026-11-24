# WordPress Deployment Guide — Homepage Redesign

## Overview

- **Source File**: `wordpress-package/homepage/homepage-elementor.html`
- **Target Page**: Blast Learning India Homepage (`/`)
- **Hosting Stack**: WordPress + Elementor Pro
- **Theme Builder Components**:
  - Global Header (Elementor Header ID 55)
  - Global Footer (Elementor Footer ID 185)

---

## Deployment Steps in WordPress

### Step 1: Open the Homepage in Elementor
1. Log in to WordPress Admin (`/wp-admin/`).
2. Go to **Pages** &rarr; **All Pages**.
3. Locate **Home** (Front Page).
4. Click **Edit with Elementor**.

### Step 2: Set Page Layout Template
1. In the bottom-left Elementor settings panel (Gear icon ⚙️), click **Page Settings**.
2. Set **Page Layout** to:
   - `Elementor Full Width` (Recommended) or `Default`.
   - **DO NOT** select `Elementor Canvas` (Canvas strips the global header and footer).
3. The global Header (ID 55) and global Footer (ID 185) will automatically render at the top and bottom.

### Step 3: Insert Custom HTML Widget
1. Create a single 1-column Section / Container:
   - Content Width: `Full Width`
   - Columns Gap: `No Gap`
   - Padding / Margin: `0px`
2. Drag an **HTML** widget into this container.
3. Open `homepage-elementor.html` in a text editor, copy the entire contents, and paste into the HTML Code box.

### Step 4: Verify and Publish
1. Preview the page in Elementor or via Preview Changes.
2. Check that the page flows naturally between Header 55 and Footer 185.
3. Check mobile preview (375px–430px) and desktop preview (1440px).
4. Click **Update** to publish the redesigned homepage.

---

## Technical Safeguards

- **Strict CSS Isolation**: All styles are scoped strictly beneath `#blast-homepage`. No styles leak to Header 55, Footer 185, or WordPress core styles.
- **Responsive Guarantee**: Zero horizontal overflow verified across 375px, 390px, 430px, 768px, 1024px, and 1440px.
- **Zero External JS Dependencies**: Accordion, Carousel, and Modal run on pure, lightweight vanilla JavaScript.
