/* ===================================
   ANIMATION REFERENCE GUIDE
   =================================== */

/*
This file documents all animations and interactive features
in the Haider Portfolio website for easy reference and customization.
*/

// ===================================
// 1. TYPING ANIMATION
// ===================================
/*
Location: Hero Section
File: script.js - initTypingAnimation()
Effect: Rotates through skills with typing/deleting effect
Skills Array: 
  - Web Developer
  - UI/UX Designer
  - HTML Expert
  - CSS Specialist
  - JavaScript Developer
  - Python Programmer
  - Thumbnail Designer
  - Graphics Designer
  - FB Ads Expert

Customization:
- Typing Speed: 100ms (variable: typingSpeed)
- Deleting Speed: 50ms
- Pause Duration: 2000ms (2 seconds)
*/

// ===================================
// 2. ANIMATED COUNTERS
// ===================================
/*
Location: About Section
File: script.js - initCounters()
Effect: Numbers count up from 0 to target value
Counters:
  - Years Experience: 3+
  - Projects Completed: 70+
  - Satisfied Clients: 50+

Customization:
- Duration: 2000ms (2 seconds)
- Trigger: When section is 50% visible
*/

// ===================================
// 3. SKILL PROGRESS BARS
// ===================================
/*
Location: Skills Section
File: script.js - initSkillBars()
Effect: Progress bars animate from 0% to target percentage
Skills & Percentages:
  - HTML: 95%
  - CSS: 92%
  - JavaScript: 88%
  - Basic Python: 75%
  - Thumbnail Designing: 90%
  - Graphics Designing: 87%
  - FB Ads Expert: 93%

Customization:
- Animation Duration: 2s (CSS transition)
- Trigger: When section is 30% visible
- Gradient: var(--gradient-primary)
*/

// ===================================
// 4. GRADIENT ORBS
// ===================================
/*
Location: Hero Section Background
File: style.css - .gradient-orb
Effect: Floating orbs with blur effect
Orbs:
  - Orb 1: Cyan, top-left, 500px
  - Orb 2: Purple, bottom-right, 400px
  - Orb 3: Pink, center, 350px

Animation:
- Duration: 20s infinite
- Movement: Float pattern
- Parallax: Mouse movement responsive
*/

// ===================================
// 5. NAVBAR SCROLL EFFECT
// ===================================
/*
Location: Navigation Bar
File: script.js - initNavbar()
Effect: Navbar becomes solid with backdrop blur on scroll
Trigger: Scroll > 100px

Features:
- Background opacity change
- Backdrop blur: 20px
- Active link highlighting
- Smooth transitions
*/

// ===================================
// 6. GLASSMORPHISM CARDS
// ===================================
/*
Location: All sections
File: style.css - .glass-card
Effect: Frosted glass appearance

Properties:
- Background: rgba(20, 20, 30, 0.6)
- Backdrop Filter: blur(20px)
- Border: 1px solid rgba(255, 255, 255, 0.1)
- Border Radius: 16px
- Box Shadow: Medium shadow

Hover Effect:
- Transform: translateY(-5px)
- Border Color: Cyan accent
- Enhanced shadow
*/

// ===================================
// 7. PROJECT CARD TILT
// ===================================
/*
Location: Projects Section
File: script.js - Project card event listeners
Effect: 3D tilt effect on mouse movement

Calculation:
- Perspective: 1000px
- Rotation Range: ±10deg
- Based on mouse position relative to card center

Reset: On mouse leave
*/

// ===================================
// 8. BUTTON RIPPLE EFFECT
// ===================================
/*
Location: All buttons
File: script.js - createRipple()
Effect: Material Design ripple on click

Features:
- Creates expanding circle from click point
- Duration: 600ms
- Auto-removes after animation
- Works on all .btn elements
*/

// ===================================
// 9. SMOOTH SCROLL
// ===================================
/*
Location: All navigation links
File: script.js - initSmoothScroll()
Effect: Smooth scrolling to sections

Features:
- Offset: 80px (for fixed navbar)
- Behavior: smooth
- Works with all anchor links
*/

// ===================================
// 10. THEME TOGGLE
// ===================================
/*
Location: Navbar
File: script.js - initThemeToggle()
Effect: Switch between dark and light themes

Features:
- Saves preference to localStorage
- Icon changes (moon/sun)
- Smooth color transitions
- Updates CSS custom properties
*/

