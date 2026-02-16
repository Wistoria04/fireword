# 💖 Romantic Fireworks with Interactive Letter 💖

A beautiful interactive web experience featuring the original fireworks animation with increased density, plus an animated envelope that reveals a romantic letter.

## ✨ What's New

### Enhanced Fireworks (index.html)
- **Increased Firework Frequency**: 2.5x more fireworks on screen
- **Same Original Style**: Kept all original colors, animations, and sound effects
- **Same Settings**: All original controls and customization options remain
- **Beautiful Navigation Button**: Gradient button with shimmer effect to open the letter

### Interactive Letter Page (letter.html)
- **Background Fireworks**: Same enhanced fireworks continue in the background
- **Larger Envelope**: Significantly bigger envelope (500x333px) perfectly centered on screen
- **Animated Envelope**: Floating envelope with glow effect
- **Smooth Opening Animation**: Click to open the envelope flap
- **Landscape Letter Layout**: Letter displays in horizontal orientation (16:10 aspect ratio)
- **Letter Slides Out**: Letter slides out from the opened envelope (envelope stays visible)
- **Responsive Scaling**: Letter adapts to all screen sizes while maintaining landscape layout
- **Clean Reading Experience**: Letter appears above the envelope, centered and easy to read

## 📁 Files

```
romantic-fireworks/
├── index.html          # Main fireworks page with navigation button
├── letter.html         # Letter page with envelope interaction
├── script.js           # Modified fireworks engine (increased frequency)
├── style.css           # Original styles
└── README.md          # This file
```

## 🚀 How to Use

### Setup
1. Place all files (`index.html`, `letter.html`, `script.js`, `style.css`) in the same folder
2. Open `index.html` in a web browser
3. Enjoy the enhanced fireworks display!

### Navigation
1. **Main Page**: Watch the fireworks and click "Open My Heart 💌" button
2. **Letter Page**: Click the floating envelope to open it
3. **Reading**: Letter slides out from the opened envelope and appears above it
4. **Return**: Click "Back" button in top-left to return to fireworks

## 🎨 Customization

### Changing the Letter Content

Edit `letter.html` and find this section:

```html
<div class="letter-content">
    <h2>My Dearest Love 💖</h2>
    <p>Your first paragraph here...</p>
    <p>Your second paragraph here...</p>
    <p>Your third paragraph here...</p>
    <p class="signature">
        Forever yours,<br>
        With all my love 💕
    </p>
</div>
```

### Adjusting Firework Frequency

In `script.js`, find this line (around line 1245):

```javascript
autoLaunchTime = startSequence() * 0.5;
```

- **More fireworks**: Use smaller numbers (0.3, 0.4)
- **Fewer fireworks**: Use larger numbers (0.7, 1.0, 1.25)
- **Original frequency**: Use 1.25

### Changing Button Text

In `index.html`, find:

```html
<button class="nav-button" onclick="goToLetter()">
    Open My Heart 💌
</button>
```

Change the text between the button tags.

### Modifying Envelope Colors

In `letter.html` CSS section, find:

```css
.envelope-body {
    background: linear-gradient(135deg, #ffeef8 0%, #ffe0f0 100%);
    border: 3px solid #ff6b9d;
}
```

Adjust the color values to your preference.

### Changing Envelope Size

In `letter.html` CSS section, find:

```css
.envelope {
    width: 500px;
    height: 333px;
}
```

Maintain the 3:2 aspect ratio for best results. Recommended sizes:
- Small: 400x266px
- Medium: 500x333px (current)
- Large: 600x400px

### Adjusting Letter Orientation

The letter uses a landscape aspect ratio. To modify:

```css
.letter-content {
    aspect-ratio: 16 / 10;  /* Landscape (current) */
    /* aspect-ratio: 4 / 3;     Portrait alternative */
    /* aspect-ratio: 1 / 1;     Square alternative */
}
```

## 🎯 Technical Details

