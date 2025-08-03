# Product Gallery with Theme Toggle

A beautiful, responsive product gallery featuring 3 product cards with hover effects, dark/light theme toggle, and smooth fade-in animations.

## Features

### 🎨 **Theme Toggle**
- Smooth transition between light and dark themes
- Theme preference saved in localStorage
- Animated toggle button with sun/moon icons

### 🎭 **Hover Effects**
- Card elevation and scale transform on hover
- Image zoom effect
- Overlay with "View Details" button
- Smooth transitions using CSS cubic-bezier easing

### ✨ **Animations**
- Staggered fade-in animations for product cards
- Ripple effect on button clicks
- Smooth hover transitions
- Loading states for "Add to Cart" buttons

### 📱 **Responsive Design**
- Mobile-first approach
- Grid layout that adapts to screen size
- Touch-friendly interactions
- Optimized for all device sizes

### 🎯 **Interactive Elements**
- Add to Cart functionality with loading states
- View Details buttons with notifications
- Keyboard navigation support (Escape key)
- Touch gesture support for mobile devices

## Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS variables, Grid, Flexbox
- **JavaScript (ES6+)** - Interactive functionality and animations
- **Font Awesome** - Icons for theme toggle
- **Google Fonts** - Inter font family for modern typography

## File Structure

```
product-gallery/
├── index.html          # Main HTML structure
├── styles.css          # All styling and animations
├── script.js           # JavaScript functionality
└── README.md           # Project documentation
```

## Getting Started

1. Clone or download the project files
2. Open `index.html` in your web browser
3. Enjoy the interactive product gallery!

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Customization

### Adding More Products
To add more product cards, simply duplicate the product card structure in `index.html`:

```html
<div class="product-card fade-in">
    <div class="card-image">
        <img src="your-image-url" alt="Product Name">
        <div class="card-overlay">
            <button class="view-details">View Details</button>
        </div>
    </div>
    <div class="card-content">
        <h3 class="product-title">Product Name</h3>
        <p class="product-description">Product description</p>
        <div class="product-price">$99.99</div>
        <button class="add-to-cart">Add to Cart</button>
    </div>
</div>
```

### Customizing Colors
Modify the CSS variables in `styles.css` to change the color scheme:

```css
:root {
    --accent-color: #your-color;
    --success-color: #your-success-color;
    /* ... other variables */
}
```

### Adding Real Images
Replace the placeholder Unsplash URLs with your own product images:

```html
<img src="path/to/your/product-image.jpg" alt="Product Name">
```

## Performance Features

- **Optimized animations** using `transform` and `opacity`
- **Debounced and throttled** event handlers
- **Intersection Observer** for scroll-based animations
- **RequestAnimationFrame** for smooth scrolling
- **CSS containment** for better rendering performance

## Accessibility

- Semantic HTML structure
- Keyboard navigation support
- Proper ARIA labels and roles
- High contrast color schemes
- Focus indicators for interactive elements

## License

This project is open source and available under the [MIT License](LICENSE).

---

**Enjoy exploring the product gallery!** 🚀
