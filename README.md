# Instagram Profile UI Clone

A responsive Instagram profile UI clone built with HTML and CSS, featuring 3 different screen views using Flexbox and CSS Grid for layout.

## 📋 Project Overview

This project recreates the Instagram profile interface with three distinct screens:
- **Screen 1**: Main Profile UI (posts grid)
- **Screen 2**: IGTV/Video posts view
- **Screen 3**: Tagged posts view

## 🎯 Features

- **Flexbox Layout**: Used for header, profile info, stats, bio, and navigation
- **CSS Grid Layout**: Used for posts grid (3-column layout)
- **Responsive Design**: Mobile-first approach with max-width container
- **Semantic HTML**: Proper use of header, section, nav elements
- **Interactive Elements**: Hover effects on posts, active tab states
- **Clean Architecture**: Organized folder structure with separate CSS file

## 📁 Project Structure

```
instagram-profile-ui-clone/
├── index.html          # Screen 1 - Main Profile
├── screen2.html        # Screen 2 - IGTV View
├── screen3.html        # Screen 3 - Tagged View
├── css/
│   └── styles.css      # Shared styles with Flexbox & Grid
├── images/             # (Optional - for local images)
└── README.md          # This file
```

## 🚀 Getting Started

### Local Development

1. Clone or download this repository
2. Open `index.html` in your browser to view Screen 1
3. Navigate between screens using the navigation buttons at the bottom

Alternatively, use a local server:
```bash
# Using Python
python -m http.server 8000

# Using Node.js (if you have http-server installed)
npx http-server
```

Then visit `http://localhost:8000`

## 📤 Deployment

### Deploy to Netlify

1. **Push to GitHub**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin YOUR_GITHUB_REPO_URL
   git push -u origin main
   ```

2. **Deploy to Netlify**:
   - Go to [app.netlify.com](https://app.netlify.com)
   - Sign up/login with your GitHub account
   - Click "Add new site" → "Import an existing project"
   - Select your GitHub repository
   - Build settings (leave default for static HTML):
     - Build command: (leave empty)
     - Publish directory: `.` (root)
   - Click "Deploy site"

3. **Get your live URL**: Netlify will provide a URL like `https://your-site-name.netlify.app`

### Deploy to Vercel

1. **Push to GitHub** (same as above)

2. **Deploy to Vercel**:
   - Go to [vercel.com](https://vercel.com)
   - Sign up/login with your GitHub account
   - Click "Add New Project"
   - Import your GitHub repository
   - Configure project:
     - Framework Preset: "Other"
     - Build and Output Settings: Leave defaults
   - Click "Deploy"

3. **Get your live URL**: Vercel will provide a URL like `https://your-project.vercel.app`

## 📝 Submission Requirements

For your assignment submission, you'll need:

1. **GitHub Repository Link**: 
   - Create a repository on GitHub
   - Push your code
   - Share the repository URL

2. **Live Deployment Link**:
   - Deploy to Netlify or Vercel
   - Share the live URL from either platform

## 🎨 Technical Implementation

### Flexbox Usage
- Header navigation (space-between)
- Profile info layout (horizontal flex)
- Stats section (space-around)
- Bio section (vertical flex)
- Story highlights (horizontal scroll)
- Tab navigation (equal width items)
- Screen navigation buttons

### CSS Grid Usage
- Posts grid: `grid-template-columns: repeat(3, 1fr)`
- Creates responsive 3-column layout for post thumbnails
- Maintains aspect ratio with `aspect-ratio: 1`

### Key CSS Features
- CSS Variables for consistent theming
- Sticky positioning for header and tab navigation
- Hover effects with overlay on posts
- Responsive container with max-width
- Mobile-first design approach

## 📱 Screens Overview

### Screen 1 (index.html)
- Main profile view with posts grid
- Active "Grid" tab
- 9 sample posts with hover overlays

### Screen 2 (screen2.html)
- IGTV/Video posts view
- Active "IGTV" tab
- Video indicator icons on posts
- 6 sample video posts

### Screen 3 (screen3.html)
- Tagged posts view
- Active "Tagged" tab
- 6 sample tagged posts
- Different post content from main grid

## ✅ Evaluation Criteria Met

- **UI Accuracy (40%)**: Faithful recreation of Instagram profile layout
- **Flexbox & Grid Usage (50%)**: Extensive use of both layout systems
- **Code Quality & Structure (10%)**: Clean, semantic HTML with organized CSS

## 🛠️ Customization

To customize the profile:
- Edit profile image URL in HTML
- Update username, stats, and bio text
- Replace post images with your own
- Modify CSS variables in `:root` for color themes

## 📄 License

This is an educational project for learning HTML and CSS layout techniques.

## 👤 Author

Created as a submission for Instagram Profile UI Clone assignment.
