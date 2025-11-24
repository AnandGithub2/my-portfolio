# Anand Prajapati Portfolio Website

## Overview

A static portfolio website showcasing web development skills and services. Built with a modern frontend stack, this is a client-side only application featuring responsive design, interactive animations, and a contact form. The site serves as a personal branding platform for a web developer, displaying projects, services with pricing tiers, and contact information.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack**
- **Framework**: Bootstrap 5.3.2 for responsive grid system and UI components
- **Styling**: Custom CSS3 with CSS variables for theming, combined with Bootstrap's utility classes
- **JavaScript**: Vanilla JavaScript (ES6+) for client-side interactivity
- **Typography**: Google Fonts (Poppins family) loaded via CDN
- **Icons**: Bootstrap Icons library

**Design Pattern**: Multi-page architecture with shared navigation component
- Four standalone HTML pages (index, projects, services, contact)
- Common navigation bar duplicated across all pages
- Centralized stylesheet (`css/style.css`) for consistent theming
- Single JavaScript file (`js/main.js`) handling all interactive behaviors

**Rationale**: Static site generation approach chosen for simplicity, fast loading, and easy hosting. No build process required, making it accessible for direct deployment to any static hosting service.

**Animation Strategy**
- CSS-based transitions and transforms for performance
- Intersection Observer API for scroll-triggered animations
- Fade-in effects controlled via JavaScript class toggling
- Smooth scrolling implemented natively via CSS `scroll-behavior: smooth`

**Responsive Design**
- Mobile-first approach using Bootstrap's breakpoint system
- Flexible grid layouts adapting to viewport sizes
- Fixed navigation bar with collapsible menu for mobile devices

### Component Structure

**Navigation System**
- Fixed-top navbar consistent across all pages
- Active state management via JavaScript based on current URL path
- Toggle functionality for mobile menu (Bootstrap's collapse component)

**Page-Specific Features**
- **Home**: Hero section with full viewport height, skill showcase
- **Projects**: Grid-based project cards with image placeholders
- **Services**: Pricing table with tiered service packages
- **Contact**: Form with client-side validation

**Form Handling**
- Contact form with HTML5 validation attributes
- JavaScript-based form submission handling
- Success message display (client-side only, no backend integration)

**Cons**: No actual form submission to backend; would require integration with form service (e.g., Formspree, EmailJS) or backend API for production use.

### State Management

**Client-Side Only**
- No complex state management required
- Page state derived from URL (for navigation highlighting)
- Form state managed through DOM manipulation
- No data persistence beyond browser session

### Asset Management

**Static Assets**
- Project images stored in `/assets` directory
- External dependencies loaded via CDN (Bootstrap, Bootstrap Icons, Google Fonts)
- Custom CSS and JavaScript served from local directories

**Pros**: CDN usage provides faster loading times and reduced bandwidth costs.
**Cons**: Dependency on external CDN availability; offline functionality limited.

## External Dependencies

### CDN-Hosted Libraries

**Bootstrap Framework** (v5.3.2)
- Source: `https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css`
- Purpose: Responsive grid system, UI components, utility classes

**Bootstrap Icons** (v1.11.1)
- Source: `https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css`
- Purpose: Icon library for UI elements

**Google Fonts - Poppins**
- Source: `https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap`
- Purpose: Primary typography with multiple font weights

### Browser APIs

**Intersection Observer API**
- Used for scroll-based animation triggers
- Provides performant element visibility detection
- Fallback: None (degrades gracefully; animations simply won't trigger)

**DOM APIs**
- Standard DOM manipulation for form handling and navigation
- Event listeners for user interactions
- No polyfills required for modern browsers

### Hosting Requirements

**Deployment**: Any static file hosting service (GitHub Pages, Netlify, Vercel, traditional web hosting)
- No server-side processing required
- No database connections
- No environment variables or build configuration

**Browser Compatibility**: Modern browsers with ES6+ support
- Target: Chrome, Firefox, Safari, Edge (latest versions)
- Mobile browsers: iOS Safari, Chrome Mobile