// ===================================
// 11. AOS (Animate On Scroll)
// ===================================
/*
Location: All sections
Library: AOS 2.3.1
Effects Used:
  - fade-up: Elements fade in while moving up
  - fade-right: Elements fade in from right
  - fade-left: Elements fade in from left
  - zoom-in: Elements zoom in while fading

Configuration:
- Duration: 1000ms
- Once: true (animate only once)
- Offset: 100px
- Delays: Staggered (100ms, 150ms, 200ms, etc.)
*/

// ===================================
// 12. FLOATING CARDS
// ===================================
/*
Location: Hero Section (around profile image)
File: style.css - .floating-card
Effect: Cards float up and down

Cards:
  - Card 1: "Web Dev" - Top right
  - Card 2: "Designer" - Bottom left
  - Card 3: "FB Ads" - Bottom right

Animation:
- Duration: 3s infinite
- Movement: 20px vertical
- Staggered delays: 0s, 1s, 2s
*/

// ===================================
// 13. SCROLL INDICATOR
// ===================================
/*
Location: Bottom of Hero Section
File: style.css - .scroll-indicator
Effect: Animated mouse with scrolling wheel

Features:
- Mouse icon with moving wheel
- Bounce animation
- "Scroll Down" text
- Fades on scroll
*/

// ===================================
// 14. INPUT FOCUS EFFECTS
// ===================================
/*
Location: Contact Form
File: style.css - input:focus
Effect: Glowing border and background change

Features:
- Border Color: Cyan
- Box Shadow: Cyan glow
- Background opacity increase
- Icon color change
*/

// ===================================
// 15. SOCIAL LINK HOVER
// ===================================
/*
Location: Hero, Contact, Footer
File: style.css - .social-link:hover
Effect: Lift and glow on hover

Features:
- Transform: translateY(-5px)
- Background: Gradient
- Box Shadow: Cyan glow
- Smooth transition
*/

// ===================================
// 16. SKILL ICON ANIMATIONS
// ===================================
/*
Location: Skills Section
File: style.css - .skill-card:hover .skill-icon
Effect: Scale and rotate on card hover

Features:
- Scale: 1.1
- Rotation: 5deg
- Smooth transition
- Maintains glow effect
*/

// ===================================
// 17. SERVICE ICON ANIMATIONS
// ===================================
/*
Location: Services Section
File: style.css - .service-card:hover .service-icon
Effect: Scale and rotate on card hover

Features:
- Scale: 1.1
- Rotation: -5deg (opposite direction)
- Gradient background
- Enhanced glow
*/

// ===================================
// 18. PROJECT IMAGE ZOOM
// ===================================
/*
Location: Projects Section
File: style.css - .project-card:hover .project-image img
Effect: Image scales up on hover

Features:
- Scale: 1.1
- Duration: 0.5s
- Smooth transition
- Overlay appears simultaneously
*/

// ===================================
// 19. MOBILE MENU ANIMATION
// ===================================
/*
Location: Mobile Navigation
File: script.js - Hamburger click event
Effect: Hamburger transforms to X, menu slides in

Features:
- Hamburger lines rotate and fade
- Menu slides from left
- Backdrop blur
- Smooth transitions
*/

// ===================================
// 20. PARALLAX MOUSE MOVEMENT
// ===================================
/*
Location: Hero Section Background
File: script.js - mousemove event
Effect: Gradient orbs move based on mouse position

Features:
- Subtle movement
- Different speeds for each orb
- Creates depth effect
- Smooth following
*/

// ===================================
// PERFORMANCE NOTES
// ===================================
/*
Optimizations:
1. Debounced scroll events (100ms)
2. Intersection Observer for visibility detection
3. CSS transforms for animations (GPU accelerated)
4. RequestAnimationFrame for counter animations
5. Minimal DOM manipulation
6. Event delegation where possible
7. Lazy initialization of animations

Browser Compatibility:
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Fallbacks for older browsers
- Progressive enhancement approach
*/

// ===================================
// CUSTOMIZATION TIPS
// ===================================
/*
To modify animations:

1. Speed Changes:
   - CSS: Adjust transition/animation duration
   - JS: Modify timeout/interval values

2. Color Changes:
   - Update CSS custom properties in :root
   - Gradients automatically update

3. Adding New Animations:
   - Use AOS data attributes
   - Or create custom CSS animations
   - Follow existing patterns

4. Disabling Animations:
   - Remove AOS attributes
   - Set transition: none in CSS
   - Comment out JS animation functions

5. Mobile Optimization:
   - Reduce animation complexity
   - Use prefers-reduced-motion media query
   - Disable parallax on mobile
*/
