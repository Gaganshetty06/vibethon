# SkyEcoNet Design Guidelines

## Design Approach
**Reference-Based + Cinematic**: Drawing inspiration from futuristic space tech interfaces (SpaceX mission control, NASA dashboards) combined with modern eco-tech aesthetics (Stripe's clarity, Linear's refinement). This is a demonstration prototype requiring immersive, story-driven visuals that communicate innovation and sustainability.

## Typography System
- **Primary Font**: Inter (body text, UI elements, data displays)
- **Display Font**: Space Grotesk (headlines, hero text, section titles)
- **Hierarchy**: 
  - Hero/Display: 3xl-6xl Space Grotesk, bold
  - Section Headers: 2xl-3xl Space Grotesk, semibold
  - Body/UI: sm-base Inter, regular/medium
  - Data/Metrics: lg-2xl Inter, bold (for stats and numbers)

## Layout & Spacing
**Tailwind Units**: Consistent spacing using 2, 4, 6, 8, 12, 16, 20, 24, 32 units
- Page padding: p-6 to p-8
- Section gaps: space-y-8 to space-y-12
- Card padding: p-6 to p-8
- Component margins: m-4 to m-6

## Core Visual Language
**Glassmorphism + Neon Accents**: Translucent cards with soft blur effects, glowing edges, and vibrant accent colors for an orbital, futuristic aesthetic.

**Component Treatments**:
- Cards: Rounded-2xl corners, backdrop-blur, subtle borders with glow effects
- Buttons: Rounded-lg, gradient backgrounds (neon green to electric blue), glowing shadow on hover
- Gauges/Meters: Circular progress rings with animated fills, neon color coding
- Data panels: Semi-transparent backgrounds, thin glowing borders, soft inner shadows

## Page-Specific Layouts

### 1. Splash/Connect Page
- Full viewport height (100vh)
- Centered content with large animated tagline
- 3D/SVG Earth visualization with orbiting satellite trails (using Framer Motion or Three.js)
- Primary CTA button: Large (px-8 py-4), neon green gradient, centered below tagline
- AI voice line: Small text below button, animated fade-in
- Background: Deep navy gradient with subtle star field or orbital grid pattern

### 2. Home Dashboard
- Grid layout: Main visualization (60% width) + sidebar panels (40%)
- **Central Earth Visualization**: Large interactive globe with satellite orbit paths, real-time position updates
- **Metrics Sidebar**: Stacked cards showing:
  - Connection stats (speed/latency) with animated counters
  - CO₂ saved gauge (circular progress)
  - Eco efficiency meter
  - Coverage strength indicator
- **Coverage Inspector**: Input field + search button at bottom of sidebar, results display as overlay modal
- Responsive: Stack vertically on mobile (visualization full-width, then metrics)

### 3. Hey Sky AI Assistant
- Split layout: Chat history (70%) + controls (30%)
- **Chat Interface**: Message bubbles, user (right-aligned, dark) vs AI (left-aligned, glowing green border)
- **AI Orb**: Animated breathing circle with gradient fill, positioned top-right of chat area
- **Humor Slider**: Horizontal slider with percentage display, positioned in control panel
- **Input Area**: Fixed bottom, glass panel with input field + send button
- Quick prompts: Chip buttons above input ("Optimize", "Show savings", "Coverage")

### 4. Network Simulation View
- Full-width canvas area showing animated data flow
- Path visualization: Curved lines from user → satellite → ground station → cloud
- Color-coded paths with particle effects along routes
- **Control Panel**: Bottom overlay with glass background
  - "Simulate Failure" button (warning style, orange/red)
  - Status indicators showing active routes
- AI reaction: Toast notification top-right when simulation triggers

### 5. Energy & Carbon Analytics
- Dashboard grid: 3 columns on desktop (gauges, chart, tips), stacked on mobile
- **Gauges Section**: 3 circular progress meters (Energy/CO₂/Efficiency) in row
- **Chart Section**: Line chart (Recharts) showing 7-day trend, full-width
- **Eco Tips Panel**: Card with AI avatar icon, rotating tips with slide animation
- All cards: Glassmorphism treatment with subtle grid backgrounds

### 6. Community Impact
- Hero stats: Large counters in 2-column grid (users, CO₂ saved)
- Leaderboard: Table with rank badges, avatar placeholders, eco scores
- Share section: Social share buttons + badge preview (centered, highlighted card)
- Confetti animation on badge generation

### 7. Demo Mode
- Overlay modal (90vw, 80vh) with dark backdrop
- Progress bar at top showing demo sequence steps
- Central animation area with step-by-step visuals
- AI narration text: Bottom overlay, typewriter effect
- Auto-advance with 8-12s per stage, finale confetti burst

## Component Library

**Navigation**: Top bar (sticky), logo left, mode toggles center, settings icon right
**Cards**: Rounded-2xl, backdrop-blur-lg, border with neon glow, p-6
**Buttons**: Primary (neon green gradient), Secondary (electric blue), Danger (solar yellow/red)
**Inputs**: Glass background, neon border on focus, rounded-lg
**Gauges**: Circular (stroke-dashoffset animation), bar (linear gradient fill)
**Badges**: Rounded-full, small text, glowing background
**Modals**: Centered, max-w-4xl, glass backdrop, smooth scale-in animation

## Animations & Interactions
- **Page Transitions**: Framer Motion fade + slide (duration 300-500ms)
- **Globe Rotation**: Continuous slow rotation (20-30s per revolution)
- **Satellite Orbits**: Elliptical paths with 3-5s animation loops
- **Data Flow**: Particle systems along paths, 2-3s travel time
- **Gauges**: Animated fill on mount and value change (spring animation)
- **AI Orb**: Breathing pulse (1.5s loop), glow intensity changes on interaction
- **Hover States**: Subtle scale (1.02-1.05), glow enhancement
- **Lottie Icons**: Use for satellite, energy, eco-leaf icons with loop/play-once as appropriate

## Images
**Hero Section (Splash)**: Large background image of Earth from orbit with satellite silhouettes, subtle overlay gradient for text readability
**Dashboard Globe**: 3D rendered or high-quality SVG Earth texture with continents visible
**AI Avatar**: Abstract geometric orb or satellite icon (Lottie animation preferred)
**Satellite Models**: Simplified 3D renders or illustrated icons showing solar panels

## Accessibility
- ARIA labels on all interactive elements
- Keyboard navigation for chat, controls, and buttons
- Reduced motion toggle in settings (disables orbit animations)
- High contrast mode option (increases border visibility, reduces blur)
- Focus indicators: 2px neon outline on all focusable elements

## Responsive Breakpoints
- Mobile (<640px): Single column, stacked cards, simplified animations
- Tablet (640-1024px): 2-column grids, reduced globe size
- Desktop (>1024px): Full multi-column layouts, enhanced visualizations

**Critical**: Every section must feel complete and production-ready. This is a hackathon demo requiring maximum visual impact—prioritize cinematic animations, smooth transitions, and intelligent visual storytelling over conservative designs.