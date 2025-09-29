# Mind Matters Initiative Website

## Project Overview
A responsive website for the Mind Matters Initiative, a mental health non-profit organization based in Cape Town, South Africa.

## Technical Specifications
- **HTML5**: Semantic markup structure
- **CSS3**: Advanced styling with Flexbox/Grid layouts
- **JavaScript**: Enhanced interactivity
- **Responsive Design**: Mobile-first approach

## Browser Support
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Change Log

### Part 2 Implementation (CSS & Responsive Design)

#### CSS Architecture Improvements
- **Date**: [Current Date]
- **Changes**:
  - Created external CSS stylesheet (`style.css`) with CSS custom properties
  - Implemented CSS reset for consistent cross-browser styling
  - Established typography scale using relative units (rem/em)
  - Created comprehensive layout system using CSS Grid and Flexbox
  - Added responsive design with mobile-first approach

#### Responsive Breakpoints
- **Mobile**: < 768px (default)
- **Tablet**: 768px - 1023px
- **Desktop**: 1024px - 1199px
- **Large Desktop**: 1200px+

#### Accessibility Enhancements
- Added focus states for keyboard navigation
- Implemented high contrast mode support
- Added reduced motion preferences
- Enhanced semantic HTML structure

#### Performance Optimizations
- Implemented CSS minification-ready structure
- Added lazy loading for images
- Optimized CSS delivery
- Reduced render-blocking resources

## Responsive Testing Evidence

### Desktop View (1200px+)
![Desktop View](screenshots/desktop-view.png)
- Multi-column layouts using CSS Grid
- Full navigation menu visible
- Optimized typography scale

### Tablet View (768px)
![Tablet View](screenshots/tablet-view.png)
- Adapted grid layouts (2-column)
- Adjusted font sizes
- Maintained full navigation

### Mobile View (375px)
![Mobile View](screenshots/mobile-view.png)
- Single column layout
- Hamburger menu navigation
- Optimized touch targets
- Responsive images

## CSS Features Implemented

### 1. Advanced Selectors
```css
/* Attribute selectors */
input[type="email"] { }

/* Child combinators */
nav > ul { }

/* Adjacent sibling */
h2 + p { }

/* Pseudo-classes */
:focus, :hover, :active