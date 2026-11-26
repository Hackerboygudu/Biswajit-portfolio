# 📊 Biswajit's Professional Data Science Portfolio

A modern, animated, and fully responsive portfolio website designed for engineering students specializing in Data Science.

## ✨ Features

### 🎨 Design Features
- **Modern & Professional Design** - Clean, minimalist interface with professional color scheme
- **Smooth Animations** - Fade-in, slide-in, float, and scale animations throughout
- **Responsive Layout** - Works perfectly on desktop, tablet, and mobile devices
- **Gradient Backgrounds** - Beautiful gradient overlays and decorative elements
- **Interactive Elements** - Hover effects, smooth transitions, and dynamic interactions

### 📸 Photo Section
- **Animated Profile Photo** - Floating animation with rotating border effect
- **Photo Container** - Professional circular frame with floating decorative elements
- **Photo Background Effects** - Gradient animated background with floating particles

### 📱 Sections Included

1. **Navigation Bar**
   - Fixed navigation with smooth scroll
   - Active link indicators
   - Responsive hamburger menu for mobile
   - Logo with gradient styling

2. **Hero Section**
   - Animated title with fade-in effect
   - Professional subtitle and description
   - Call-to-action buttons
   - Animated profile photo with floating elements
   - Gradient background with floating particles

3. **About Section**
   - Personal introduction
   - Statistics with counter animation
   - Feature cards with icons
   - Professional layout

4. **Skills Section**
   - Organized skill categories
   - Skill tags with hover effects
   - Multiple tech categories:
     - Programming Languages
     - ML & AI Libraries
     - Data Visualization
     - Tools & Platforms
     - Web Development
     - Databases

5. **Projects Section**
   - 6 featured project cards
   - Project images with gradient backgrounds
   - Project descriptions and tags
   - Interactive project links
   - 3D tilt effect on hover

6. **Contact Section**
   - Contact information with icons
   - Email, phone, and location details
   - Social media links
   - Beautiful gradient background
   - Floating particle effects

7. **Footer**
   - Copyright information
   - Animated heart icon

## 🚀 Installation & Setup

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A text editor or IDE

### Steps

1. **Clone or Download the Portfolio**
   ```bash
   # If using git
   git clone <repository-url>
   cd BISWAJIT\ PORTFOLIO
   
   # Or simply extract the files to your desired location
   ```

2. **Add Your Profile Photo**
   - Replace `profile.jpg` with your own photo
   - File should be in the root directory
   - Recommended size: 400x450px or larger
   - Supported formats: JPG, PNG, WEBP

3. **Update Personal Information**
   Open `index.html` and update:
   - Your name (replace "Biswajit" throughout)
   - Email address
   - Phone number
   - Location
   - Social media links
   - About section content
   - Project details
   - Skills

4. **Customize Colors (Optional)**
   In `styles.css`, modify the CSS variables:
   ```css
   :root {
       --primary-color: #667eea;      /* Main color */
       --secondary-color: #764ba2;    /* Secondary color */
       --accent-color: #f093fb;       /* Accent color */
   }
   ```

5. **Open in Browser**
   - Simply open `index.html` in your web browser
   - Or use a local server:
     ```bash
     # Python 3
     python -m http.server 8000
     
     # Python 2
     python -m SimpleHTTPServer 8000
     
     # Node.js (requires http-server)
     npx http-server
     ```

## 📝 Customization Guide

### Update Your Name
Find and replace "Biswajit" with your name in:
- `index.html` (multiple places)
- `styles.css` (in comments)

### Add Your Projects
In the "Projects Section", update:
- Project titles
- Project descriptions
- Project tags
- Project image gradients (or add real images)

### Update Skills
Modify the skill categories and tags in the "Skills Section":
- Add your technical skills
- Organize by category
- Add or remove skill tags

### Customize Colors
1. Open `styles.css`
2. Modify the `:root` CSS variables at the top
3. Primary, secondary, and accent colors control the overall theme

