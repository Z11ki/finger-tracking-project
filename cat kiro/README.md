# Cat's Cradle - Interactive Hand Tracking

A futuristic, real-time hand tracking application that creates mesmerizing "cat's cradle" string animations between your fingertips using MediaPipe and p5.js.

![Cat's Cradle Demo](https://img.shields.io/badge/Status-Live%20Demo-brightgreen)
![Technologies](https://img.shields.io/badge/Tech-MediaPipe%20%7C%20p5.js%20%7C%20WebGL-blue)

## ✨ Features

### 🎯 Core Functionality
- **Real-time Hand Tracking**: Simultaneous tracking of both hands using MediaPipe
- **Interactive Strings**: Dynamic laser-like connections between fingertips
- **Particle Effects**: Explosive animations when fingertips touch
- **Responsive Design**: Adapts to any screen size and orientation

### 🎨 Visual Effects
- **Glowing Landmarks**: Neon-colored dots on each finger joint
- **Elastic Strings**: Color and thickness change based on hand distance
- **Futuristic Aesthetic**: Dark theme with cyan, magenta, and yellow gradients
- **Smooth Animations**: 60fps real-time rendering with optimized performance

### 🎮 Interactive Elements
- **Touch Detection**: Particle explosions when fingertips make contact
- **Distance-based Effects**: Strings react to hand separation
- **Mirror Mode**: Camera feed is mirrored for natural interaction

## 🚀 Quick Start

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Webcam access
- Good lighting conditions for optimal hand tracking

### Installation
1. Download or clone this repository
2. Open `cats-cradle.html` in your web browser
3. Allow camera access when prompted
4. Position both hands in front of the camera and enjoy!

```bash
# Clone the repository
git clone <repository-url>
cd cats-cradle

# Open in browser (or simply double-click the HTML file)
open cats-cradle.html
```

## 🎮 How to Use

1. **Setup**: Open the application and grant camera permissions
2. **Positioning**: Hold both hands in front of the camera, palms facing you
3. **Interaction**: 
   - Move hands apart/together to see elastic string effects
   - Touch fingertips to create particle explosions
   - Experiment with different hand positions and gestures

### Controls
- **R Key**: Reset particle effects
- **Responsive**: Automatically adapts to window resizing

## 🛠 Technical Details

### Technologies Used
- **MediaPipe Hands**: Google's ML-powered hand tracking
- **p5.js**: Creative coding framework for animations
- **HTML5 Canvas**: High-performance 2D rendering
- **WebRTC**: Camera access and video streaming

### Architecture
```
cats-cradle.html
├── MediaPipe Integration
│   ├── Hand Detection & Tracking
│   ├── Landmark Extraction
│   └── Real-time Processing
├── p5.js Visualization
│   ├── Canvas Rendering
│   ├── Particle System
│   └── Animation Loop
└── Interactive Effects
    ├── String Connections
    ├── Glow Effects
    └── Touch Detection
```

### Performance Optimizations
- Efficient particle lifecycle management
- Optimized MediaPipe settings for real-time performance
- Canvas-based rendering with hardware acceleration
- Minimal DOM manipulation for smooth 60fps

## 🎨 Customization

### Color Palette
The application uses a carefully chosen futuristic color scheme:
- **Cyan** (`#00FFFF`): Primary glow color
- **Magenta** (`#FF00FF`): Secondary accent
- **Yellow** (`#FFFF00`): Highlight color
- **White** (`#FFFFFF`): Core elements

### Adjustable Parameters
You can modify these values in the code:
```javascript
// Touch sensitivity
const touchThreshold = 0.05;

// Particle count on touch
for (let k = 0; k < 15; k++) // Increase for more particles

// String thickness range
const thickness = map(normalizedDistance, 0, 1, 8, 2);

// Glow intensity
drawingContext.shadowBlur = 25;
```

## 🔧 Troubleshooting

### Common Issues

**Camera not working?**
- Ensure camera permissions are granted
- Check if another application is using the camera
- Try refreshing the page

**Poor hand tracking?**
- Improve lighting conditions
- Ensure hands are clearly visible
- Avoid busy backgrounds
- Keep hands within camera frame

**Performance issues?**
- Close other browser tabs
- Ensure good internet connection for CDN resources
- Try reducing particle count in touch effects

### Browser Compatibility
- ✅ Chrome 88+
- ✅ Firefox 85+
- ✅ Safari 14+
- ✅ Edge 88+

## 🚀 Future Enhancements

### Planned Features
- [ ] **Laser Beam Mode**: Enhanced string visualization
- [ ] **CRT Scanlines**: Retro visual overlay
- [ ] **Hand Silhouettes**: Hide video, show hand outlines
- [ ] **Audio Reactive**: Sound-based visual effects
- [ ] **Recording Mode**: Capture and save interactions
- [ ] **Multi-user Support**: Multiple hand pairs

### Advanced Customizations
- Custom particle shapes and behaviors
- Configurable color themes
- Gesture-based controls
- VR/AR compatibility

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### Development Setup
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 🙏 Acknowledgments

- **MediaPipe Team**: For the incredible hand tracking technology
- **p5.js Community**: For the creative coding framework
- **WebRTC Standards**: For enabling camera access in browsers

## 📞 Support

If you encounter any issues or have questions:
1. Check the troubleshooting section above
2. Open an issue on GitHub
3. Ensure you're using a supported browser

---

**Made with ❤️ and cutting-edge web technologies**

*Experience the future of interactive media through your fingertips.*