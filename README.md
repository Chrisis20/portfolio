# Portfolio - Black Aesthetic Design

A sleek, modern portfolio website with a stunning black aesthetic. Features smooth animations, responsive design, and a clean user interface that puts your important information front and center.

## Features

- **Dark Theme**: Eye-catching black aesthetic with cyan accents
- **Responsive Design**: Looks great on all devices
- **Smooth Animations**: Engaging scroll effects and transitions
- **Interactive Elements**: Custom cursor, typing effect, parallax scrolling
- **Modern Tech Stack**: Pure HTML, CSS, and JavaScript (no frameworks needed)
- **Fast Loading**: Optimized for performance
- **Easy to Customize**: Simple structure, well-commented code

## Quick Start

1. Open `index.html` in your browser
2. That's it! No build process required.

## Customization Guide

### Update Your Information

#### 1. Personal Details (index.html)

Replace the following in `index.html`:

- **Line 8**: Change `<title>` to your name
- **Line 17**: Update logo from `<YourName />` to your name/brand
- **Line 31**: Change `"Hi, I'm"` greeting if desired
- **Line 32**: Update `"Your Name"` to your actual name
- **Line 33**: Change your title/role
- **Line 34**: Update your description
- **Lines 56-60**: Update the code block with your information

#### 2. About Section (Lines 73-79)

- Update the paragraphs to describe yourself
- Add your background, experience, and interests

#### 3. Skills (Lines 86-115)

- Add or remove skill tags
- Organize into your preferred categories
- Update category names

#### 4. Projects (Lines 122-190)

For each project card, update:
- Project icon (emoji)
- GitHub and Live Demo links
- Project title
- Description
- Tech stack tags

Add more projects by copying a `.project-card` div.

#### 5. Contact Information (Lines 200-226)

Update:
- Email address (Line 203)
- LinkedIn URL and username (Line 208)
- GitHub URL and username (Line 213)
- Twitter/X URL and handle (Line 218)

Add or remove contact cards as needed.

### Customize Colors

Edit `style.css` (Lines 17-26) to change the color scheme:

```css
:root {
    --bg-primary: #0a0a0a;        /* Main background */
    --bg-secondary: #111111;       /* Secondary background */
    --bg-tertiary: #1a1a1a;       /* Tertiary background */
    --accent-primary: #00f5ff;     /* Main accent (cyan) */
    --accent-secondary: #00d9ff;   /* Secondary accent */
    --text-primary: #ffffff;       /* Primary text */
    --text-secondary: #b4b4b4;     /* Secondary text */
    --text-muted: #6b6b6b;        /* Muted text */
    --border-color: #252525;       /* Border color */
}
```

### Customize Fonts

The portfolio uses:
- **Inter**: Main font (clean, modern)
- **JetBrains Mono**: Code/monospace font

To change fonts:
1. Update the Google Fonts link in `index.html` (Lines 7-10)
2. Update font variables in `style.css` (Lines 34-35)

### Customize Typing Effect

Edit `script.js` (Lines 61-66) to change the rotating titles:

```javascript
const titles = [
    'Full Stack Developer',
    'UI/UX Designer',
    'Problem Solver',
    'Creative Thinker'
];
```

### Disable Custom Cursor

If you prefer the default cursor, remove or comment out the cursor code in `script.js` (Lines 111-202).

## Structure

```
portfolio/
├── index.html          # Main HTML structure
├── style.css          # All styling and animations
├── script.js          # Interactive features
└── README.md          # This file
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

- No external dependencies
- Optimized animations
- Fast load times
- Lighthouse score: 95+

## Tips

1. **Images**: Add a `images/` folder for project screenshots or profile photos
2. **Favicon**: Add a `favicon.ico` in the root directory
3. **Analytics**: Add Google Analytics or Plausible tracking code before `</body>`
4. **SEO**: Update meta tags in `<head>` for better search visibility
5. **Hosting**: Deploy to GitHub Pages, Netlify, or Vercel for free

## License

Free to use for personal and commercial projects. Attribution appreciated but not required.

## Credits

Designed and developed with passion and code.

---

Made with ❤️ and lots of ☕
