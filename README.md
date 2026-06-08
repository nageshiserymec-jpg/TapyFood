# 🌶️ Tapy Food — Street Food Delivery App 🍛

Welcome to **Tapy Food**! This project is a visually striking, interactive food delivery landing page inspired by the bustling, energetic vibe of night-market street foods and the premium physics-based aesthetic of modern culinary platforms (inspired by *Gourou Indian Food*). 

Here, bold dark backgrounds meet neon-accented components, complete with floating food particles that drift across the screen to create an immersive, living user interface.

---

## 🎨 The Theme: "Street Food" (Night-Market Neon) 🌃

The core theme of Tapy Food is **"Street Food: Night-market neon on butcher paper"**. 
It combines a deep, midnight-sky background with hot neon-red accents and warm, paper-like cream surfaces to represent the rustic but vibrant experience of street food stalls after sunset.

### 🔴 Color Palette
We use a highly curated, contrast-rich color scheme to make elements pop:

*   ⬛ **Primary/Background:** `#0D0906` — A deep midnight-coffee black that represents the night.
*   🟫 **Secondary/Accents:** `#7A6A54` — A warm roasted-grain brown for secondary structures, dividers, and neutral text.
*   🔥 **Tertiary/Neon Highlight:** `#F23C3C` — A blazing hot neon red (like tandoori flames or neon signs) used for critical CTAs, ratings, and icons.
*   🍦 **Neutral Text/Highlights:** `#F5E9CF` — A soft, warm vanilla-cream tone that prevents text strain and feels premium compared to harsh white.
*   📇 **Surface Panels:** `#1A1410` / `#FCF3DC` — Soft charcoal-brown or butcher-paper cream for cards and overlays.

---

## ✍️ Design Language & Typography 📐

To make the design look premium, we avoided standard system fonts and integrated curated Google Fonts that define our identity:

*   🍟 **Display Text (Headers):** `'Bowlby One'` (cursive)  
    *   *Where:* App brand title, Hero headers, main section headings.
    *   *Vibe:* Super bold, chunky, playful, and immediately eye-catching — similar to hand-painted street food signs.
*   💬 **Body Text:** `'DM Sans'` (sans-serif)  
    *   *Where:* Paragraphs, cards, metadata, and buttons.
    *   *Vibe:* Highly legible, clean, modern, and readable at all screen sizes.

### 📐 Spacing & Layout
*   **Layout:** Responsive CSS Grid and Flexbox structures that reflow automatically depending on screen width.
*   **Gaps:** Built on a strict grid (`8px` small, `16px` medium, `32px` large spacing blocks).
*   **Borders & Radius:** Softened corners with a modern container rounding system:
    *   `--rounded-sm: 4px` (for small components, inputs)
    *   `--rounded-md: 8px` (for buttons, icons)
    *   `--rounded-lg: 14px` (for large card blocks and hero containers)

---

## 🍕 Interactive Features & Animations 🚀

What makes Tapy Food feel "alive" are the carefully tuned micro-interactions and transitions:

1.  **🍛 Floating Food Background:**
    *   A continuous stream of food emojis (🍛, 🌶️, 🍕, 🥘, 🧄, 🍗, 🫓, 🍲, 🥗, ☕, 🍰, 🔥, 🥄, 🍚, 🫕) rises gently from the bottom of the screen.
    *   Using keyframes, they drift upward, rotate, and fade dynamically, mimicking rising steam or street food aromas.
2.  **⚡ Interactive Card Hover Effects:**
    *   Food cards elevate slightly (`transform: translateY(-8px)`), cast a soft glowing shadow, and display a neon border accent.
    *   The food images scale subtly inside their containers to draw focus.
3.  **🔴 Pulsing Brand Icon:**
    *   The primary brand logo (`🍴`) rotates and pops out (`scale(1.15)`) when hovered, with smooth transitions.
4.  **🔗 Glowing Navigation Items:**
    *   The navigation links feature a custom under-line hover transition that expands from the center, colored in fiery red.

---

## 📦 What's Inside (Content Summary) 📋

The landing page is split into five logical, high-impact sections:

| Section | Content Details | Visual Highlights |
| :--- | :--- | :--- |
| **🏠 Hero Banner** | Tapy Food brand greeting, key stats (5,000+ restaurants, 50+ cities), CTA buttons. | Large Unsplash food-spread overlay banner with darkened glassmorphism overlay. |
| **ℹ️ About Us** | The story of Tapy Food starting from 5 foodies to 10,000+ employees. | A premium metric comparison table detailing daily orders, delivery times, and cities. |
| **🏆 Best Sellers** | Handpicked crowd-favourites like *Hyderabadi Dum Biryani*, *Classic Margherita Pizza*, and *Masala Dosa*. | Interactive cards with prices, ratings, high-quality images, and order buttons. |
| **⭐ Best Restaurants** | Highlights of partner chains (*The Biryani Life*, *Pizza Hut*, *KFC*, *Burger King*). | Minimalist, clean-cut restaurant partner badges with hover expansions. |
| **📞 Contact** | Feedback forms, operating hours, and location address. | Full dark form fields with glowing focus states and animated send buttons. |

---

## 🛠️ How to View the Project 🖥️

Since this is built with pure **HTML5** and **Vanilla CSS3**, you don't need any complex installation steps:

1.  Clone or download this folder (`Css-Day-03`).
2.  Double-click the `index.html` file to open it in your default web browser (Chrome, Edge, Safari, Firefox).
3.  *For the best development experience:* Open the folder in VS Code, right-click `index.html`, and select **Open with Live Server**.

---

*Made with ❤️, 🌶️, and a lot of spices by Tapy Food Dev Team.*
