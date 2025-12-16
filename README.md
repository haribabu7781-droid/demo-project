# Mini Constructions Landing Page

A modern, responsive landing page for Mini Constructions, a professional construction company specializing in residential and commercial building projects.

## Features

- **Modern Design**: Clean, professional design with gradient backgrounds and smooth animations
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Interactive Elements**:
  - Mobile-friendly navigation menu
  - Smooth scrolling navigation
  - Active section highlighting
  - Contact form with validation
  - Scroll-to-top button
- **Service Showcase**: Six main service categories with icons
- **Company Information**: About section with statistics
- **Contact Form**: Functional contact form with validation
- **Social Media Integration**: Footer with social media links

## File Structure

```
mini-constructions/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and responsive design
├── script.js           # JavaScript for interactivity
└── README.md           # This file
```

## Services Included

1. **Residential Construction** - Custom home building and renovations
2. **Commercial Construction** - Office buildings and retail spaces
3. **Renovation & Remodeling** - Space transformation services
4. **Project Management** - End-to-end project coordination
5. **Architectural Design** - Creative planning and design
6. **Safety Compliance** - Safety protocols and building codes

## Customization

### Colors
The color scheme uses:
- **Primary**: Orange (#ff6b35) for accents and buttons
- **Secondary**: Blue gradient (#667eea to #764ba2) for hero section
- **Text**: Dark gray (#2c3e50) for headings, light gray (#666) for body text

### Content
Update the following sections in `index.html`:
- Company name and tagline in the hero section
- Service descriptions in the services section
- Company information and statistics in the about section
- Contact details in the contact and footer sections

### Images
The current design uses Font Awesome icons and placeholder backgrounds. To add real images:

1. Replace the `.hero-placeholder` and `.about-placeholder` divs with actual images
2. Add image files to the project directory
3. Update the HTML to use `<img>` tags instead of placeholder divs

Example:
```html
<!-- Replace this: -->
<div class="hero-placeholder">
    <i class="fas fa-building"></i>
    <p>Construction Site</p>
</div>

<!-- With this: -->
<img src="construction-site.jpg" alt="Construction Site" class="hero-image">
```

### Contact Form
The contact form currently shows a success message. To integrate with a backend:

1. Update the form submission handler in `script.js`
2. Replace the mock submission with an actual API call
3. Add proper error handling for network requests

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Dependencies

- **Google Fonts**: Inter font family
- **Font Awesome**: Icons (loaded via CDN)
- No JavaScript frameworks required - pure vanilla JavaScript

## Development

To run the project locally:

1. Clone or download the files
2. Open `index.html` in a web browser
3. No build process required

## License

This project is created for educational and commercial use. Feel free to modify and use as needed.

## Contact

For customization requests or questions about this landing page, please reach out to your development team.
