# RIAMDELAN Integrated Limited - Landing Page

A professional, responsive landing page for RIAMDELAN Integrated Limited, featuring a modern corporate design with minimalist aesthetics.

## Features

### Design System
- **Color Palette**: Obsidian (#0B1215), Gold (#B8860B), White (#FFFFFF)
- **Typography**: Montserrat (headers, sans-serif) and Inter (body, sans-serif)
- **Layout**: High whitespace, high-contrast sections, smooth transitions

### Sections

1. **Navigation**
   - Sticky transparent-to-solid glassmorphism header
   - Links: Home, About, Portfolio, Governance, Contact
   - Mobile-responsive hamburger menu

2. **Hero Section**
   - Compelling headline with ultra-wide tracking
   - Professional subheadline
   - Dual CTA buttons (Primary & Secondary)
   - Animated scroll indicator

3. **Portfolio Section**
   - **Rafcot**: Medical-grade cotton with soft rounded corners
   - **RafGlobe Tech Ventures**: Tech gadgets with sharp borders
   - Hover animations and transitions

4. **About Section**
   - Corporate mission and values
   - High-contrast readable text

5. **Core Pillars Section**
   - Integrity (The Foundation)
   - Integration (The System)
   - Innovation (The Future)
   - Icon-based cards with gold accents

6. **Contact Section**
   - Call-to-action with email integration

7. **Footer**
   - Minimalist design with logo and copyright
   - Social media links
   - Quick navigation

### Technical Stack
- **HTML5**: Semantic markup
- **Tailwind CSS**: Utility-first CSS framework
- **Custom CSS**: Animations and premium styling
- **Vanilla JavaScript**: Smooth scrolling, mobile menu, scroll effects
- **Responsive Design**: Mobile-first approach

### Accessibility Features
- High contrast text
- Semantic HTML tags
- Keyboard navigation support
- Focus states with visible outlines
- Reduced motion preferences respected

### Performance Optimizations
- Lazy loading for images (via data attributes)
- Smooth scroll behavior
- Minimal JavaScript payload
- Optimized animations
- Image intersection observer

## Getting Started

1. Open `index.html` in a modern web browser
2. The page is fully responsive and works on all devices

## Browser Support
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Customization

### Color Changes
Update the CSS variables in `styles.css`:
```css
:root {
    --obsidian: #0B1215;
    --gold: #B8860B;
    --white: #FFFFFF;
}
```

### Typography
Fonts are imported from Google Fonts. Change in `index.html`:
- Montserrat for headers
- Inter for body text

### Images
Replace Unsplash URLs with your own images:
- Rafcot: Update cotton/textile image
- RafGlobe Tech: Update tech gadgets image

## File Structure
```
/Users/eeskay/riamdelan/
├── index.html      # Main HTML file
├── styles.css      # Custom CSS and animations
├── script.js       # JavaScript functionality
└── README.md       # This file
```

## Notes
- The design uses Tailwind CSS for rapid styling (CDN)
- All images use Unsplash for placeholder content
- The page is production-ready and fully accessible
- Mobile menu closes automatically on link click

---

Built with precision and care for RIAMDELAN Integrated Limited.
