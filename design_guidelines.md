# Web & Graph Factory - Design Guidelines

## Design Approach
**Reference-Based**: Draw inspiration from modern creative agencies like Awwwards winners, Webflow showcase sites, and professional design studios that emphasize visual excellence and interactivity while maintaining professional credibility.

## Core Design Principles
1. **Visual Depth**: Multi-layered design with subtle shadows, glassmorphism effects, and depth hierarchy
2. **Purposeful Animation**: Strategic micro-interactions that enhance user experience without overwhelming
3. **Professional Polish**: Clean, modern aesthetic that builds trust while showcasing creative capability

---

## Typography System

**Primary Font**: Inter or DM Sans (Google Fonts CDN)
**Accent Font**: Space Grotesk for headings (Google Fonts CDN)

**Hierarchy**:
- Hero H1: 4rem (3rem mobile), bold, tracking tight (-0.02em)
- Section H2: 2.5rem (2rem mobile), bold
- Card H3: 1.5rem, semibold
- Body: 1.125rem, regular, line-height 1.7
- Small/Meta: 0.875rem, medium

---

## Layout System

**Spacing Units**: Tailwind classes p-4, p-6, p-8, p-12, p-16, p-20
- Sections: py-20 (desktop), py-12 (mobile)
- Card padding: p-8
- Element gaps: gap-4, gap-6, gap-8

**Container Strategy**:
- Max-width: max-w-7xl for content sections
- Full-width for hero and CTA sections with inner container
- Consistent 5% horizontal padding on mobile

---

## Component Library

### Navigation
- Fixed top navigation with backdrop blur (backdrop-filter: blur(12px))
- Logo integration: SVG logo (webgraph-logo.svg) at 48px height with animated hover scale (1.05)
- Smooth scroll navigation with active state indicators
- Mobile: Hamburger menu with slide-in drawer animation from right

### Hero Section
- Full viewport height (min-h-screen) with gradient background
- Two-column layout: Left (60%) text/CTA, Right (40%) animated illustration
- Integrate webgraph-logo.svg as large watermark (opacity 0.05) in background
- Floating geometric shapes with subtle parallax on scroll
- CTA buttons with glassmorphism effect (background: rgba(255,255,255,0.15), backdrop-blur)

### Service Cards
- Grid: 3 columns (desktop), 2 (tablet), 1 (mobile)
- Card structure: Icon area (gradient background) + Title + Description + Features list + Price tag
- Hover interaction: Lift (translateY(-8px)) + enhanced shadow + colored border reveal from left
- Icon containers: 64px circles with gradient backgrounds, rotate on hover (5deg)
- Stagger animation on scroll into view (delay 100ms per card)

### Interactive Elements

**Micro-interactions**:
- Button ripple effect on click (expanding circle from click point)
- Service cards: Icon bounces on hover
- Stats counters: Animated count-up when scrolling into viewport
- Smooth scroll with easing (scroll-behavior: smooth)

**Parallax Effects**:
- Hero background elements move at 0.5x scroll speed
- Section backgrounds with subtle vertical shift on scroll

**Form Interactions**:
- Input fields with floating labels (label moves up on focus)
- Real-time validation indicators (green checkmark / red X)
- Submit button with loading spinner state

### Process Section
- Horizontal timeline with connecting line
- 5 steps with numbered circles (80px diameter)
- Step cards appear with stagger animation on scroll
- Connecting line progressively draws on scroll

### Portfolio/Gallery Section (NEW)
- Masonry grid layout (3 columns desktop, 2 tablet, 1 mobile)
- Category filter buttons above grid (All, Web, Logo, Print)
- Images with overlay on hover revealing project title + category
- Click opens modal lightbox with project details
- Smooth filter transitions (fade out → rearrange → fade in)

### Testimonials Carousel
- 3 visible cards on desktop, auto-scroll every 5 seconds
- Manual navigation: Arrow buttons + dot indicators
- Card structure: Quote + Client photo (circular, 64px) + Name + Company
- Smooth slide transition with fade effect

### Statistics Section
- 4 columns: Projects completed, Happy clients, Years experience, Team members
- Large numbers (3rem) with animated count-up on scroll into view
- Gradient text for numbers
- Icons above each stat

### Contact Form
- Two-column layout: Form (left) + Contact info/map (right)
- Form fields: Name, Email, Service type (dropdown), Message (textarea)
- Floating labels with smooth transition
- Submit button expands to full width on mobile

### Footer
- Three-column layout: About/Logo, Quick links, Social media
- Newsletter signup with inline form
- Bottom bar with copyright and social icons
- Subtle gradient background matching header

---

## Visual Effects & Animations

**Glassmorphism**: Apply to CTA buttons, mobile menu, modal overlays
- Background: rgba(255,255,255,0.1)
- Backdrop-filter: blur(10px)
- Border: 1px solid rgba(255,255,255,0.2)

**Shadows**: Three-tier system
- Subtle: 0 2px 8px rgba(0,0,0,0.08)
- Medium: 0 8px 24px rgba(109, 40, 217, 0.15)
- Strong: 0 16px 48px rgba(109, 40, 217, 0.25)

**Transitions**: Duration 300ms, easing cubic-bezier(0.4, 0, 0.2, 1)

**Scroll Animations**: Use Intersection Observer API
- Fade in + slide up for sections (20px translateY)
- Stagger children by 100ms
- Trigger at 20% viewport visibility

---

## Images

**Hero Section**: Use abstract tech/digital illustration or gradient mesh background (NOT photograph). If using image, apply overlay gradient for text readability.

**Service Icons**: Use Font Awesome icons via CDN (fa-solid classes)

**Portfolio Section**: Placeholder images showing website mockups, logo designs, print materials (6-9 items)

**Testimonial Photos**: Circular client headshots (64px diameter with subtle shadow)

**About/Team Section**: Professional team photos in grid layout

---

## Accessibility & Polish

- Focus states: 2px solid outline with offset, high contrast color
- Keyboard navigation fully supported
- ARIA labels on interactive elements
- Smooth scroll disabled for users preferring reduced motion
- Color contrast ratio minimum 4.5:1 for body text
- Touch targets minimum 44px for mobile

---

## Mobile Responsiveness

**Breakpoints**: sm: 640px, md: 768px, lg: 1024px, xl: 1280px

**Key Adaptations**:
- Stack all multi-column layouts to single column below md
- Reduce font sizes by 20-25% on mobile
- Convert horizontal navigation to hamburger menu
- Hero: Stack text above illustration on mobile
- Gallery: 2 columns on tablet, 1 on mobile
- Increase touch target sizes to 48px minimum