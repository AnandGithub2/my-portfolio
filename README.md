# Anand Prajapati - Portfolio Website

A modern, responsive portfolio website built with HTML5, CSS3, JavaScript, and Bootstrap 5.

## Features

- **Responsive Design**: Mobile-first approach that looks great on all devices
- **Modern UI**: Clean and professional design with smooth animations
- **SEO Optimized**: Proper meta tags and semantic HTML for better search engine visibility
- **Interactive Elements**: Smooth scrolling, hover effects, and fade-in animations
- **Contact Form**: Working form with validation and success message
- **Projects Showcase**: Display your best work with project cards
- **Service Packages**: Three pricing tiers for different client needs

## Project Structure

```
portfolio/
│
├── index.html           # Home page with hero, skills, and features
├── projects.html        # Projects showcase page
├── services.html        # Services and pricing page
├── contact.html         # Contact form and information
│
├── css/
│   └── style.css        # Custom styles and animations
│
├── js/
│   └── main.js          # JavaScript for interactivity
│
├── assets/
│   ├── project1.jpg     # Project screenshot 1
│   └── project2.jpg     # Project screenshot 2
│
└── README.md            # This file
```

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla)
- Bootstrap 5.3
- Bootstrap Icons
- Google Fonts (Poppins)

## Local Development

1. Clone or download this repository
2. Open `index.html` in your web browser
3. Or use a local server:
   ```bash
   # Using Python 3
   python -m http.server 5000
   
   # Using Node.js
   npx http-server -p 5000
   
   # Using PHP
   php -S localhost:5000
   ```
4. Visit `http://localhost:5000` in your browser

## Deployment Instructions

### Option 1: GitHub Pages (Recommended)

1. **Create a GitHub Repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git push -u origin main
   ```

2. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Click on **Settings** → **Pages**
   - Under "Source", select **main** branch
   - Click **Save**
   - Your site will be live at: `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`

3. **Wait 2-3 minutes** for deployment to complete

### Option 2: Netlify

1. **Using Netlify Drop (Easiest)**
   - Visit [https://app.netlify.com/drop](https://app.netlify.com/drop)
   - Drag and drop your project folder
   - Your site is live instantly!

2. **Using Netlify CLI**
   ```bash
   npm install -g netlify-cli
   netlify deploy --prod
   ```

3. **Using Git Integration**
   - Push your code to GitHub
   - Visit [https://app.netlify.com](https://app.netlify.com)
   - Click "New site from Git"
   - Select your repository
   - Deploy!

### Option 3: Vercel

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Deploy**
   ```bash
   vercel
   ```

3. **Follow the prompts** to complete deployment

4. **Alternative**: Connect GitHub repository at [https://vercel.com](https://vercel.com)

### Option 4: Firebase Hosting

1. **Install Firebase CLI**
   ```bash
   npm install -g firebase-tools
   ```

2. **Login to Firebase**
   ```bash
   firebase login
   ```

3. **Initialize Firebase in your project**
   ```bash
   firebase init hosting
   ```
   - Select "Use an existing project" or create a new one
   - Set public directory to `.` (current directory)
   - Configure as single-page app: **No**
   - Don't overwrite index.html

4. **Deploy**
   ```bash
   firebase deploy
   ```

5. **Your site is live** at the provided Firebase URL

## Customization Guide

### Update Personal Information

1. **Name and Title**: Edit the hero section in `index.html`
2. **Contact Details**: Update email, phone, and WhatsApp link in `contact.html`
3. **Social Links**: Replace GitHub and LinkedIn URLs in footer (all pages)
4. **Projects**: Replace project images in `assets/` folder and update project details in `projects.html`

### Modify Colors

Edit CSS custom properties in `css/style.css`:

```css
:root {
    --primary-color: #0d6efd;  /* Change to your brand color */
    --dark-color: #212529;
    --light-color: #f8f9fa;
}
```

### Add More Projects

1. Add project image to `assets/` folder
2. Copy a project card in `projects.html`
3. Update image src, title, description, and links

### Modify Pricing

Edit the pricing cards in `services.html` to match your packages and pricing.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

This project is open source and available for personal and commercial use.

## Contact

For questions or support, reach out via the contact form or:
- Email: anand@example.com
- WhatsApp: +91 123 456 7890

---

**Made with ❤️ by Anand Prajapati**
