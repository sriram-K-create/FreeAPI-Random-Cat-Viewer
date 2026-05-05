# Persian Cat Viewer Application

An interactive and visually stunning cat breed viewer that renders a featured Persian cat profile from a local JSON resource.

## Features

🐱 **Beautiful Cat Display**
- High-quality cat breed image with smooth hover effects
- Large, responsive hero layout
- Optimized for mobile, tablet, and desktop viewing

📊 **Detailed Cat Information**
- Breed description and origin details
- Weight, life span, and temperament
- Direct links to Wikipedia, CFA, VetStreet, and VCA resources

⭐ **Personality Trait Ratings**
- Visual progress bars for 12 different traits:
  - Adaptability
  - Affection Level
  - Child Friendliness
  - Dog Friendliness
  - Energy Level
  - Grooming Needs
  - Health Issues
  - Intelligence
  - Shedding Level
  - Social Needs
  - Stranger Friendliness
  - Vocalisation Level

❤️ **Favorites System**
- Save your favorite cat profile
- View all favorites in a dedicated gallery
- Animated heart reactions when adding favorites
- Persistent favorites display

🎨 **Interactive Features**
- "Show Persian Cat" button to reset the featured profile
- Animated floating hearts on favorites
- Smooth fade-in and slide-in animations
- Special trait indicators (Indoor, Lap Cat, Natural, Rare)
- Responsive gradient design with cat-themed colors

## Quick Start

1. **Open the Application**
   - Simply open `index.html` in your web browser
   - No installation or build process required!

2. **Discover the Featured Cat**
   - View the Persian cat profile with detailed information
   - Click "🐱 Show Persian Cat" to reset the profile view
   - Hover over the cat image for a smooth zoom effect

3. **Build Your Favorites**
   - Click the heart icon (🤍 / ❤️) on any cat to add to favorites
   - Watch animated hearts float when you add a favorite
   - Click "❤️ Favorites" button to see your collection

4. **Learn More**
   - Click "📚 Learn More" to read the full Wikipedia article
   - Check personality trait ratings to understand the breed
   - View special characteristics (indoor, lap cat, rare, etc.)

## Technologies Used

- **React 18** - Dynamic UI rendering and state management
- **Tailwind CSS** - Modern, responsive styling
- **JavaScript ES6+** - Interactive functionality
- **Local JSON resource** - Embedded Persian cat profile data
- **TheCatAPI CDN** - Image URL used by the featured profile
- **Google Fonts** - Beautiful typography (Outfit + Comfortaa)

## Local Resource

```
Embedded Persian cat JSON payload
```

**Resource includes:**
- Cat breed name and ID
- Detailed description
- Weight (imperial & metric)
- Life span
- Origin country
- Temperament
- High-quality cat image URL
- 12 personality trait ratings (0-5)
- Special characteristics (hairless, rex, suppressed tail, etc.)
- Links to additional resources

## Project Structure

```
cats-app/
├── index.html          # Main application shell, React app, and embedded JSON resource
├── styles.css          # Custom CSS outside the Tailwind utilities
├── README.md          # This documentation
├── package.json       # Project metadata
└── LICENSE            # License file
```

## Features Explained

### Main Display
- **Cat Image**: Large, high-quality image with hover zoom effect
- **Cat Name**: Playful font styling with breed name
- **Description**: Comprehensive breed description
- **Quick Info Cards**: Weight, life span, origin, and temperament overview
- **Action Buttons**: Show Persian Cat, Learn More (Wikipedia link)

### Personality Traits Section
Each trait displayed as an animated progress bar:
- Shows rating from 0-5
- Visual gradient fill indicating level
- Smooth animations when loading new cat
- 12 different traits covering behavior and characteristics

### Special Traits
Quick visual indicators showing:
- 🏠 **Indoor** - If suitable for indoor living
- 🪑 **Lap Cat** - If loves sitting on laps
- 🌿 **Natural** - If naturally occurring breed
- 💎 **Rare** - If breed is rare

### Favorites Gallery
- Grid layout showing all saved favorites
- Quick access to favorite cat information
- One-click removal from favorites
- Badge showing count of favorites

## Browser Compatibility

Works on all modern browsers:
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)
- Tablets and responsive devices

## Customization

You can easily customize:

1. **Colors** - Modify the gradient utility classes used for the hero and buttons
2. **Layout** - Change grid columns for different screen sizes
3. **Fonts** - Update Google Fonts import in `<head>`
4. **Image Size** - Adjust cat image container height
5. **Attribute Bars** - Modify the 12 personality traits displayed

## Tips & Tricks

- 🐱 Click "Show Persian Cat" to reset the featured profile
- ❤️ Build your favorites collection of preferred breeds
- 📚 Click "Learn More" to dive deep into each breed's Wikipedia page
- 🎨 Watch the personality trait bars animate as you switch cats
- 💫 Look for special breed characteristics to find unique cats
- 📱 App works great on mobile for discovering cats on the go

## Data Notes

The app currently uses a single embedded Persian cat JSON resource:
- Keeps the page self-contained and offline-friendly
- Preserves the detailed breed data and image URL from the provided payload
- Can be expanded later by swapping the local resource for a list or API feed

## Known Limitations

- Some cat images may take a moment to load from external CDN
- Image availability depends on TheCatAPI's CDN
- Occasionally a breed may have placeholder image if not available
- Internet connection required for image loading

## Performance Notes

- All styling uses Tailwind CSS for fast rendering
- React efficiently updates only changed content
- Smooth animations use CSS transitions
- Images lazy-loaded from CDN
- Optimized for both desktop and mobile devices

## License

This project uses the provided Persian cat JSON resource for breed data.

## Author

Created as an interactive cat breed explorer application.

---

**Ready to meet some amazing cats? Open index.html and start exploring!** 🐱✨

Meow! 😸
