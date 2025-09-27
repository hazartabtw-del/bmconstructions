# Overview

This is a static website for BMCONSTRUCTION, a Bulgarian construction and renovation company based in Sofia. The website serves as a business showcase featuring company services, projects, and contact information. It's built as a simple static HTML site with inline CSS styling and includes a Python development server for local testing.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Static HTML Pages**: Three main pages (index.html, about.html, projects.html) with shared styling and navigation
- **Inline CSS**: All styling is embedded directly in HTML files using CSS custom properties for consistent theming
- **Responsive Design**: Mobile-first approach with CSS Grid and Flexbox layouts, responsive breakpoints at 720px
- **Progressive Enhancement**: Core functionality works without JavaScript, with optional interactive features

## Design System
- **Color Palette**: Consistent brand colors defined in CSS custom properties (--brand: #1abc9c, --ink: #2c3e50)
- **Typography**: Montserrat font family with systematic font weights (400, 600, 700)
- **Component Library**: Reusable components like buttons, cards, hero sections, and navigation
- **Layout System**: Container-based layout with max-width constraints and responsive grids

## Interactive Features
- **Before/After Image Slider**: Custom CSS-based image comparison tool on projects page using clip-path
- **Sticky Navigation**: Position sticky header with smooth hover transitions
- **Visual Effects**: Gradient backgrounds, box shadows, and CSS filters for enhanced visual appeal

## Development Infrastructure
- **Python Development Server**: Simple HTTP server (server.py) for local development with cache-busting headers
- **Static File Structure**: Flat file organization suitable for static hosting platforms
- **SEO Optimization**: Proper meta tags, Open Graph properties, and semantic HTML structure

# External Dependencies

## Fonts
- **Google Fonts**: Montserrat font family loaded via CDN for consistent typography across devices

## Hosting Requirements
- **Static Hosting**: Compatible with any static file hosting service (GitHub Pages, Netlify, Vercel)
- **Python Runtime**: Required only for local development server (Python 3.x with built-in http.server module)

## Browser Support
- **Modern Browsers**: Utilizes CSS Grid, Flexbox, and CSS custom properties requiring modern browser support
- **Progressive Enhancement**: Core content accessible even with limited CSS support