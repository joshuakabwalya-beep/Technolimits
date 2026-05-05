# Tech-No-Limits Website - Quick Start Guide ⚡

**Get your site running in 5 minutes!**

---

## 1️⃣ Installation (2 minutes)

### Download Files

You have 3 files:
- `index-modern.html` → Your main page
- `styles-modern.css` → All styling
- `script-modern.js` → All functionality

### Rename (Optional but Recommended)

```bash
# On Mac/Linux:
mv index-modern.html index.html
mv styles-modern.css styles.css
mv script-modern.js script.js

# On Windows:
# Just rename in file explorer
```

### Place in Your Project

```
your-project/
├── index.html
├── styles.css
├── script.js
├── gives_u_a_short_to_go_abroad.jpeg  (keep this)
├── logo.png  (optional)
└── [other images]
```

---

## 2️⃣ First Run (1 minute)

### Open in Browser

```bash
# Just open the file
open index.html

# Or drag & drop into browser
# Or right-click → Open with → Browser
```

**You should see**:
- Modern navbar ✅
- Hero section with image ✅
- Team section (with default team) ✅
- Knowledge hub (with sample topics) ✅
- Contact section ✅
- Footer ✅

---

## 3️⃣ Customize (2 minutes)

### Option A: Update Team (Easiest)

Open `script.js` and find this section:

```javascript
const teamMembers = [
    {
        id: 1,
        name: 'Rosaria Kapya',
        role: 'Founder & Executive Director',
        bio: 'Passionate educator...',
        image: 'gives_u_a_short_to_go_abroad.jpeg',
        links: {
            tiktok: 'https://www.tiktok.com/@rosiariakapya',
            email: 'essah.zulu@cs.unza.zm'
        }
    },
    // ADD MORE HERE
];
```

**Replace with your actual team** or add more members.

### Option B: Update Knowledge Topics

Find this section in `script.js`:

```javascript
const knowledgeTopics = [
    {
        id: 1,
        title: 'Getting Started with Computer Science',
        category: 'Tech',
        description: '...',
        link: '#'
    },
    // ADD MORE HERE
];
```

**Update titles and descriptions** to match your content.

### Option C: Update Contact Info

Find the Contact section in `index.html`:

```html
<p><a href="mailto:essah.zulu@cs.unza.zm">essah.zulu@cs.unza.zm</a></p>
<p><a href="tel:+260776977947">+260 776 977 947</a></p>
<a href="https://www.tiktok.com/@rosiariakapya">Rosaria Kapya on TikTok</a>
```

**Replace with your contact details**.

---

## 4️⃣ Test Everything

### ✅ Checklist

- [ ] Navigate to each section - smooth scroll works?
- [ ] Click "Meet Our Team" button - scrolls to team?
- [ ] Mobile menu works (hamburger on small screens)?
- [ ] Contact form submits without errors?
- [ ] All images load?
- [ ] No console errors? (F12 → Console)

### 🧪 Test in Console

Open browser console (F12) and test:

```javascript
// View all data
window.getAppData()

// Add a test team member
window.quickAddTeamMember('Test Person', 'Test Role', 'Test bio', 'image.jpg')

// Add a test knowledge topic
window.quickAddKnowledge('Test Topic', 'Tech', 'Test description')

// Toggle events (currently hidden)
window.toggleEvents()
```

---

## 5️⃣ Ready to Launch! 🚀

Your website is now ready. Next steps:

1. **Add your hero image** (replace `gives_u_a_short_to_go_abroad.jpeg`)
2. **Add your team photos** (put in project folder, update paths)
3. **Update all text** (team bios, knowledge descriptions, etc.)
4. **Test on mobile** (open in phone browser)
5. **Deploy** (see deployment section below)

---

## 📋 Common Customizations

### Change Hero Heading

In `index.html`, find:

```html
<h1 class="hero-title">
    Breaking Barriers in <span class="gradient-text">Technology & Education</span>
</h1>
```

Change the text to your tagline.

### Change Hero Image

In `index.html`, find:

```html
<img src="gives_u_a_short_to_go_abroad.jpeg" alt="...">
```

Replace with your image name.

### Change Button Text

Find buttons and change the text:

```html
<button class="btn btn-primary" onclick="...">
    YOUR BUTTON TEXT HERE
</button>
```

### Change Colors

In `styles.css`, find `:root` section:

```css
:root {
    --primary: #6366F1;      /* Change this to your color */
    --accent: #EC4899;       /* Change this to your color */
    ...
}
```

---

## 🎯 Enable Events (When Ready)

Currently, the **Events section is hidden**. To show it:

### Method 1: Quick Toggle (Testing)

Open console (F12) and run:

```javascript
window.toggleEvents()
```

### Method 2: Permanent (Production)

In `script.js`, find:

```javascript
const CONFIG = {
    ENABLE_EVENTS: false,  // Change this to: true
```

### Method 3: Add Events Data

In `script.js`, add events like:

```javascript
// Add this in initializeWebsite() function
addEvent(
    'Python Bootcamp',
    'March 16-20, 2024',
    'Learn Python fundamentals in 5 days',
    'path/to/event-image.jpg'
);

addEvent(
    'Tech Career Workshop',
    'April 5, 2024',
    'Explore tech careers',
    'path/to/image.jpg'
);
```

Then set `ENABLE_EVENTS: true`.