### Add Social Links
In the "Contact Section", update social media URLs:
```html
<a href="https://linkedin.com/in/yourprofile">LinkedIn</a>
<a href="https://github.com/yourprofile">GitHub</a>
<!-- etc. -->
```

## 🎬 Animations Explained

### Photo Animations
- **photoFloat** - Profile photo gently floats up and down
- **rotateBorder** - Border around photo rotates smoothly
- **float** - Decorative elements float around the photo
- **slideInRight** - Photo slides in from the right on page load

### Text Animations
- **fadeIn** - Hero text fades in with staggered delays
- **slideUp** - Cards and sections slide up into view
- **typeWriter** - Hero title appears with typing effect

### Interactive Animations
- **Hover effects** - Buttons, links, and cards lift up on hover
- **Counter animation** - Statistics count up to their values
- **3D tilt** - Project cards tilt based on mouse position
- **Heart beat** - Footer heart icon beats rhythmically

## 📱 Responsive Design

The portfolio is fully responsive and adapts to all screen sizes:
- **Desktop** (1200px+) - Full multi-column layout
- **Tablet** (768px - 1199px) - Optimized grid layout
- **Mobile** (below 768px) - Single column with hamburger menu

## 🔧 Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📦 File Structure

```
BISWAJIT PORTFOLIO/
├── index.html          # Main HTML file
├── styles.css          # All styling and animations
├── script.js           # JavaScript interactivity
├── profile.jpg         # Your profile photo
└── README.md           # This file
```

## 💡 Tips for Best Results

1. **Profile Photo**
   - Use a high-quality, professional photo
   - Square or portrait format works best
   - 400x450px minimum recommended

2. **Content Quality**
   - Write clear, concise descriptions
   - Highlight key achievements
   - Include quantifiable results in projects

3. **Performance**
   - Optimize images before adding them
   - Compress large image files
   - Use lazy loading for additional images

4. **SEO Optimization**
   - Update meta tags in `<head>`
   - Add proper title and description
   - Use semantic HTML

## 🌐 Deployment

### Deploy on GitHub Pages
1. Push files to a GitHub repository
2. Go to repository Settings → Pages
3. Select main branch as source
4. Your portfolio will be live at `https://yourusername.github.io/repo-name`

### Deploy on Netlify
1. Drag and drop your portfolio folder onto Netlify
2. Or connect your GitHub repository
3. Your site will be live in seconds

### Deploy on Vercel
1. Import your project from GitHub
2. Deploy with one click
3. Get a custom domain

## 🎓 Data Science Student Tips

- Link to your GitHub repositories
- Add certifications and courses
- Showcase real projects with code
- Include Kaggle competitions
- Link to research papers or articles
- Display your resume/CV

## 📄 Sample Project Structure

For your GitHub projects, include:
- README with project description
- Code with comments
- Results/accuracy metrics
- Visualizations
- Dataset information
- How to run instructions

## 🔒 Privacy

- Ensure you're comfortable sharing your contact info
- Consider using a contact form instead of email
- Be selective with personal details

## 📈 Next Steps

1. Add your professional photo
2. Update all personal information
3. Add your real projects
4. Customize colors to match your branding
5. Test on different devices
6. Deploy to a web server
7. Share with potential employers/collaborators

## 🤝 Support

For issues or suggestions:
1. Check the HTML/CSS/JS syntax
2. Ensure all files are in the same directory
3. Clear browser cache if styles don't load
4. Use browser developer tools to debug

## 📚 Resources

- Font Awesome Icons: https://fontawesome.com
- CSS Animations: https://developer.mozilla.org/en-US/docs/Web/CSS/animation
- JavaScript: https://developer.mozilla.org/en-US/docs/Web/JavaScript

## ⭐ Features You Can Add

- Blog section for articles
- Resume download button
- Testimonials section
- Newsletter signup
- Dark mode toggle
- Multiple language support
- Contact form with backend
- Analytics tracking
- Live chat support

## 📄 License

This portfolio template is free to use for personal projects.

---

**Happy coding and good luck with your career! 🚀**

Last Updated: 2024
