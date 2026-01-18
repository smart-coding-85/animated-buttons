# Animated Launch Button Variants

A collection of beautifully crafted, animated launch buttons with multiple color themes. Built with pure HTML & CSS - no JavaScript required!


## Features

- **6 Stunning Color Variants**
  - Purple Nova (Dark)
  - Arctic Light (White/Light Mode)
  - Coral Sunset (Dark)
  - Cyber Frost (Dark)
  - Rose Bloom (Dark)
  - Golden Hour (Dark)

- **Smooth Animations**
  - Letter wave animation on hover
  - Rocket takeoff effect on click
  - Spinning border outline
  - Contrail trail effect
  - Checkmark appear animation

- **User-Friendly Interactions**
  - Hover effects with scale & glow
  - Focus states for accessibility
  - Smooth transitions throughout

## Preview

| Variant | Description |
|---------|-------------|
| **Purple Nova** | Classic dark theme with vibrant purple accent |
| **Arctic Light** | Clean white/light mode with blue accent |
| **Coral Sunset** | Warm orange tones on dark background |
| **Cyber Frost** | Cool cyan/teal futuristic feel |
| **Rose Bloom** | Elegant pink on deep magenta |
| **Golden Hour** | Rich amber/gold warmth |

## How to Use

1. Clone or download this repository
2. Open `index.html` in your browser
3. **Hover** over buttons to see the wave animation
4. **Click** buttons to trigger the launch sequence

## File Structure

```
animated-buttons/
├── index.html      # Main HTML file with all button variants
├── style.css       # All styles and animations
└── README.md       # This file
```

## Customization

Each button variant uses CSS custom properties for easy customization:

```css
.variant-purple {
  --primary: #8255ff;        /* Accent color */
  --neutral-1: #2e2e2e;      /* Light background */
  --neutral-2: #1a1a1a;      /* Dark background */
  --glow-color: rgba(130, 85, 255, 0.5);  /* Hover glow */
}
```

### Creating Your Own Variant

1. Add a new class in `style.css`:
```css
.variant-custom {
  --primary: #your-accent-color;
  --neutral-1: #your-light-bg;
  --neutral-2: #your-dark-bg;
  --glow-color: rgba(r, g, b, 0.5);
}
```

2. Apply the class to your button:
```html
<button class="button variant-custom">...</button>
```

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

## Credits

- Font: [Poppins](https://fonts.google.com/specimen/Poppins) from Google Fonts
- Icons: Custom SVG

## License

Feel free to use this in your projects! Attribution appreciated but not required.

---

Made with ❤️ | Star ⭐ if you found this useful!