---

## 🔧 File Structure Reference

```
project/
├── index.html                    # Main page (single HTML file)
├── styles.css                    # All CSS styling
├── script.js                     # All JavaScript
│
├── gives_u_a_short_to_go_abroad.jpeg  # Hero image
├── logo.png                      # Optional logo
│
├── team-photos/                  # Create this folder
│   ├── rosaria.jpg
│   ├── team-member-2.jpg
│   └── team-member-3.jpg
│
└── knowledge-images/             # Create this folder
    ├── python-101.jpg
    └── career-guide.jpg
```

---

## 🚀 Deployment (5 minutes)

### Option 1: GitHub Pages (FREE)

```bash
# 1. Create GitHub repo
# 2. Upload all files to repo
# 3. Go to Settings → Pages
# 4. Select "main" branch as source
# 5. Your site is live at: username.github.io/repo-name
```

### Option 2: Netlify (FREE)

```bash
# 1. Sign up at netlify.com
# 2. Drag & drop your project folder
# 3. Site is live in seconds
# 4. Custom domain available
```

### Option 3: Traditional Hosting

```bash
# 1. Upload files via FTP/SSH
# 2. Point domain to server
# 3. Set up SSL (Let's Encrypt is free)
# 4. Site is live
```

---

## 📱 Mobile Testing

### Test on Your Phone

1. **Same WiFi**: 
   - Find your computer's IP: `ipconfig getifaddr en0` (Mac) or `ipconfig` (Windows)
   - Open: `http://YOUR-IP:8000` (if using Python server)

2. **Or use online tools**:
   - Netlify (free deploy)
   - GitHub Pages
   - Vercel

3. **Or just email yourself** the HTML file and open on phone

---

## ❓ FAQ

**Q: Can I change the design?**
A: Yes! Edit `styles.css` for colors, fonts, layout.

**Q: How do I add more team members?**
A: Edit the `teamMembers` array in `script.js`.

**Q: Can I connect to a database?**
A: Yes! See "API Integration" section in full guide.

**Q: Is the contact form working?**
A: Yes! Currently saves locally. To send emails, you need a backend.

**Q: Can I add more sections?**
A: Yes! Copy a section structure and create your own.

**Q: How do I update content later?**
A: Edit the JavaScript arrays in `script.js` - no need to touch HTML.

---

## 🎨 Design Notes

- **Modern & Clean**: Inspired by ChatGPT, Vercel, modern tech sites
- **Responsive**: Mobile-first design, works on all devices
- **Fast**: No heavy frameworks, pure HTML/CSS/JS
- **Accessible**: Good contrast, semantic HTML
- **Scalable**: Easy to add content via JavaScript

---

## 💡 Pro Tips

1. **Use the Console**: Test everything with `window.getAppData()`
2. **Backup First**: Save old version before major changes
3. **Test Mobile**: Always check on actual mobile device
4. **Optimize Images**: Use TinyPNG before uploading
5. **Use VS Code**: Free code editor with great HTML/CSS/JS support

---

## ⚡ Speed Up Workflow

### Create a Server (Optional)

```bash
# Python 3
python -m http.server 8000

# Then open: http://localhost:8000
```

### Use Live Reload

Install VS Code extension "Live Server", right-click index.html → "Open with Live Server"

### Version Control

```bash
git init
git add .
git commit -m "Initial commit"
git push origin main
```

---

## 📊 What's Included

✅ **5+ Sections** (Hero, Offerings, Team, Knowledge, Contact)
✅ **Mobile Responsive** (tested on all devices)
✅ **Fast Performance** (no bloat, pure web standards)
✅ **Easy Content Management** (edit JavaScript arrays)
✅ **Hidden Events System** (ready to enable)
✅ **Contact Form** (ready for backend)
✅ **Modern Design** (clean, professional, futuristic)
✅ **Smooth Animations** (fade-in, slide, hover effects)
✅ **API Ready** (placeholders for Glooc integration)
✅ **Well Documented** (clear comments everywhere)

---

## 🎯 Next Steps

1. ✅ **Get it running** (done in 5 mins)
2. **Update team info** (add your real team)
3. **Update knowledge topics** (add your content)
4. **Test everything** (mobile, forms, links)
5. **Add custom images** (team photos, logos)
6. **Deploy** (GitHub Pages or Netlify)
7. **Enable events** (when you're ready)
8. **Add backend** (contact form, API integration)

---

## 📞 Quick Commands

```javascript
// View everything
window.getAppData()

// Add team member
window.quickAddTeamMember('Name', 'Role', 'Bio', 'image.jpg')

// Add knowledge topic
window.quickAddKnowledge('Title', 'Category', 'Description')

// Add event
window.quickAddEvent('Title', 'Date', 'Description', 'image.jpg')

// Toggle events section
window.toggleEvents()

// Show form submissions
window.getAppData().submissions
```

---

## 🎉 You're All Set!

Your website is **modern, fast, and ready to launch**.

**No coding experience needed** to update content. Just edit the JavaScript arrays!

**Questions?** Check the full guide: `TECH_NO_LIMITS_GUIDE.md`

**Now go build something amazing! 💜**

---

**Version**: 1.0.0  
**Time to setup**: 5-10 minutes  
**Time to customize**: 10-20 minutes  
**Time to launch**: Ready immediately
