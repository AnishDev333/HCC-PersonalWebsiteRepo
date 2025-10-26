# Aniswar Asokkumar - Personal Portfolio

A professional portfolio website showcasing projects, bio, and contact information.

## 🌐 Features

- **Home Page**: Professional bio, photo, and contact information
- **Projects Section**: Showcases AggieFIND (HCC project) and J Language Compiler
- **Resume**: Downloadable PDF resume
- **Responsive Design**: Works on desktop, tablet, and mobile
- **Clean Code**: Built with HTML, CSS, and JavaScript (no website builders)

## 📁 Project Structure

```
portfolio/
├── index.html              # Main HTML file
├── styles.css              # Styling
├── script.js               # JavaScript for interactions
├── my.jpg                  # Profile photo
├── Aniswar_Asokkumar_Resume__1_.pdf  # Resume PDF
└── README.md               # This file
```

## 🚀 Deployment Instructions (GitHub Pages)

### Step 1: Create a GitHub Repository

1. Go to https://github.com/new
2. Name your repository: `anishdev333.github.io` (must be exactly: yourusername.github.io)
3. Make it **Public**
4. Don't initialize with README (we have our own files)
5. Click "Create repository"

### Step 2: Upload Your Files

**Option A: Using Git (Recommended)**

Open terminal/command prompt in the portfolio folder and run:

```bash
git init
git add .
git commit -m "Initial portfolio commit"
git branch -M main
git remote add origin https://github.com/AnishDev333/anishdev333.github.io.git
git push -u origin main
```

**Option B: Using GitHub Web Interface**

1. Go to your new repository
2. Click "uploading an existing file"
3. Drag and drop all files from the portfolio folder
4. Click "Commit changes"

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click "Settings" (top menu)
3. Click "Pages" (left sidebar)
4. Under "Source", select "main" branch
5. Click "Save"
6. Wait 1-2 minutes for deployment

### Step 4: Access Your Website

Your site will be live at: `https://anishdev333.github.io`

You can submit this URL for your assignment!

## 🔧 Making Updates

To update your website:

1. Edit the files locally
2. Commit and push changes:
   ```bash
   git add .
   git commit -m "Update portfolio"
   git push
   ```
3. Changes will appear in 1-2 minutes

## 📝 Customization Guide

### Update Projects (for finals week):

Edit `index.html` around line 60-85 to add:
- Motivation section
- User study results
- GIFs/videos
- Prototyping phase details

### Add More Projects:

Copy this template in the projects section:

```html
<div class="project-card">
    <div class="project-content">
        <div class="project-header">
            <h3>Project Name</h3>
            <span class="project-badge">Course Name</span>
        </div>
        <p class="project-description">
            Your project description here.
        </p>
        <div class="tech-stack">
            <span class="tech-tag">Technology 1</span>
            <span class="tech-tag">Technology 2</span>
        </div>
        <a href="your-link" target="_blank" class="project-link">
            View Project →
        </a>
    </div>
</div>
```

### Change Colors:

Edit `styles.css` at the top (lines 10-18) to change the color scheme:

```css
--primary-color: #2563eb;  /* Main blue color */
--secondary-color: #1e40af; /* Darker blue */
```

## 🎯 Assignment Requirements Met

✅ Home Page with bio, photo, and contact information  
✅ Portfolio/Projects page with HCC project preview  
✅ Bonus project included (J Compiler)  
✅ Resume opens in new tab  
✅ Uses actual coding (HTML/CSS/JS - no website builders)  
✅ Professional and responsive design  

## 📧 Contact

- **Email**: aniswar@nmsu.edu
- **GitHub**: https://github.com/AnishDev333

## 🆘 Troubleshooting

**Problem**: GitHub Pages not showing up  
**Solution**: Wait 2-3 minutes after enabling. Check Settings > Pages to see deployment status.

**Problem**: Images not loading  
**Solution**: Make sure file names match exactly (case-sensitive). Check that all files are in the repository.

**Problem**: Resume not opening  
**Solution**: Ensure the PDF file is uploaded and the filename in index.html matches exactly.

**Problem**: Website looks broken  
**Solution**: Make sure styles.css and script.js are in the same folder as index.html.

## 📅 Future Updates (Finals Week)

Remember to add to AggieFIND project:
- [ ] Motivation section
- [ ] Online study details
- [ ] Prototyping phase
- [ ] User Studies 1 & 2 results
- [ ] GIFs or video demo

---

Built with ❤️ by Aniswar Asokkumar
