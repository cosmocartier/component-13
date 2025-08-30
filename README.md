# P10-Inspired Landing Page with GSAP Animations

A modern, animated landing page inspired by P10 design principles, featuring complex text reveal animations, split-screen effects, and smooth transitions using GSAP (GreenSock Animation Platform).

## 🎯 Overview

This project is a sophisticated landing page for "Nullspace Studio" that demonstrates advanced web animation techniques. It features:

- **Complex preloader animations** with character-by-character text reveals
- **Split-screen overlay effects** using CSS clip-path
- **Responsive design** optimized for desktop and mobile devices
- **Smooth transitions** with custom easing curves
- **Modern typography** using DM Sans font family

## ✨ Features

### Animation Features
- **Text Splitting**: Character and word-level animations using GSAP SplitText
- **Custom Easing**: Smooth "hop" animation curve for natural movement
- **Staggered Animations**: Sequential reveal of elements with precise timing
- **Clip-path Effects**: Dynamic shape animations for split-screen reveals
- **Transform Animations**: Position, scale, and font-weight transitions

### Design Features
- **Minimalist Aesthetic**: Clean, modern design with focus on typography
- **Negative Space**: Strategic use of empty space for visual impact
- **Responsive Layout**: Adaptive design for different screen sizes
- **Performance Optimized**: Efficient animations with will-change properties

## 🛠️ Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Build Tool**: Vite 6.3.5
- **Animation Library**: GSAP 3.13.0
- **Font**: DM Sans (Google Fonts)
- **Development Server**: Vite Dev Server

## 📦 Dependencies

### Core Dependencies
```json
{
  "gsap": "^3.13.0",        // Animation library
  "vite": "^6.3.5"          // Build tool and dev server
}
```

### GSAP Plugins Used
- **CustomEase**: Custom animation easing curves
- **SplitText**: Text splitting for character/word animations

## 🚀 Getting Started

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd component-13
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Open in browser**
   - Navigate to `http://localhost:5173` (or the URL shown in terminal)
   - The application will automatically reload on file changes

## 🏗️ Build for Production

### Create Production Build
```bash
npm run build
# or
yarn build
```

This creates a `dist` folder with optimized, production-ready files.

### Preview Production Build
```bash
npm run preview
# or
yarn preview
```

## 🌐 Deployment

### Option 1: Static Hosting (Recommended)

#### Netlify
1. Connect your repository to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `dist`
4. Deploy automatically on git push

#### Vercel
1. Connect your repository to Vercel
2. Framework preset: Vite
3. Build command: `npm run build`
4. Output directory: `dist`

#### GitHub Pages
1. Add to `package.json`:
   ```json
   {
     "scripts": {
       "deploy": "npm run build && gh-pages -d dist"
     }
   }
   ```
2. Install gh-pages: `npm install --save-dev gh-pages`
3. Run: `npm run deploy`

### Option 2: Traditional Web Server

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Upload files**
   - Upload the entire `dist` folder contents to your web server
   - Ensure the server is configured to serve static files

3. **Server Configuration**
   - Configure your web server to serve `index.html` for all routes
   - Enable gzip compression for better performance
   - Set appropriate cache headers for static assets

### Option 3: Docker Deployment

Create a `Dockerfile`:
```dockerfile
FROM nginx:alpine
COPY dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Create `nginx.conf`:
```nginx
events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    
    server {
        listen 80;
        server_name localhost;
        root /usr/share/nginx/html;
        index index.html;
        
        location / {
            try_files $uri $uri/ /index.html;
        }
        
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
    }
}
```

Build and run:
```bash
docker build -t landing-page .
docker run -p 80:80 landing-page
```

## 📁 Project Structure

```
component-13/
├── index.html              # Main HTML file
├── styles.css              # All CSS styles and animations
├── script.js               # JavaScript with GSAP animations
├── package.json            # Dependencies and scripts
├── vite.config.js          # Vite configuration
├── public/
│   └── hero-img.jpg        # Hero background image
└── README.md               # This file
```

## 🎨 Animation Breakdown

### Preloader Sequence
1. **Tag Animations** (0.5s): Floating tags appear with staggered timing
2. **Intro Title** (0.5s): "Nullspace Studio" characters slide up
3. **Title Transition** (2s): Intro title fades, outro title appears
4. **Character Positioning** (3.5s): Characters move to final positions
5. **Split Effect** (5s): Screen splits to reveal main content
6. **Content Reveal** (6s): Main page content becomes visible

### Key Animation Techniques
- **SplitText**: Breaks text into individual characters/words
- **Clip-path**: Creates dynamic shape animations
- **Transform**: Handles position, scale, and rotation changes
- **Stagger**: Sequential animation timing for smooth reveals

## 📱 Responsive Design

### Breakpoints
- **Desktop**: > 1000px (default)
- **Mobile**: ≤ 1000px

### Mobile Adaptations
- Reduced font sizes (6rem → 2.5rem)
- Adjusted positioning values
- Modified character spacing
- Optimized card dimensions

## 🔧 Customization

### Colors
Main colors are defined in CSS variables:
```css
--background-color: #0a0a0a;
--text-color: #fff;
--tag-color: #5a5a5a;
```

### Animation Timing
Modify timing values in `script.js`:
```javascript
// Example: Change animation duration
duration: 0.75,  // Adjust this value
stagger: 0.05,   // Adjust stagger timing
```

### Text Content
Update text in `index.html`:
- Studio name: "Nullspace Studio"
- Logo: "N10"
- Tags: "Negative Space", "Form & Void", "Light Studies"

## 🐛 Troubleshooting

### Common Issues

1. **Animations not working**
   - Ensure GSAP is properly imported
   - Check browser console for errors
   - Verify all GSAP plugins are registered

2. **Build errors**
   - Clear node_modules and reinstall: `rm -rf node_modules && npm install`
   - Update dependencies: `npm update`

3. **Performance issues**
   - Check for large image files
   - Optimize hero image if needed
   - Ensure will-change properties are used correctly

### Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- ES6+ features required
- CSS clip-path support needed

## 📄 License

This project is licensed under the ISC License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or issues:
- Check the troubleshooting section above
- Review GSAP documentation for animation questions
- Ensure all dependencies are properly installed

---

**Made with ❤️ using GSAP and Vite**
