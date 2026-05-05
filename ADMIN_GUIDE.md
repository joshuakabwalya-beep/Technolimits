# Tech-No-Limits Admin & Developer Guide

## 🔧 For Admins: Content Management

This guide explains how to manage all website content without touching HTML.

---

## 👥 Managing Team Members

### Team Data Structure

Each team member is an object with this structure:

```javascript
{
    id: 1,                          // Unique number
    name: 'Person Name',            // Display name
    role: 'Position Title',         // Job title
    bio: 'Short biography',         // 1-2 sentences
    image: 'path/to/image.jpg',    // Image path
    links: {                        // Social links
        email: 'email@example.com',
        tiktok: 'https://tiktok.com/...',
        instagram: 'https://instagram.com/...'  // optional
    }
}
```

### Adding Team Members

**File**: `script.js`

**Location**: Find `const teamMembers = [`

**Action**: Add your team members to the array:

```javascript
const teamMembers = [
    {
        id: 1,
        name: 'Rosaria Kapya',
        role: 'Founder & Executive Director',
        bio: 'Passionate educator dedicated to breaking barriers in technology education.',
        image: 'gives_u_a_short_to_go_abroad.jpeg',
        links: {
            tiktok: 'https://www.tiktok.com/@rosiariakapya',
            email: 'essah.zulu@cs.unza.zm'
        }
    },
    {
        id: 2,
        name: 'Your Name Here',
        role: 'Your Job Title',
        bio: 'Your biography here',
        image: 'your-photo.jpg',
        links: {
            email: 'your.email@example.com',
            tiktok: 'https://www.tiktok.com/yourprofile'
        }
    },
    {
        id: 3,
        name: 'Another Person',
        role: 'Another Role',
        bio: 'Another biography',
        image: 'another-photo.jpg',
        links: {
            email: 'another@example.com'
        }
    }
];
```

### Updating Team Members

1. Find the person in the array
2. Edit their `name`, `role`, `bio`, or `image`
3. Save `script.js`
4. Refresh the webpage
5. Changes appear instantly

### Image Paths

**Important**: Images must be in your project folder.

```
project/
├── index.html
├── script.js
├── styles.css
├── gives_u_a_short_to_go_abroad.jpeg  ← Reference like this
├── team/
│   ├── rosaria.jpg                    ← Reference as 'team/rosaria.jpg'
│   └── john.jpg                       ← Reference as 'team/john.jpg'
```

---

## 📚 Managing Knowledge Topics

### Knowledge Data Structure

```javascript
{
    id: 1,
    title: 'Article Title',
    category: 'Tech',  // Tech, Scholarship, Career, Skills, Events
    description: 'Short description',
    link: 'https://article-url.com'  // Optional
}
```

### Available Categories

| Category | Color | Best For |
|----------|-------|----------|
| Tech | Blue | Technology articles, tutorials |
| Scholarship | Blue | Scholarship opportunities |
| Career | Red | Career guidance, jobs |
| Skills | Green | Skill development, life skills |
| Events | Yellow | Event announcements |

### Adding Knowledge Topics

**File**: `script.js`

**Location**: Find `const knowledgeTopics = [`

```javascript
const knowledgeTopics = [
    {
        id: 1,
        title: 'Getting Started with Computer Science',
        category: 'Tech',
        description: 'Learn the fundamentals of Computer Science and begin your tech journey.',
        link: '#'
    },
    {
        id: 2,
        title: 'Your Article Title',
        category: 'Tech',  // Change category as needed
        description: 'Your article description here',
        link: 'https://your-article-link.com'  // or leave as '#'
    }
];
```

### Updating Knowledge Topics

1. Find the topic in the array
2. Edit `title`, `category`, or `description`
3. Save file
4. Refresh page
5. Changes appear instantly

### Category Tips

- Use consistent categories
- Choose the most relevant category
- You can have multiple articles per category

---

## 🎉 Managing Events (Hidden System)

### Events are Hidden by Default

The events section is **not visible** on the website initially. This is intentional.

### Enabling Events

#### Method 1: Configuration

In `script.js`, find `const CONFIG`:

```javascript
const CONFIG = {
    ENABLE_EVENTS: false,  // Change to: true
    // ... rest of config
};
```

#### Method 2: Console Command

Open browser console (F12) and run:

```javascript
window.enableEventsSection()
```

### Event Data Structure

```javascript
{
    id: 1,
    title: 'Event Name',
    date: 'March 16-20, 2024',
    description: 'Event description',
    image: 'path/to/image.jpg',
    registrationLink: '#contact'  // Auto-links to contact form
}
```

### Adding Events

**File**: `script.js`

**Method**: Call `addEvent()` function

```javascript
// You can add these anywhere after the functions are defined
// Best place: in initializeWebsite() function

addEvent(
    'Python Bootcamp',
    'March 16-20, 2024',
    'Learn Python fundamentals in 5 intensive days. Certificate included.',
    'path/to/event-image.jpg'
);

addEvent(
    'Tech Career Workshop',
    'April 5, 2024',
    'Discover opportunities in tech and learn how to apply.',
    'path/to/image.jpg'
);

addEvent(
    'Self-Reliance Training',
    'April 10-12, 2024',
    'Build confidence and independence through practical skills.',
    'path/to/image.jpg'
);
```

