# RegWorld Infocore Website

A professional, multi-page static website for RegWorld Infocore Pvt. Ltd. - A life sciences regulatory and market intelligence company.

## 📁 Project Structure

```
regworld-website/
├── index.html              # Home page
├── about.html              # About Us page
├── leadership.html         # Leadership & Advisory Board
├── contact.html            # Contact page with form
├── careers.html            # Careers page with job listings
├── regulatory.html         # Regulatory Compliance service page
├── market-research.html    # Market Research service page
├── database.html           # MoleInsights Database page
├── manufacturing.html      # Third Party Manufacturing page
├── css/
│   └── style.css          # Main stylesheet
├── js/
│   └── main.js            # JavaScript for interactivity
├── images/
│   └── logo.png           # Company logo
└── README.md              # This file
```

## 🎨 Design Features

- **Distinctive Aesthetic**: Professional pharmaceutical/scientific design with custom color scheme
- **Typography**: DM Serif Display for headings, Work Sans for body text
- **Responsive Design**: Fully mobile-responsive with breakpoints at 1024px, 768px, and 480px
- **Animations**: Smooth scroll animations, hover effects, and transitions
- **Accessibility**: Semantic HTML, proper ARIA labels, keyboard navigation support

## 🚀 Features

### Navigation
- Fixed navigation bar with scroll effect
- Dropdown menu for services
- Mobile-friendly hamburger menu
- Smooth scroll to sections

### Pages
1. **Home**: Hero section, services overview, features, global presence
2. **About**: Company introduction, vision, mission, what we do
3. **Leadership**: Detailed profiles of management team and advisory board
4. **Services**:
   - Regulatory Compliance
   - Market Research
   - MoleInsights Database
   - Third Party Manufacturing
5. **Careers**: Job listings with application links
6. **Contact**: Contact form and office information

### Interactive Elements
- Animated service cards
- Scroll-triggered animations
- Mobile menu toggle
- Form validation
- Counter animations for statistics
- Parallax effects

## 💻 Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Custom properties (variables), Flexbox, Grid, animations
- **JavaScript**: Vanilla JS for all interactions
- **Google Fonts**: DM Serif Display & Work Sans

## 🎯 Color Scheme

- Primary: #0ea5e9 (Sky Blue)
- Secondary: #10b981 (Emerald)
- Accent: #8b5cf6 (Purple)
- Accent Orange: #f59e0b
- Dark: #0f172a
- Light: #f1f5f9

## 📱 Responsive Breakpoints

- Desktop: > 1024px
- Tablet: 768px - 1024px
- Mobile: < 768px
- Small Mobile: < 480px

## 🔧 Setup Instructions

1. **No Build Process Required**: This is a static website with no dependencies

2. **To Run Locally**:
   - Simply open `index.html` in any modern web browser
   - Or use a local server:
     ```bash
     # Python 3
     python -m http.server 8000
     
     # Python 2
     python -m SimpleHTTPServer 8000
     
     # Node.js
     npx http-server
     ```

3. **To Deploy**:
   - Upload all files to your web hosting service
   - Ensure file permissions are correct
   - Point your domain to the hosting server

## 📧 Contact Form

The contact form includes:
- Client-side validation
- Required fields: Name, Email, Message
- Optional fields: Phone, Country
- Currently configured for email submission (needs backend integration)

**To Enable Form Submission**:
Replace the form handling in `js/main.js` with your backend endpoint or email service integration.

## 🖼️ Images

The logo is located in `images/logo.png`. To add more images:
1. Place images in the `images/` folder
2. Reference them using relative paths: `images/filename.ext`

## 🎨 Customization

### Colors
Edit CSS variables in `css/style.css`:
```css
:root {
    --primary-color: #0ea5e9;
    --secondary-color: #10b981;
    /* ... other colors */
}
```

### Fonts
Change fonts by updating the Google Fonts link in HTML headers and CSS font-family properties.

### Content
Edit HTML files directly to update:
- Company information
- Services descriptions
- Team profiles
- Contact details

## 📄 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Opera (latest)

## 🔒 Security Notes

- Form submissions should be handled server-side
- Implement CAPTCHA for production contact forms
- Use HTTPS in production
- Sanitize all user inputs on the backend

## 📝 License

© 2026 RegWorld Infocore Pvt. Ltd. All rights reserved.

## 👥 Credits

Website developed for RegWorld Infocore Pvt. Ltd.
Design & Development: Custom built

## 🐛 Known Issues

None currently. For bug reports or feature requests, contact the development team.

## 🔄 Version History

- v1.0 (February 2026): Initial release
  - Complete multi-page website
  - Responsive design
  - All service pages
  - Contact form
  - Career listings

---

For questions or support, please contact:
- Email: info@regworldinfocore.com
- Phone: +91-7983281920
