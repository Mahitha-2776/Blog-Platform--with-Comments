# Blog Platform Pro

A fully functional, multi-page blog platform built with vanilla HTML, CSS, and JavaScript. No frameworks, no backend, no build tools — just open `index.html` and go.

---

## Quick Start

1. Download and unzip `blog-platform.zip`
2. Open `index.html` in any modern browser
3. That's it — the app seeds demo data automatically on first load

**Demo login credentials**
```
Email:    john@example.com
Password: password123
```
Other demo accounts: `jane@example.com` and `mike@example.com` (same password)

---

## Project Structure

```
blog-platform/
│
├── index.html          # Home — post feed, hero, sidebar
├── login.html          # Sign in page
├── register.html       # Create account page
├── post.html           # Single post view + comments
├── create-post.html    # Post editor (create & edit)
├── dashboard.html      # User dashboard
│
├── css/
│   ├── style.css       # Global styles, nav, cards, layout
│   └── dashboard.css   # Dashboard-specific styles
│
├── js/
│   ├── storage.js      # LocalStorage database layer (CRUD)
│   ├── auth.js         # Session management, nav init, search, toast
│   ├── posts.js        # Home page rendering, pagination, likes
│   ├── comments.js     # Comment rendering and submission
│   └── dashboard.js    # Dashboard stats, chart, profile forms
│
└── assets/
    ├── images/         # Place your own images here
    └── icons/          # Place your own icons here
```

---

## Features

### Authentication
- Register with name, email, password
- Password strength meter on registration
- Login with email + password validation
- Session persists across page refreshes (LocalStorage)
- Logout from nav dropdown or dashboard

### Posts
- Create posts with title, category, excerpt, content, tags, status
- Write / Preview tab toggle in the editor
- Toolbar shortcuts for bold, italic, headings, lists, quotes
- Character counter and estimated read time
- Edit or delete your own posts
- Draft vs Published status
- 6 seed posts load automatically on first visit

### Home Feed
- Paginated post listing (5 per page)
- Filter by category via chip bar
- Live search with keyword highlighting
- Search results overlay with instant results

### Sidebar
- Category list with post counts
- Popular posts ranked by likes
- Tag cloud linking to search

### Post Detail
- Full post content with breadcrumb nav
- Like / unlike with live count
- Copy link to clipboard
- Comments — add and delete your own
- Related posts from the same category
- Author card with bio

### Dashboard
- Stats: total posts, likes, comments, published count
- 6-month activity bar chart
- Posts table with edit / delete actions
- Profile editor (name, bio, website)
- Password change form
- Separate sections: Overview, My Posts, Profile, Security

### UI & UX
- Dark mode toggle — persists via LocalStorage
- Responsive layout (desktop → tablet → mobile)
- Sticky navigation bar
- Scroll-to-top button
- Toast notifications (success / error)
- Dropdown user menu
- Empty states for no content
- CSS transitions and hover effects throughout

---

## How Data is Stored

Everything lives in the browser's `localStorage` under these keys:

| Key | Contents |
|-----|----------|
| `bp_users` | Array of user objects |
| `bp_posts` | Array of post objects |
| `bp_comments` | Array of comment objects |
| `bp_likes` | Object mapping post IDs → arrays of user IDs |
| `bp_session` | Currently logged-in user (id, name, email) |
| `bp_theme` | `"light"` or `"dark"` |

Data resets if you clear browser storage. There is no server — everything is local to your browser.

---

## Customisation

### Add a new category
1. In `storage.js`, add an entry to the `categoryEmoji()` map
2. In `posts.js`, add the category to the `cats` array in `renderCategories()`
3. In `style.css`, add a `.cat-yourcategory` colour rule
4. Add the option to the `<select>` in `create-post.html`

### Change posts per page
In `posts.js`, change the constant at the top:
```js
const POSTS_PER_PAGE = 5; // change to any number
```

### Change the colour scheme
All colours are CSS variables in `style.css` under `:root`. The primary purple is:
```css
--primary: #7C3AED;
```
Change this one value and the entire UI updates.

### Add real images to posts
The `post-card-img` div currently shows an emoji placeholder. To use real images, add an `imageUrl` field to the post object in `storage.js` and update the `renderPostCard()` function in `posts.js` to render an `<img>` tag instead of the emoji div.

---

## Browser Support

Works in all modern browsers: Chrome, Firefox, Safari, Edge. Requires JavaScript enabled. No Internet Explorer support.

---

## Limitations

- **Data is browser-local** — posts don't sync between devices or users
- **No real authentication** — passwords stored as plain text in localStorage (fine for demo/learning, not for production)
- **No image uploads** — post images are emoji placeholders unless you add your own URLs
- **Single user per browser** — multiple people can register, but they share the same localStorage

---

## Learning Notes

This project demonstrates:
- Modular vanilla JS without any framework
- LocalStorage as a simple client-side database
- CSS custom properties for consistent theming and dark mode
- Event delegation and DOM manipulation
- Form validation without libraries
- Responsive layout with CSS Grid and Flexbox
- Pagination, search filtering, and live UI updates

---

*Built with HTML, CSS, and vanilla JavaScript. No dependencies.*
