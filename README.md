# Mobile-wallpaper-selector

# Mobile Wallpaper Selector

A clean and minimal web application that allows users to browse wallpapers by category, preview them, and set them as active wallpapers. The app focuses on strong visuals, smooth navigation, and a seamless browsing-to-activation experience.

## Features

### 🎨 Core Pages
- **Home Page (Before Selection)** - Wallpaper categories with preview thumbnails
- **Dynamic Category Page** - Wallpapers in grid/list view with filtering options
- **Single Wallpaper View** - Full-screen preview with category tag and actions
- **Setup Page** - Options for activating, deactivating, and auto-rotation
- **Home Page (After Selection)** - Shows active wallpaper with browsing options
- **Favourites Page** - Save and manage preferred wallpapers
- **Settings/Profile Page** - Customization options and user preferences

### ✨ Key Features
- **Responsive Design** - Optimized for mobile devices with touch-friendly interface
- **Category Browsing** - 8 different wallpaper categories (Nature, Abstract, Space, Minimal, Dark, Colorful, Vintage, Modern)
- **Grid/List View** - Toggle between different viewing modes
- **Favourites System** - Save and manage favorite wallpapers
- **Settings Management** - Customize app preferences and wallpaper quality
- **Smooth Navigation** - Intuitive bottom navigation and page transitions
- **Local Storage** - Persist user preferences and favorites

## Design System

### Typography
- **Font Family**: Inter (with system font fallbacks)
- **Font Weights**: 300, 400, 500, 600, 700
- **Hierarchy**: Clear typographic scale from 10px to 32px

### Color Palette
- **Primary**: #6366F1 (Indigo)
- **Neutrals**: Comprehensive gray scale from #F9FAFB to #111827
- **Accents**: Success, Warning, Error, and Info colors
- **Backgrounds**: Clean white and light gray backgrounds

### UI Components
- **Buttons**: Primary, Secondary, and Ghost button styles
- **Cards**: Rounded corners with subtle shadows
- **Navigation**: Fixed bottom navigation with active states
- **Forms**: Clean input fields and selection controls

## Technical Implementation

### Technologies Used
- **HTML5** - Semantic markup structure
- **CSS3** - Modern styling with Flexbox and Grid
- **Vanilla JavaScript** - No external dependencies
- **Font Awesome** - Icon library for consistent iconography
- **Google Fonts** - Inter font family

### Architecture
- **Class-based JavaScript** - Organized code structure
- **Local Storage** - Data persistence for settings and favorites
- **Event-driven** - Responsive user interactions
- **Mobile-first** - Responsive design approach

### File Structure
```
├── index.html          # Main HTML structure
├── styles.css          # Complete CSS styling
├── script.js           # JavaScript functionality
├── style-guide.md      # Design system documentation
├── wireframes.md       # High-fidelity wireframes
└── README.md           # Project documentation
```

## Usage

1. **Open** `index.html` in a web browser
2. **Browse** wallpaper categories on the home page
3. **Select** a category to view available wallpapers
4. **Preview** wallpapers in grid or list view
5. **Tap** a wallpaper to view full-screen preview
6. **Set** as wallpaper or add to favorites
7. **Manage** settings and preferences

## Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## Performance

- **Lightweight** - No external JavaScript frameworks
- **Fast Loading** - Optimized CSS and minimal dependencies
- **Smooth Animations** - CSS transitions and transforms
- **Responsive** - Efficient mobile-first design

## Accessibility

- **Keyboard Navigation** - Full keyboard support
- **Screen Reader** - Semantic HTML structure
- **Touch Targets** - Minimum 44px touch targets
- **Color Contrast** - WCAG compliant color ratios
- **Focus States** - Clear focus indicators

## Future Enhancements

- **Real Wallpaper API** - Integration with wallpaper services
- **User Accounts** - Cloud sync and user profiles
- **Advanced Filters** - Color, resolution, and style filters
- **Social Features** - Share and rate wallpapers
- **PWA Support** - Offline functionality and app installation

## License

This project is created for educational purposes as part of the HNG Internship Stage 1 UI/UX task.
