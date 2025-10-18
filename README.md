# Frontend Developer Portfolio

A modern, responsive portfolio website built with HTML, CSS, and JavaScript.

## Features

- Responsive design that works on all devices
- Smooth scrolling navigation
- Animated sections with scroll effects
- Interactive skill bars
- Project showcase cards
- Contact form
- Mobile-friendly hamburger menu
- Modern gradient design

## Customization

Before deploying, customize the following:

### 1. Personal Information

Edit [index.html](index.html) and update:

- **Name**: Replace "Your Name" in the hero section (around line 30)
- **Email**: Update "your.email@example.com" (line 216)
- **Location**: Update "Your City, Country" (line 220)
- **Social Links**: Update GitHub, LinkedIn, and Twitter URLs:
  - Lines 46-54 (hero section)
  - Lines 263-271 (footer section)

### 2. About Section

Edit the paragraphs in the About section (lines 64-66) to describe yourself and your experience.

### 3. Skills

Modify the skills in the Skills section (lines 75-122):
- Add or remove skill cards
- Adjust skill progress bars (change the `width` percentage)

### 4. Projects

Update the Projects section (lines 131-201) with your actual projects:
- Project names and descriptions
- Technologies used (tags)
- Live demo and GitHub repository links
- Replace placeholder images with actual project screenshots

### 5. Colors (Optional)

Customize the color scheme in [styles.css](styles.css) by modifying CSS variables (lines 8-17):

```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    --accent-color: #ec4899;
    /* ... more colors */
}
```

## Deployment to GitHub Pages

### Step 1: Configure Git

If this is your first time using Git on this machine, set your identity:

```bash
git config --global user.email "your.email@example.com"
git config --global user.name "Your Name"
```

### Step 2: Create Initial Commit

```bash
git add .
git commit -m "Initial commit: Portfolio website"
```

### Step 3: Create GitHub Repository

1. Go to [GitHub](https://github.com) and log in
2. Click the "+" icon in the top right and select "New repository"
3. Name your repository: `your-username.github.io` (replace `your-username` with your actual GitHub username)
   - **Important**: Use this exact naming format for your main portfolio site
   - Alternative: Use any name if you want it at `your-username.github.io/repository-name`
4. **Do NOT** initialize with README, .gitignore, or license (you already have these)
5. Click "Create repository"

### Step 4: Connect and Push to GitHub

Copy the commands from GitHub (they'll look like this):

```bash
git remote add origin https://github.com/your-username/your-username.github.io.git
git branch -M main
git push -u origin main
```

### Step 5: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click "Settings" (top menu)
3. Click "Pages" (left sidebar)
4. Under "Source", select branch: `main`
5. Click "Save"
6. Wait a few minutes for deployment

### Step 6: Access Your Website

Your portfolio will be available at:
- If named `your-username.github.io`: https://your-username.github.io
- If named differently: https://your-username.github.io/repository-name

## Making Updates

After making changes to your portfolio:

```bash
git add .
git commit -m "Description of your changes"
git push
```

GitHub Pages will automatically redeploy your site within a few minutes.

## Local Development

To preview your portfolio locally:

1. Simply open [index.html](index.html) in your web browser
2. Or use a local server:
   ```bash
   # If you have Python installed:
   python -m http.server 8000
   # Then visit: http://localhost:8000
   ```

## Technologies Used

- HTML5
- CSS3 (with CSS Grid and Flexbox)
- Vanilla JavaScript
- Font Awesome icons
- Google Fonts

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

Feel free to use this template for your own portfolio. No attribution required.

## Support

If you encounter any issues or have questions:
- Check that all files are in the same directory
- Ensure your Git configuration is correct
- Verify your GitHub repository settings
- Check GitHub Pages deployment status in repository settings

---

Built with care for Frontend Developers
