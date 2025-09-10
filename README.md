# Bootstrap Landing Page

A modern, responsive landing page built with Bootstrap 5, HTML, CSS, and JavaScript.

## Features

- **Responsive Design** - Mobile-first approach with Bootstrap grid system
- **Modern UI** - Gradient backgrounds, smooth animations, and hover effects
- **Interactive Navigation** - Smooth scrolling between sections with active state tracking
- **Hero Section** - Eye-catching banner with call-to-action buttons
- **Services Cards** - Animated service cards with icons and descriptions
- **Contact Form** - Functional form with validation and success feedback
- **Loading Animation** - Professional loading screen on page load
- **Back-to-Top Button** - Convenient navigation helper

## Technologies Used

- HTML5
- CSS3 (Custom styles with animations)
- JavaScript (ES6+)
- Bootstrap 5.3.0
- Bootstrap Icons

## File Structure

```
basichtml1/
├── index.html          # Main HTML file
├── styles.css          # Custom CSS styles
├── script.js           # JavaScript functionality
└── README.md           # Project documentation
```

## Getting Started

### Prerequisites

- A modern web browser
- A local web server (optional, for development)

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd basichtml1
   ```

2. Open `index.html` in your web browser, or serve it using a local server:
   ```bash
   # Using Python
   python3 -m http.server 8000
   
   # Using Node.js (if you have http-server installed)
   npx http-server
   ```

3. Navigate to `http://localhost:8000` in your browser

## Sections

- **Navigation** - Fixed top navigation with smooth scrolling
- **Hero** - Welcome section with call-to-action buttons
- **About** - Information about the service/company
- **Services** - Three service cards with icons and descriptions
- **Contact** - Contact form with validation
- **Footer** - Simple footer with copyright information

## Customization

### Colors
The main color scheme uses Bootstrap's primary blue (`#007bff`) with custom gradients. You can modify colors in `styles.css`:

```css
:root {
  --primary-color: #007bff;
  --secondary-color: #6c757d;
  --gradient-start: #667eea;
  --gradient-end: #764ba2;
}
```

### Content
Update the content in `index.html` to match your needs:
- Change the navigation brand name
- Update hero section text and images
- Modify service descriptions
- Update contact information

### Styling
Custom styles are in `styles.css`. The file includes:
- Responsive breakpoints
- Animation keyframes
- Hover effects
- Custom utilities

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Demo

You can view a live demo of this landing page at: [GitHub Pages URL]

## Contact

For questions or suggestions, please open an issue in the GitHub repository.