# Roblox Developer Portfolio - Purple Edition

A sleek, single-page portfolio for Roblox Studio developers with a stunning purple aesthetic. Everything fits on one screen for maximum impact - no scrolling needed on desktop!

## Features

- **Purple Theme**: Eye-catching purple glows and accents
- **Single Page Design**: Everything visible at once (desktop)
- **Two-Column Layout**: Profile on left, skills & projects on right
- **Smooth Animations**: Fade-ins, hover effects, custom cursor
- **Roblox Focused**: Tailored for game developers
- **Easy to Read**: Clean typography and organized sections
- **Fully Responsive**: Adapts beautifully to all screen sizes

## Quick Start

1. Open `index.html` in your browser
2. Customize your information
3. That's it! No build process required.

## Customization Guide

### Update Your Information

#### 1. Personal Details (index.html)

**Lines 21-23**: Update your name and tagline
```html
<h1 class="name">Your Name</h1>
<h2 class="role">Roblox Studio Developer</h2>
<p class="tagline">Building immersive experiences in the metaverse</p>
```

**Lines 26-37**: Update your stats
```html
<div class="stat-value">50+</div>
<div class="stat-label">Games Created</div>
```

#### 2. About Section (Line 48)

Update the paragraph to describe your Roblox development experience.

#### 3. Contact Links (Lines 54-69)

Update all contact links:
- Roblox profile URL (replace `YOUR_ID`)
- Discord server invite
- Email address
- Twitter/X handle

#### 4. Skills (Lines 80-109)

Customize your skills in three categories:
- **Scripting**: Luau, OOP, Module Scripts, etc.
- **Game Development**: Combat Systems, AI, Animations, etc.
- **UI/UX & Design**: UI Design, 3D Modeling, etc.

Add or remove skill tags as needed.

#### 5. Projects (Lines 117-171)

For each project card, update:
- Icon emoji (Line 119)
- Visit count (Line 120)
- Project title (Line 122)
- Description (Line 123)
- Tech tags (Lines 125-127)

Copy a `.project-card` div to add more projects.

### Customize Colors

Edit the CSS variables in `style.css` (Lines 12-22):

```css
:root {
    --bg-primary: #0a0a0a;        /* Main background */
    --bg-secondary: #121212;       /* Card backgrounds */
    --bg-tertiary: #1a1a1a;       /* Darker elements */
    --accent-primary: #a855f7;     /* Purple accent */
    --accent-secondary: #c084fc;   /* Light purple */
    --accent-glow: #9333ea;        /* Glow effect */
    --text-primary: #ffffff;       /* Main text */
    --text-secondary: #b4b4b4;     /* Secondary text */
    --text-muted: #737373;        /* Muted text */
    --border-color: #262626;       /* Borders */
}
```

Try different purple shades:
- Deep Purple: `#7c3aed`, `#8b5cf6`, `#6d28d9`
- Pink Purple: `#d946ef`, `#e879f9`, `#c026d3`
- Blue Purple: `#6366f1`, `#8b5cf6`, `#4f46e5`

### Customize Layout

**Change left panel width** (style.css, Line 61):
```css
grid-template-columns: 400px 1fr; /* Change 400px to your preference */
```

**Adjust spacing** (style.css, Lines 24-28):
```css
--spacing-xs: 0.375rem;
--spacing-sm: 0.75rem;
--spacing-md: 1rem;
--spacing-lg: 1.5rem;
```

### Disable Custom Cursor

If you prefer the default cursor, remove or comment out the cursor code in `script.js` (Lines 1-54).

## Structure

```
portfolio/
├── index.html     # Main HTML - Two-column layout
├── style.css      # Purple theme styling
├── script.js      # Animations & interactions
└── README.md      # This file
```

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)

## Tips for Roblox Developers

1. **Add Screenshots**: Create an `images/` folder and add game screenshots
2. **Link Your Games**: Replace `#` in project links with actual Roblox game URLs
3. **Showcase Stats**: Update visit counts from your game analytics
4. **Portfolio URL**: Link to your DevForum profile or creator page
5. **Discord**: Add your development Discord server invite

## Hosting

Deploy for free on:
- **GitHub Pages**: Perfect for portfolios
- **Netlify**: Drag & drop deployment
- **Vercel**: One-click deploy
- **Cloudflare Pages**: Fast global CDN

## Performance

- No frameworks or dependencies
- Optimized animations
- Fast load times (~50KB total)
- Lighthouse score: 95+

## Responsive Design

- **Desktop (1200px+)**: Two-column layout, no scroll
- **Tablet (768px-1200px)**: Adjusted column sizes
- **Mobile (<768px)**: Single column, scrollable

## License

Free to use for personal and commercial projects.

## Credits

Built with passion for the Roblox developer community.

---

Made with 💜 and lots of Luau
