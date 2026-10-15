PORTFOLIO LANDING PAGE - SETUP INSTRUCTIONS

Folder Structure:
-----------------
landing-page-portfolio/
│
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── images/
    └── photo.jpeg (YOUR PROFILE PHOTO)

Setup Steps:
------------
1. Create a folder named "landing-page-portfolio"
2. Inside create folders: "css", "js", "images"
3. Copy your profile photo as "photo.jpeg" into the "images" folder
4. Create index.html and paste the HTML code
5. Create style.css in css folder and paste CSS code
6. Create script.js in js folder and paste JS code

To Run:
-------
Double-click index.html OR use Live Server in VS Code

Customization:
--------------
- Update email/phone in contact section
- Update social media links
- Replace "resume.pdf" link with your actual resume file
- Add your GitHub project links

Features:
---------
✓ Fully Responsive (Mobile/Tablet/Desktop)
✓ Smooth Scrolling Navigation
✓ Mobile Menu Toggle
✓ Skill Bar Animations
✓ Contact Form with Validation
✓ Modern Blue/White Color Scheme
---

## Week 2 Task: Interactive UI Component (Accordion)

### Component Overview
For Week 2, an interactive Accordion (FAQ) component was integrated into the portfolio. It allows users to click on questions to reveal answers, saving vertical space and improving user experience. 

### Component Features
- **Vanilla JavaScript Logic:** Uses DOM manipulation and event listeners to toggle content without any frameworks.
- **Accessible Attributes:** Includes `aria-expanded` states and uses semantic `<button>` elements for keyboard navigation (Tab + Enter).
- **Error Handling (Fallback):** A `<noscript>` block ensures all answers remain visible if JavaScript is disabled in the user's browser.
- **Animated Transitions:** Smooth CSS transitions for slide-down and a rotating "+" icon.
- **Accordion Behavior:** Opening one question automatically closes the others for a clean UI.

### How to Test the Accordion
1. **Run the Site:** Open `index.html` or view the live Netlify demo.
2. **Scroll Down:** Navigate to the "Frequently Asked Questions" section.
3. **Click a Question:** Observe the smooth slide-down animation and the icon rotating from `+` to `x`.
4. **Keyboard Test:** Press `Tab` to focus on a question button and press `Enter` to toggle it.
5. **Error Handling Test:** In your browser settings, disable JavaScript and refresh the page. All answers will be visible automatically (this is the fallback).

### File Updates for Week 2
- `index.html` — Added the FAQ `<section>` with semantic buttons.
- `css/style.css` — Added styles for the accordion, transitions, and responsive spacing.
- `js/script.js` — Added the accordion toggle logic with accessibility handling.
