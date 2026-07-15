# Admin Dashboard UI

A modern, responsive admin dashboard with charts, analytics cards, and dark/light mode toggle.

## Features

- Responsive sidebar navigation
- Top bar with search and user profile
- Stats cards with key metrics
- Interactive charts (Revenue line chart, Category doughnut chart)
- Recent orders table
- Top products list
- Dark/Light mode toggle
- Mobile-responsive design
- Notification badges
- Animated elements

## Technologies Used

- HTML5
- CSS3 (Flexbox, Grid, Custom Properties)
- JavaScript (ES6+)
- Chart.js for data visualization
- Font Awesome icons

## Sections

1. **Sidebar**: Navigation with icons and badges
2. **Topbar**: Search, theme toggle, notifications, user profile
3. **Stats Cards**: Revenue, Orders, Customers, Conversion Rate
4. **Charts**: Revenue trend and Sales by category
5. **Recent Orders**: Table with order status
6. **Top Products**: Product list with sales data

## Features in Detail

### Dark/Light Mode
- Click the moon/sun icon to toggle
- Preference saved in localStorage
- Smooth transition between themes

### Responsive Design
- Desktop: Full sidebar and content
- Tablet: Collapsible sidebar
- Mobile: Hamburger menu, stacked cards

### Charts
- **Revenue Chart**: Line chart showing weekly revenue
- **Category Chart**: Doughnut chart showing sales distribution

## Setup

1. Open `index.html` in your browser
2. No build tools required
3. Chart.js is loaded from CDN

## Customization

- Modify color scheme in CSS variables
- Add more dashboard widgets
- Implement real API data
- Add user authentication
- Create additional pages

## Deployment

This is a static project that can be deployed to:
- **Vercel**: `vercel --prod`
- **Netlify**: Drag and drop the project folder
- **GitHub Pages**: Push to a repository and enable Pages