### Updating Events

1. Edit the `events` array directly, OR
2. Call `addEvent()` again to add updates

### Checking Events Data

In browser console:

```javascript
window.getAppData().events
```

---

## 📧 Contact Form Management

### How Contact Form Works

1. User fills out form
2. Form validates (checks fields not empty)
3. Data is stored (currently in `localStorage`)
4. Success message displays

### Viewing Submissions

In browser console:

```javascript
window.getAppData().submissions
```

Returns all contact form submissions with:
- Name
- Email
- Subject
- Message
- Timestamp

### Future: Send Emails

To integrate email service:

1. Set up email API (SendGrid, Mailgun, AWS SES)
2. Update `simulateFormSubmission()` in `script.js`
3. Replace with actual API call
4. Test with form submission

### Example: EmailJS Integration

```javascript
// In script.js, replace simulateFormSubmission with:
async function sendEmailViaEmailJS(data) {
    const serviceID = 'YOUR_SERVICE_ID';
    const templateID = 'YOUR_TEMPLATE_ID';
    const userID = 'YOUR_USER_ID';
    
    await emailjs.send(serviceID, templateID, {
        to_email: 'essah.zulu@cs.unza.zm',
        from_name: data.name,
        from_email: data.email,
        subject: data.subject,
        message: data.message
    }, userID);
}
```

---

## 🔌 API Integration Guide

### Current State

- Team data: Hardcoded in `teamMembers` array
- Knowledge data: Hardcoded in `knowledgeTopics` array
- Events data: Hardcoded in `events` array
- Contact submissions: Stored in `localStorage`

### Future State (With Glooc API)

All data fetched from API, automatically updated.

### Integration Steps

#### Step 1: Add API Base URL

In `script.js`, update:

```javascript
const CONFIG = {
    API_BASE_URL: 'https://api.glooc.com/v1',  // Your API URL
    // ... rest of config
};
```

#### Step 2: Create Fetch Functions

```javascript
// Fetch team from API
async function fetchTeamFromAPI() {
    try {
        const response = await fetch(`${CONFIG.API_BASE_URL}/team`);
        const data = await response.json();
        teamMembers.length = 0;  // Clear old data
        teamMembers.push(...data);  // Add new data
        renderTeamMembers();  // Re-render
        console.log('✓ Team data updated from API');
    } catch (error) {
        console.error('Error fetching team:', error);
    }
}

// Fetch knowledge from API
async function fetchKnowledgeFromAPI() {
    try {
        const response = await fetch(`${CONFIG.API_BASE_URL}/knowledge`);
        const data = await response.json();
        knowledgeTopics.length = 0;
        knowledgeTopics.push(...data);
        renderKnowledgeTopics();
        console.log('✓ Knowledge data updated from API');
    } catch (error) {
        console.error('Error fetching knowledge:', error);
    }
}

// Fetch events from API
async function fetchEventsFromAPI() {
    try {
        const response = await fetch(`${CONFIG.API_BASE_URL}/events`);
        const data = await response.json();
        events.length = 0;
        events.push(...data);
        renderEvents();
        console.log('✓ Events data updated from API');
    } catch (error) {
        console.error('Error fetching events:', error);
    }
}
```

#### Step 3: Call Fetch Functions

In `initializeWebsite()`, add:

```javascript
async function initializeWebsite() {
    console.log('🚀 Initializing...');
    
    // Fetch from API instead of using hardcoded data
    // await fetchTeamFromAPI();
    // await fetchKnowledgeFromAPI();
    // await fetchEventsFromAPI();
    
    // Or keep hardcoded for now:
    renderTeamMembers();
    renderKnowledgeTopics();
    
    // ... rest of initialization
}
```

#### Step 4: Update Contact Form

Replace `simulateFormSubmission()` with:

```javascript
async function submitFormToAPI(data) {
    const response = await fetch(`${CONFIG.API_BASE_URL}/contact/messages`, {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify(data)
    });
    return response.json();
}
```

---

## 🛠️ Console Tools for Admins

Open browser console (F12) and use these commands:

### View All Data

```javascript
window.getAppData()
```

**Returns**:
- Config settings
- Team members
- Knowledge topics
- Events
- Form submissions

### Add Team Member Quickly

```javascript
window.quickAddTeamMember(
    'John Doe',
    'Developer',
    'Passionate about Python and web development',
    'john-photo.jpg'
)
```

### Add Knowledge Quickly

```javascript
window.quickAddKnowledge(
    'Python for Beginners',
    'Tech',
    'Learn the basics of Python programming'
)
```

### Add Event Quickly

```javascript
window.quickAddEvent(
    'JavaScript Workshop',
    'April 1, 2024',
    'Learn JavaScript fundamentals',
    'js-workshop.jpg'
)
```

### Toggle Events Visibility

```javascript
window.toggleEvents()  // On/Off
window.enableEventsSection()  // On
window.disableEventsSection()  // Off
```

### Check Events

```javascript
window.getAppData().events
```