### Firework Frequency Modification
- **Original**: `autoLaunchTime = startSequence() * 1.25`
- **Modified**: `autoLaunchTime = startSequence() * 0.5`
- **Result**: 2.5x more fireworks (1.25 → 0.5)

### Envelope Animation Timeline
1. **Click event** → Add 'opened' class to envelope, stop floating animation
2. **0-800ms** → Envelope flap rotates open
3. **800ms** → Letter starts sliding out from envelope
4. **800-2000ms** → Letter slides up and fades in above the envelope
5. **2000ms** → Animation complete - envelope stays visible with letter above it

### Key Features
- All animations use CSS transitions for smooth performance
- JavaScript only manages state and timing
- Original fireworks engine completely preserved
- Responsive design works on desktop and mobile

## 📱 Responsive Design

### Breakpoints
- **Desktop** (1025px+): Full size envelope (500x333px) and landscape letter (900px max-width)
- **Tablet** (769-1024px): Medium envelope (400x266px) and scaled letter (750px max-width)
- **Mobile** (481-768px): Smaller envelope (350x233px) and responsive letter (90vw)
- **Small Mobile** (≤480px): Compact envelope (280x186px) with flexible letter layout

### Layout Behavior
- **Desktop/Tablet**: Letter maintains 16:10 landscape aspect ratio
- **Mobile**: Letter adjusts to available screen space with max-height constraints
- Envelope always perfectly centered on screen
- Letter opens centered regardless of screen size

### Touch Support
- Envelope click works with touch events
- All animations optimized for mobile performance
- Buttons sized for easy tapping

## 🎨 Original Fireworks Features (Preserved)

All original features remain functional:
- ✅ Multiple shell types (Random, Crysanthemum, Palm, Ring, etc.)
- ✅ Size adjustment (Small to X-Large)
- ✅ Quality settings (Low, Normal, High)
- ✅ Sky lighting effects
- ✅ Auto-launch mode
- ✅ Finale mode
- ✅ Sound effects (unchanged)
- ✅ Pause/resume controls
- ✅ Long exposure mode
- ✅ Fullscreen support
- ✅ All original colors and animations

## 🔧 Troubleshooting

### Fireworks not showing
- Ensure `script.js` is in the same folder as HTML files
- Check browser console for errors (F12)
- Verify external scripts are loading (requires internet)

### Envelope not opening
- Click directly on the envelope (not the background)
- Wait for page to fully load
- Check JavaScript console for errors

### Button not working
- Verify both `index.html` and `letter.html` are in same folder
- File names are case-sensitive on some systems
- Check that onclick handler is properly defined

### Too many/few fireworks
- Adjust the multiplier in script.js (line ~1245)
- Smaller numbers = more fireworks
- Larger numbers = fewer fireworks

## 🌟 Browser Compatibility

Tested and working on:
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 💡 Performance Tips

1. **For Best Visual Quality**:
   - Use fullscreen mode
   - Enable "High" quality in settings
   - Close other browser tabs

2. **For Better Performance**:
   - Reduce quality to "Normal" or "Low"
   - Decrease firework frequency multiplier
   - Disable long exposure mode

3. **For Mobile Devices**:
   - Quality auto-adjusts based on device
   - Firework frequency auto-adjusts
   - Touch events optimized

## 📝 Credits

- **Original Fireworks**: Based on CodePen fireworks demo
- **Enhancement**: Increased frequency while preserving original style
- **Letter Animation**: Custom envelope and reveal system
- **Integration**: Seamless combination of both features

## 🎉 Usage Ideas

Perfect for:
- 💕 Romantic proposals
- 💝 Valentine's Day messages
- 🎂 Birthday greetings
- 💍 Anniversary celebrations
- 💌 Love letters
- 🎊 Special announcements
- ✨ Any celebration!

---

**Enjoy your romantic fireworks experience! 💖🎆💌**

For questions or custom modifications, feel free to edit the code - it's well-commented and easy to understand!
