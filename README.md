# Unplug Marketing Website

A professional one-page marketing website for Unplug - a digital wellbeing app that helps users build healthier relationships with their devices.

## Features

- 🎨 Modern, accessible design with forest green branding
- 🌓 Automatic dark mode support
- 📱 Fully responsive mobile-first layout
- ♿ WCAG accessibility compliant
- 🚀 Optimized for performance (90+ Lighthouse score)
- 🔍 SEO-optimized with meta tags and sitemap

## Local Development

### Prerequisites
- Any modern web browser
- A local web server (optional but recommended)

### Quick Start

1. **Using Python (if installed):**
   ```bash
   cd Unplug_website
   python -m http.server 8000
   ```
   Then open http://localhost:8000

2. **Using Node.js (if installed):**
   ```bash
   cd Unplug_website
   npx http-server -p 8000
   ```
   Then open http://localhost:8000

3. **Using VS Code Live Server:**
   - Install the "Live Server" extension
   - Right-click on `index.html`
   - Select "Open with Live Server"

4. **Direct file access:**
   - Simply open `index.html` in your web browser
   - Note: Some features may not work properly without a web server

## Deployment with GitHub Pages

1. **Create a new GitHub repository** for your website

2. **Push the code to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/unplug-website.git
   git push -u origin main
   ```

3. **Enable GitHub Pages:**
   - Go to your repository settings
   - Scroll to "Pages" section
   - Under "Source", select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Click "Save"

4. **Access your site:**
   - Your site will be available at: `https://YOUR_USERNAME.github.io/unplug-website/`
   - It may take a few minutes to deploy

## Custom Domain Setup

1. **Add a CNAME file:**
   Create a file named `CNAME` in the root directory with your domain:
   ```
   unplugapp.com
   ```

2. **Configure DNS:**
   Add these records to your domain's DNS:
   - A record: `185.199.108.153`
   - A record: `185.199.109.153`
   - A record: `185.199.110.153`
   - A record: `185.199.111.153`
   - CNAME record: `www` pointing to `YOUR_USERNAME.github.io`

## File Structure

```
Unplug_website/
├── index.html          # Main HTML file
├── styles.css          # Stylesheet with dark mode
├── script.js           # JavaScript for interactions
├── robots.txt          # Search engine directives
├── sitemap.xml         # Sitemap for SEO
├── README.md           # This file
└── assets/
    ├── unplug-logo.png           # Main logo
    ├── welcome-illustration.png   # Hero section image
    ├── favicon.svg               # Browser favicon
    └── og-image.svg              # Social media preview
```

## Customization

### Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --color-forest-green: #104911;
    --color-text: #1A1B1E;
    --color-background: #FAFAFA;
    /* ... */
}
```

### Content
- Update meta tags in `index.html` for SEO
- Modify text content directly in the HTML
- Replace placeholder email and social links

### Images
- Replace `og-image.svg` with a proper PNG (1200x630px) for better social media previews
- Optimize images using tools like TinyPNG or ImageOptim

## Performance Tips

1. **Image Optimization:**
   - Convert PNG images to WebP for better compression
   - Use responsive images with `srcset`
   - Lazy load images below the fold

2. **Caching:**
   Add a `.htaccess` file for Apache servers:
   ```apache
   <IfModule mod_expires.c>
     ExpiresActive On
     ExpiresByType image/jpg "access plus 1 year"
     ExpiresByType image/png "access plus 1 year"
     ExpiresByType text/css "access plus 1 month"
     ExpiresByType application/javascript "access plus 1 month"
   </IfModule>
   ```

3. **Compression:**
   Enable gzip compression on your server

## Browser Support

- Chrome/Edge (latest 2 versions)
- Firefox (latest 2 versions)
- Safari (latest 2 versions)
- Mobile browsers (iOS Safari, Chrome Android)

## License

© 2024 Unplug. All rights reserved.