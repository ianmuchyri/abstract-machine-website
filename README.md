# Abstract Machines Website

Modern, distinctive website for Abstract Machines built with Astro and Tailwind CSS.

## Features

- 🎨 **Custom Design**: Unique aesthetic avoiding generic AI patterns
- ⚡ **Astro Framework**: Fast, modern static site generation
- 🎭 **Tailwind CSS**: Utility-first styling with custom theme
- 🌊 **Animated Background**: Canvas-based particle network visualization
- 📱 **Responsive**: Mobile-first design that works everywhere
- ♿ **Accessible**: Semantic HTML and ARIA labels
- 🎯 **SEO Optimized**: Meta tags and structured data ready

## Tech Stack

- **Framework**: Astro 4.0
- **Styling**: Tailwind CSS 3.4
- **Fonts**: Space Grotesk (display), Manrope (body), JetBrains Mono (mono)
- **Icons**: Heroicons (via inline SVG)
- **Animations**: CSS animations + Canvas API

## Design System

### Colors
- `deep-navy`: #0a1628 (primary dark)
- `electric-cyan`: #00d9ff (accent)
- `warm-sand`: #f5efe6 (background)
- `rust`: #d76a4f (secondary accent)
- `slate-blue`: #475569 (muted)

### Typography
- **Display**: Space Grotesk (headings)
- **Body**: Manrope (paragraphs)
- **Mono**: JetBrains Mono (code)

## Project Structure

```
/
├── public/              # Static assets
├── src/
│   ├── components/      # Reusable components
│   │   ├── AnimatedBackground.astro
│   │   ├── Navigation.astro
│   │   └── Footer.astro
│   ├── layouts/         # Page layouts
│   │   └── BaseLayout.astro
│   ├── pages/          # Route pages
│   │   ├── index.astro
│   │   ├── products.astro
│   │   ├── solutions.astro
│   │   ├── services.astro
│   │   ├── projects.astro
│   │   ├── company.astro
│   │   ├── careers.astro
│   │   ├── contact.astro
│   │   └── blog.astro
│   └── styles/         # Global styles
│       └── global.css
├── astro.config.mjs    # Astro configuration
├── tailwind.config.mjs # Tailwind configuration
└── package.json
```

## Setup & Development

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

The development server runs at `http://localhost:4321`

## Pages

- **Home** (`/`): Hero, stats, product grid, trusted by section
- **Products** (`/products`): Complete product catalog (software + hardware)
- **Solutions** (`/solutions`): Industry use cases and case studies
- **Services** (`/services`): Professional services offerings
- **Projects** (`/projects`): Research projects and collaborations
- **Company** (`/company`): About, mission, team, timeline
- **Careers** (`/careers`): Job openings and benefits
- **Contact** (`/contact`): Contact form and information
- **Blog** (`/blog`): Technical articles and insights

## Customization

### Update Colors
Edit `tailwind.config.mjs`:
```js
colors: {
  'deep-navy': '#0a1628',
  'electric-cyan': '#00d9ff',
  // Add your colors
}
```

### Update Content
Each page in `src/pages/` contains its own content. Update the data objects and text directly in the Astro files.

### Modify Animations
- Background animation: `src/components/AnimatedBackground.astro`
- CSS animations: `src/styles/global.css` and inline styles

## Deployment

This is a static site that can be deployed to:
- Vercel
- Netlify
- Cloudflare Pages
- GitHub Pages
- Any static hosting

```bash
# Build static site
npm run build

# Output in dist/ directory
```

## Browser Support

- Chrome/Edge (last 2 versions)
- Firefox (last 2 versions)
- Safari (last 2 versions)
- Mobile browsers

## Performance

- Minimal JavaScript (only for animations and interactivity)
- Optimized images and assets
- CSS-first animations where possible
- Lazy loading for images

## Accessibility

- Semantic HTML5
- ARIA labels where needed
- Keyboard navigation support
- Focus indicators
- Color contrast compliance

## License

Copyright © 2025 Abstract Machines. All rights reserved.

## Contact

- Email: info@absmach.eu
- Website: https://absmach.eu
- GitHub: https://github.com/absmach