### Check Submissions

```javascript
window.getAppData().submissions
```

### Clear Form Submissions

```javascript
localStorage.removeItem('tnl_form_submissions')
```

---

## 📊 Content Calendar

### Suggested Publishing Schedule

| Time | Content | Action |
|------|---------|--------|
| Week 1 | Add all team members | Edit `teamMembers` array |
| Week 2 | Add knowledge topics | Edit `knowledgeTopics` array |
| Week 3 | Prepare events | Add to `events` array, keep hidden |
| Week 4 | Review & test | Test all features |
| Week 5 | Enable events | Set `ENABLE_EVENTS = true` |
| Week 6 | Launch | Deploy to production |
| Ongoing | Monitor | Check submissions weekly |

---

## 🔐 Security Notes for Admins

1. **API Keys**: Never put in frontend code
   - Use environment variables
   - Or backend proxy

2. **Form Submissions**: Currently saved locally
   - Should be sent to backend in production
   - Add server-side validation
   - Sanitize all inputs

3. **Images**: Check file sizes
   - Optimize before uploading
   - Use format like JPG/WebP
   - Avoid huge images

4. **Backups**: Always backup `script.js`
   - Version control (Git)
   - Regular backups

---

## 🎨 Styling Changes (For Admins)

### Change Primary Color

In `styles.css`, find `:root` section:

```css
:root {
    --primary: #6366F1;          /* Change THIS color */
    --primary-dark: #4F46E5;     /* And this slightly darker */
    --primary-light: #818CF8;    /* And this lighter version */
    --accent: #EC4899;           /* Accent color */
}
```

### Change Fonts

In `index.html`, find font imports and update:

```html
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@400;600;700&display=swap" rel="stylesheet">
```

Then in CSS:

```css
--font-sans: 'YourFont', sans-serif;
```

---

## 📈 Analytics & Monitoring

### View Form Submissions

```javascript
// In console:
const submissions = window.getAppData().submissions;
console.table(submissions);
```

### Count by Date

```javascript
const today = new Date().toDateString();
const todaySubmissions = submissions.filter(s => 
    new Date(s.timestamp).toDateString() === today
).length;
console.log(`Submissions today: ${todaySubmissions}`);
```

### Export Submissions to CSV

```javascript
const submissions = window.getAppData().submissions;
const csv = 'Name,Email,Subject,Message,Date\n' +
    submissions.map(s => 
        `${s.name},${s.email},${s.subject},"${s.message}",${s.timestamp}`
    ).join('\n');

const link = document.createElement('a');
link.href = 'data:text/csv;charset=utf-8,' + encodeURIComponent(csv);
link.download = 'submissions.csv';
link.click();
```

---

## ✅ Weekly Admin Checklist

- [ ] Check form submissions
- [ ] Update team info if needed
- [ ] Add new knowledge topics
- [ ] Test all links work
- [ ] Verify images load
- [ ] Check mobile responsiveness
- [ ] Respond to contact form submissions

---

## 📞 Common Tasks

| Task | How To | Time |
|------|--------|------|
| Add team member | Edit `teamMembers` array | 2 min |
| Add knowledge topic | Edit `knowledgeTopics` array | 2 min |
| Add event | Call `addEvent()` | 2 min |
| Enable events | Set `ENABLE_EVENTS = true` | 1 min |
| Change colors | Edit `:root` in CSS | 5 min |
| View submissions | Console: `window.getAppData().submissions` | 1 min |
| Test new content | Refresh page, check rendering | 2 min |

---

## 🚀 Deploying Updates

### Simple Changes (Text/Data)

1. Edit `script.js`
2. Save file
3. Refresh page
4. Changes live immediately

### CSS Changes

1. Edit `styles.css`
2. Save file
3. Hard-refresh page (Ctrl+Shift+R)
4. Changes live immediately

### Deploying to Production

If hosted on GitHub/Netlify:

1. Edit files locally
2. `git add .`
3. `git commit -m "Update content"`
4. `git push`
5. Site auto-updates in seconds

---

## 💡 Pro Admin Tips

1. **Use Version Control**: Keep backups of changes
2. **Test First**: Check changes in browser before deploy
3. **Organize Images**: Put team photos in folder
4. **Update Regularly**: Fresh content keeps users engaged
5. **Monitor Forms**: Check submissions weekly
6. **Optimize Images**: Use tools like TinyPNG

---

## 🎓 Next Level: Advanced Features

### Add Search

```javascript
function searchKnowledge(query) {
    return knowledgeTopics.filter(t => 
        t.title.toLowerCase().includes(query.toLowerCase())
    );
}
```

### Add Filters

```javascript
function filterByCategory(category) {
    return knowledgeTopics.filter(t => t.category === category);
}
```

### Add Pagination

```javascript
function getPaginatedKnowledge(page, itemsPerPage) {
    const start = (page - 1) * itemsPerPage;
    const end = start + itemsPerPage;
    return knowledgeTopics.slice(start, end);
}
```

---

**You now have complete control over your website content without touching HTML!**

---

**Version**: 1.0.0  
**Last Updated**: 2024  
**For**: Admin/Developer Use
