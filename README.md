# Hope Foundation - NGO Website

A modern, responsive website for a non-profit organization built with HTML5, CSS3, Bootstrap 5, and JavaScript.

## Features

### 🏠 Home Page
- **Hero Section**: Eye-catching banner with call-to-action buttons
- **Mission Overview**: Three key focus areas (Education, Healthcare, Housing)
- **Statistics**: Impact numbers displayed prominently
- **Responsive Design**: Optimized for all device sizes

### 👥 About Us Section
- **Organization Story**: Detailed information about Hope Foundation
- **Key Features**: Transparent operations, community focus, sustainable impact
- **Visual Elements**: Professional imagery and modern layout
- **Call-to-Action**: Direct links to volunteer and donation pages

### 📝 Volunteer Form
- **Comprehensive Form**: Collects all necessary volunteer information
- **Real-time Validation**: Instant feedback on form fields
- **Interest Areas**: Multiple checkbox options for volunteer preferences
- **Responsive Design**: Mobile-optimized form layout
- **Success Feedback**: Confirmation message after submission

## Technologies Used

- **HTML5**: Semantic markup and accessibility features
- **CSS3**: Modern styling with custom properties and animations
- **Bootstrap 5**: Responsive grid system and components
- **JavaScript**: Form validation and interactive features
- **Font Awesome**: Professional icons throughout the site

## File Structure

```
BastiKiPathshala/
├── index.html          # Main HTML file
├── styles.css          # Custom CSS styles
├── script.js           # JavaScript functionality
└── README.md           # Project documentation
```

## Responsive Design

The website is fully responsive and optimized for:
- **Desktop**: Full-featured layout with all elements
- **Tablet**: Adapted layout with touch-friendly interactions
- **Mobile**: Streamlined design with collapsible navigation

### Breakpoints
- Large screens (≥1200px): Full desktop layout
- Medium screens (768px-1199px): Tablet-optimized layout
- Small screens (<768px): Mobile-first design

## Key Features

### 🎨 Modern Design
- Clean, professional appearance
- Consistent color scheme and typography
- Smooth animations and transitions
- High-contrast accessibility support

### 📱 Mobile Optimization
- Touch-friendly interface
- Optimized form inputs for mobile devices
- Collapsible navigation menu
- Fast loading on mobile networks

### ♿ Accessibility
- Semantic HTML structure
- ARIA labels and roles
- Keyboard navigation support
- Screen reader compatibility
- High contrast mode support

### 🚀 Performance
- Optimized images and assets
- Minimal external dependencies
- Efficient CSS and JavaScript
- Fast loading times

## Form Validation

The volunteer form includes comprehensive validation:
- **Required Fields**: First name, last name, email, age, interests, availability, motivation
- **Email Validation**: Proper email format checking
- **Phone Validation**: International phone number format
- **Interest Selection**: At least one area must be selected
- **Real-time Feedback**: Instant validation as users type

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Setup Instructions

1. **Download Files**: Ensure all files are in the same directory
2. **Open in Browser**: Double-click `index.html` or open with any web browser
3. **Local Server** (Optional): For best experience, serve from a local web server

### Using a Local Server

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (with http-server)
npx http-server

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## Customization

### Colors
Edit the CSS custom properties in `styles.css`:
```css
:root {
    --primary-color: #0d6efd;
    --secondary-color: #6c757d;
    --success-color: #198754;
    --warning-color: #ffc107;
}
```

### Content
- Update organization name and details in `index.html`
- Modify form fields in the volunteer section
- Replace placeholder images with actual organization photos
- Update contact information in the footer

### Styling
- Modify `styles.css` for custom styling
- Add new sections by following the existing HTML structure
- Extend JavaScript functionality in `script.js`

## Future Enhancements

- **Backend Integration**: Connect form to actual database/email service
- **Content Management**: Add CMS for easy content updates
- **Multi-language Support**: Internationalization features
- **Progressive Web App**: Add service worker for offline functionality
- **Payment Integration**: Online donation processing
- **Blog Section**: News and updates from the organization

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test across different devices and browsers
5. Submit a pull request

## License

This project is open source and available under the [MIT License](LICENSE).

## Contact

For questions or support regarding this website template:
- Email: developer@example.com
- GitHub: [Your GitHub Profile]

---

**Hope Foundation** - Making a difference in communities worldwide through education, healthcare, and sustainable development programs.
