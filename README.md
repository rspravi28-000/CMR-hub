# College Media Hub - Frontend

A modern React application for the College Media Hub, a long-term digital media platform for a technical college.

## Quick Start

### Prerequisites
- Node.js >= 16.0.0
- npm >= 8.0.0

### Installation

```bash
# Install dependencies
npm install

# Create .env.local from template
cp .env.example .env.local

# Edit .env.local with your configuration
nano .env.local
```

### Development

```bash
# Start development server
npm run dev

# The app will open at http://localhost:5173
```

### Build for Production

```bash
# Build the app
npm run build

# Preview production build locally
npm run preview
```

## Project Structure

```
frontend/
├── public/
│   ├── index.html          # HTML entry point
│   └── favicon.ico
│
├── src/
│   ├── components/         # Reusable UI components
│   │   ├── Navbar.jsx      # Main navigation
│   │   ├── Footer.jsx      # Site footer
│   │   ├── PostCard.jsx    # Post display card
│   │   ├── EventCard.jsx   # Event display card
│   │   ├── GalleryGrid.jsx # Photo/video gallery
│   │   ├── SearchBar.jsx   # Search functionality
│   │   └── YearFilter.jsx  # Archive year filter
│   │
│   ├── pages/              # Page components (one per route)
│   │   ├── Home.jsx        # Landing page
│   │   ├── News.jsx        # News listing
│   │   ├── Events.jsx      # Events listing
│   │   ├── Blogs.jsx       # Blog articles
│   │   ├── Gallery.jsx     # Photo/video gallery
│   │   ├── Archive.jsx     # Searchable archive
│   │   ├── PostDetail.jsx  # Single post view
│   │   ├── Login.jsx       # Authentication
│   │   └── AdminDashboard.jsx # Admin panel
│   │
│   ├── context/            # Global state management
│   │   ├── AuthContext.jsx     # User authentication
│   │   └── ThemeContext.jsx    # Light/dark mode
│   │
│   ├── hooks/              # Custom React hooks
│   │   ├── useAuth.js      # Authentication hook
│   │   ├── usePosts.js     # Posts data fetching
│   │   └── useArchive.js   # Archive data fetching
│   │
│   ├── utils/              # Utility functions
│   │   ├── api.js          # Axios HTTP client
│   │   └── formatDate.js   # Date formatting utilities
│   │
│   ├── styles/             # CSS and styling
│   │   ├── global.css      # Global styles
│   │   └── variables.css   # CSS custom properties
│   │
│   ├── App.jsx             # Main app component
│   ├── main.jsx            # React entry point
│   └── routes.jsx          # Route definitions
│
├── .env.example            # Environment variables template
├── .gitignore              # Git ignore rules
├── package.json            # Dependencies and scripts
├── vite.config.js          # Vite build configuration
├── tailwind.config.js      # Tailwind CSS configuration
├── postcss.config.js       # PostCSS configuration
└── README.md               # This file
```

## Key Features

### User Experience
- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **Dark Mode**: System preference detection with manual override
- **Accessibility**: WCAG 2.1 compliant with ARIA labels
- **Performance**: Lazy loading, code splitting, optimized images

### Content Management
- **Posts**: News, blogs, and announcements
- **Events**: Calendar view with event details
- **Gallery**: Photo and video hosting with lightbox
- **Archive**: Full searchable archive with year filtering

### Authentication
- **JWT Authentication**: Secure token-based auth
- **Role-Based Access**: Admin, Editor, and Viewer roles
- **Protected Routes**: Admin panel accessible only to authorized users
- **Session Persistence**: Remember login across page refreshes

### Architecture
- **Context API**: Global state for auth and theme
- **Custom Hooks**: Reusable data fetching logic
- **Component-Based**: Modular, maintainable structure
- **API Integration**: Axios with interceptors for secure requests

## Environment Variables

Create a `.env.local` file based on `.env.example`:

```env
VITE_API_BASE_URL=http://localhost:3000/api/v1
VITE_COLLEGE_NAME=Technical College
VITE_COLLEGE_ID=college001
VITE_AWS_S3_BUCKET=college-media-hub-storage
```

## Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
npm run lint     # Lint code (ESLint)
```

## Technologies

- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **React Router v6** - Client-side routing
- **Axios** - HTTP client
- **Tailwind CSS** - Utility-first CSS framework
- **date-fns** - Date manipulation
- **PropTypes** - Runtime type checking

## Styling

This project uses **Tailwind CSS** for styling. All custom colors, spacing, and design tokens are defined in:
- `tailwind.config.js` - Tailwind configuration
- `src/styles/variables.css` - CSS custom properties
- `src/styles/global.css` - Global styles and resets

### Color Palette

- **Primary**: Deep Blue (#1e40af) - College branding
- **Secondary**: Orange (#f97316) - Accent color
- **Neutral**: Gray scale for backgrounds and text
- **Status**: Green (success), Red (error), Blue (info), Orange (warning)

## API Integration

The frontend communicates with the backend via REST API at `/api/v1`:

- **Posts**: `GET /api/v1/posts`, `POST /api/v1/posts`
- **Events**: `GET /api/v1/events`, `POST /api/v1/events`
- **Archive**: `GET /api/v1/archive`, `GET /api/v1/archive/years`
- **Auth**: `POST /api/v1/auth/login`, `POST /api/v1/auth/logout`

See backend documentation for full API reference.

## Security

- **JWT Tokens**: Stored in httpOnly cookies (preferred) or localStorage
- **HTTPS Only**: Recommended for production
- **XSS Protection**: React's built-in protections
- **CORS**: Configured on backend for secure cross-origin requests
- **Input Validation**: Client-side validation with server verification

## Performance

- **Code Splitting**: Route-based lazy loading
- **Image Optimization**: Lazy loading with native `loading="lazy"`
- **Bundle Size**: Optimized with Vite's tree-shaking
- **Caching**: Browser caching + API response caching strategy

## Development Tips

### Debugging
- Use React DevTools browser extension
- Check console for API errors and warnings
- Use network tab to inspect API calls

### Component Development
- Create new components in `src/components/`
- Use PropTypes for prop validation
- Include JSDoc comments for component documentation

### Data Fetching
- Use `usePosts()` hook for general content
- Use `useArchive()` hook for archived content
- Use `useAuth()` hook for authentication state

## Building for Production

```bash
# Build optimized production bundle
npm run build

# Output goes to dist/ directory
# Deploy dist/ to Vercel or your hosting provider
```

## Deployment

This app is designed to deploy to **Vercel**:

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy to Vercel
vercel deploy
```

Or connect GitHub repository to Vercel for automatic deployments.

## Troubleshooting

### Port Already in Use
```bash
# Change port in development
npm run dev -- --port 3000
```

### Tailwind Styles Not Loading
- Clear cache: `rm -rf node_modules/.cache`
- Rebuild: `npm run build`

### API Connection Issues
- Check `VITE_API_BASE_URL` in `.env.local`
- Ensure backend is running
- Check browser console for CORS errors

## Support & Contribution

For issues or questions:
1. Check existing GitHub issues
2. Create new issue with detailed description
3. Follow code style guidelines (ESLint)

## License

MIT - See LICENSE file for details

## Long-Term Maintenance

This application is designed for **80+ year lifespan**:

- **Open Formats**: All data stored in universally readable formats
- **Documentation**: Comprehensive guides for future maintainers
- **No Custom Dependencies**: Minimal use of deprecated packages
- **Handover Guide**: Instructions for next generation of students

See `/docs/HANDOVER_GUIDE.md` for details on maintaining this project.

---

**Last Updated**: 2026-03-28  
**Version**: 1.0.0  
**Maintainer**: College Media Hub Team
