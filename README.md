# AIptimum - AI Company Website

Modern, futuristic AI company promotional website built with HTML5, CSS3 (Tailwind CSS), and Vanilla JavaScript.

## Features
- 🚀 **High Performance**: Pure static site with minimal dependencies.
- 📱 **Fully Responsive**: Optimized for Desktop, Tablet, and Mobile.
- 🎨 **Modern Design**: Dark theme with glassmorphism and tech-forward aesthetics.
- 🎬 **Smooth Animations**: Scroll reveal effects and interactive hero background.
- 🔍 **SEO Optimized**: Meta tags, OpenGraph, robots.txt, and sitemap.xml included.

## Project Structure
```
ai-company-site/
├── index.html       # Home Page
├── about.html       # Company Information
├── solutions.html   # AI Solutions Details
├── contact.html     # Contact Form & Info
├── src/
│   ├── main.js      # Core Logic & Animations
│   └── index.css    # Tailwind Styles & Theme
└── vite.config.ts   # Build Configuration
```

## GitHub Pages Deployment

To deploy this site to GitHub Pages:

1. **Create a GitHub Repository**: Create a new repository on GitHub.
2. **Push Code**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin <your-repo-url>
   git push -u origin main
   ```
3. **Configure GitHub Pages**:
   - Go to **Settings** > **Pages**.
   - Under **Build and deployment**, select **GitHub Actions** as the source.
   - Use the "Static HTML" or "Vite" workflow template.
4. **Build & Deploy**:
   - If using Vite (recommended for Tailwind v4), ensure the build command is `npm run build`.
   - The deployment directory should be `dist/`.

## Development
To run the project locally:
```bash
npm install
npm run dev
```

## License
MIT
