# Elite Roofing Solutions - Professional Roofing Website

A modern, responsive website for a roofing company built with HTML5, CSS3, and JavaScript.

## Features

### Design & Layout
- **Modern, Professional Design** - Clean, trust-building aesthetic with blue color scheme
- **Fully Responsive** - Mobile-first design that works on all devices
- **Smooth Animations** - Fade-in effects, hover transitions, and smooth scrolling
- **Accessible** - WCAG compliant with semantic HTML and proper ARIA labels

### Sections

1. **Hero Section**
   - Eye-catching gradient background
   - Clear call-to-action buttons
   - Key features highlighted (Licensed, Experience, Warranty)
   - Phone number with click-to-call functionality

2. **Services Section**
   - 6 comprehensive service offerings
   - Icon-based cards with hover effects
   - Roof Installation, Repair, Inspection, Maintenance, Emergency, and Gutter Services

3. **About Section**
   - Company overview and value proposition
   - Key statistics (5000+ projects, 25+ years, 100% satisfaction)
   - Certifications and why choose us

4. **Gallery Section**
   - Portfolio showcase with 6 project examples
   - Hover overlays with project details
   - Ready for real images (currently using placeholders)

5. **Testimonials Section**
   - 3 customer reviews with star ratings
   - Avatar displays and customer details

6. **Contact Section**
   - Full contact information with icons
   - Working contact form with validation
   - Real-time field validation
   - Phone formatting
   - Success notifications

7. **Footer**
   - Quick links and service navigation
   - Contact details
   - Professional layout

### Interactive Features

- **Mobile Menu** - Responsive hamburger menu for mobile devices
- **Sticky Navigation** - Fixed navbar with scroll effects
- **Smooth Scrolling** - Smooth anchor link navigation
- **Form Validation** - Real-time validation with error messages
- **Phone Formatting** - Automatic phone number formatting
- **Scroll Animations** - Fade-in effects as elements come into view
- **Active Navigation** - Highlights current section in navbar

## Files

```
roofing-company/
├── index.html         # Main HTML structure
├── styles.css         # All styling and responsive design
├── script.js          # Interactive functionality
├── README.md          # This file
├── IMAGES-GUIDE.md    # Guide for managing images
└── images/            # Directory for your images
```

## How to Use

1. **Open the Website**
   - Simply open `index.html` in any modern web browser
   - No build process or dependencies required

2. **Customize Content**
   - Edit `index.html` to update text, contact info, and services
   - Update phone numbers, email, and address

3. **Customize Images**
   - Currently using high-quality stock photos from Unsplash
   - See `IMAGES-GUIDE.md` for detailed instructions on replacing images
   - Add your own project photos to the `images/` folder
   - Update image sources in `index.html`

4. **Customize Styling**
   - Modify CSS variables in `styles.css` for colors and spacing
   - Color scheme uses CSS custom properties for easy theming

## Customization Guide

### Colors
Edit CSS variables in `styles.css`:
```css
--primary-color: #1e40af;      /* Main brand color */
--secondary-color: #dc2626;     /* Accent color */
--accent-color: #f59e0b;        /* Highlights */
```

### Contact Information
Update in `index.html`:
- Phone: Search for `(555) 123-4567`
- Email: Search for `info@eliteroofing.com`
- Address: Search for `123 Main Street`

### Services
Modify the services section to add/remove/edit services

### Form Handling
Currently, the form shows a success message. To send actual emails:
- Connect to a backend service (PHP, Node.js, etc.)
- Use a service like Formspree, EmailJS, or similar
- Update the form submission handler in `script.js`

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Accessibility Features

- Semantic HTML5 elements
- ARIA labels on interactive elements
- Keyboard navigation support
- Color contrast meets WCAG standards
- Responsive text sizing
- Focus indicators on form fields

## Performance

- Lightweight (no external dependencies)
- Fast loading times
- Optimized CSS and JavaScript
- Lazy loading support for images
- Mobile-optimized

## Next Steps (Optional Enhancements)

1. **Add Real Images** - Replace placeholders with professional photos
2. **Backend Integration** - Connect form to email service
3. **Google Maps** - Add location map
4. **Image Gallery Lightbox** - Click to enlarge gallery images
5. **Blog Section** - Add roofing tips and news
6. **Live Chat** - Integrate customer support chat
7. **Analytics** - Add Google Analytics tracking
8. **SEO Optimization** - Add meta tags and structured data

## License

Free to use and modify for your roofing business.

---

**Built with care for Elite Roofing Solutions**
Professional, modern, and ready to convert visitors into customers.
