# 360° Garden Studio - Design Guidelines

## Design Approach
**System**: Custom nature-inspired design with glassmorphism aesthetics, optimized for immersive 3D interactions and data visualization. Drawing inspiration from modern 3D applications like Sketchfab and nature-focused platforms.

## Core Design Principles
- Immersive 360° experience with minimal UI obstruction
- Nature-inspired aesthetics with garden-toned palette
- Glassmorphism effects for floating panels
- Clean, elegant interfaces that don't compete with 3D content
- Mobile-responsive with VR preview capability

## Typography
- **Primary Font**: Inter or similar modern sans-serif via Google Fonts
- **Headers**: Bold weights (700) for main title "🌿 360° Garden Studio"
- **Body Text**: Regular (400) and medium (500) weights for controls and labels
- **Plant Labels**: Medium weight (500) for readability over 3D scene
- **Sizes**: Large headers (2xl-3xl), medium UI text (base-lg), small metadata (sm)

## Layout System
- **Spacing Units**: Tailwind units of 2, 4, 6, 8, 12, 16 for consistent rhythm
- **Container Strategy**: Full-viewport 3D canvas with floating overlay panels
- **Panel Positioning**: Fixed positioning for controls and sidebars that don't scroll with canvas

## Component Library

### Header Section
- Prominent "🌿 360° Garden Studio" title with nature emoji
- Minimal header bar with glassmorphism background
- Upload Images, Save Scene, Reset View buttons in header

### Upload Panel
- Glassmorphism card with soft green gradient backdrop
- Drag-and-drop zone with dashed border and center-aligned upload icon
- "Click to upload or drag panoramic images" instructional text
- Supported formats indicator (JPG, PNG)

### 360° Canvas Area
- Full-viewport Three.js rendering area
- Equirectangular panoramic image as environment texture
- 3D plant markers as floating interactive spheres or pin icons
- Hover state showing plant name tooltip above marker
- Draggable markers with visual feedback during repositioning

### Plant Details Sidebar
- Slide-in panel from right side (fixed positioning)
- Glassmorphism background for semi-transparency over 3D scene
- Editable fields: Plant Name (inline text input), Confidence score (read-only badge), Coordinates (yaw/pitch display)
- Action buttons: Save Changes, Delete Plant
- Close button (X) in top-right corner

### Floating Control Panel
- Bottom-center or corner-positioned glassmorphism control bar
- Controls: 360° Navigation arrows, Zoom in/out, Auto-rotate toggle, Day/Night mode toggle
- Icon-only buttons with tooltips on hover
- Compact, non-intrusive design

### Toast Notifications
- Top-right positioned notifications
- Success states: "Upload complete", "Plants detected", "Scene saved"
- Nature-toned success colors (soft greens)
- Auto-dismiss after 3-4 seconds

### Plant Markers (3D Elements)
- Floating 3D spheres or pin-style markers
- Glow effect for selected/hovered markers
- Color-coded by confidence (high confidence = vibrant, low = muted)
- Scale slightly on hover for feedback

## Interaction Patterns
- Click marker → Opens sidebar with plant details
- Drag marker → Reposition in 3D space with smooth transform
- Hover marker → Show plant name tooltip
- Auto-rotate camera can be toggled on/off
- Zoom via scroll wheel or control buttons

## Visual Treatments
- **Glassmorphism**: Semi-transparent panels with backdrop-blur, subtle border, and soft shadows
- **Nature Palette**: Soft greens, earthy browns, sky blues for accents
- **Gradients**: Subtle green-to-teal gradients for upload panel and headers
- **Ambient Lighting**: Soft glow around 3D scene for garden atmosphere
- **Minimal Animations**: Smooth transitions for panel slides, marker drags, and tooltip appearances

## Images
No hero image required. The 360° panoramic garden image uploaded by the user serves as the immersive background environment, rendered as a spherical texture wrapping the entire viewport.

## Accessibility
- High contrast text over glassmorphism panels
- Keyboard navigation for all interactive elements
- Focus indicators on buttons and form inputs
- Alt text for control icons
- ARIA labels for 3D markers and interactive elements