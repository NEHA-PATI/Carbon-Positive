# Admin Dashboard

A modern, responsive admin dashboard built with React, featuring a comprehensive set of management tools and analytics.

## Features

- **Modern UI/UX**: Clean, professional design with vibrant colors and smooth animations
- **Responsive Design**: Fully responsive layout that works on all device sizes
- **React Router**: Client-side routing for seamless navigation
- **Component Library**: Custom UI components built with Tailwind CSS
- **Charts & Analytics**: Interactive charts using Recharts
- **Real-time Updates**: Live data updates and status indicators
- **Dark Mode Support**: Automatic dark mode detection and styling

## Dashboard Sections

### 1. Overview
- Platform growth metrics
- CO₂ reduction tracking
- User distribution charts
- System metrics and alerts
- Quick action buttons

### 2. Users Management
- User listing with search and filters
- User approval workflows
- KYC status tracking
- User activity monitoring

### 3. Assets Management
- Asset verification system
- Carbon credit tracking
- Asset performance metrics
- Verification workflows

### 4. Marketplace
- Transaction monitoring
- Dispute management
- Market analytics
- Listing management

### 5. Community
- Content moderation
- User engagement metrics
- Community guidelines
- Flagged content management

### 6. Analytics
- Comprehensive data visualization
- Performance metrics
- Trend analysis
- Custom reports

### 7. Support
- Ticket management system
- Knowledge base
- User support tools
- Response tracking

### 8. Configuration
- System settings
- User permissions
- Platform configuration
- Integration settings

### 9. Security
- Security monitoring
- Access control
- Audit logs
- Threat detection

## Technology Stack

- **React 19**: Latest React with hooks and modern patterns
- **React Router DOM**: Client-side routing
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide React**: Beautiful icon library
- **Recharts**: Chart library for data visualization
- **Vite**: Fast build tool and development server

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── basic-ui.jsx    # Core UI components (Button, Card, etc.)
│   ├── Overview.jsx    # Dashboard overview component
│   ├── AdminUsers.jsx  # User management component
│   ├── Assets.jsx      # Asset management component
│   ├── Marketplace.jsx # Marketplace component
│   ├── Community.jsx   # Community management component
│   ├── Analytics.jsx   # Analytics and charts component
│   ├── Support.jsx     # Support system component
│   ├── Configuration.jsx # Configuration component
│   └── Security.jsx    # Security monitoring component
├── pages/              # Page components
│   └── AdminDashboard.jsx # Main dashboard layout
├── lib/                # Utility functions
│   └── utils.js        # Helper functions
├── App.jsx             # Main app component with routing
├── main.jsx            # App entry point
├── index.css           # Global styles and Tailwind imports
└── App.css             # App-specific styles
```

## Routing

The application uses React Router for navigation:

- `/` → Redirects to `/admin`
- `/admin` → Redirects to `/admin/overview`
- `/admin/overview` → Dashboard overview
- `/admin/users` → User management
- `/admin/assets` → Asset management
- `/admin/marketplace` → Marketplace
- `/admin/community` → Community management
- `/admin/analytics` → Analytics
- `/admin/support` → Support system
- `/admin/configuration` → Configuration
- `/admin/security` → Security monitoring

## Styling

The project uses a combination of:

- **Tailwind CSS**: For utility classes and responsive design
- **Custom CSS**: For complex animations and component-specific styles
- **CSS Variables**: For consistent theming and color management

### Color Palette

- **Primary**: Emerald green (#10b981) - Success, growth, positive actions
- **Secondary**: Blue (#3b82f6) - Information, links, secondary actions
- **Accent**: Amber (#f59e0b) - Warnings, highlights, attention
- **Danger**: Red (#ef4444) - Errors, destructive actions, alerts

## Components

### Basic UI Components

- `Button`: Multiple variants (primary, secondary, outline, etc.)
- `Card`: Container component with hover effects
- `Badge`: Status indicators and labels
- `Input`: Form input fields
- `Table`: Data tables with sorting and filtering
- `Dialog`: Modal dialogs
- `Tabs`: Tab navigation
- `Progress`: Progress bars and indicators

### Chart Components

- Line charts for trends
- Area charts for cumulative data
- Bar charts for comparisons
- Pie charts for distributions
- Responsive chart containers

## Responsive Design

The dashboard is fully responsive with breakpoints:

- **Desktop**: Full layout with all features
- **Tablet**: Adjusted grid layouts and navigation
- **Mobile**: Stacked layouts and mobile-optimized navigation

## Performance

- **Code Splitting**: Routes are code-split for faster loading
- **Lazy Loading**: Components load on demand
- **Optimized Images**: SVG icons for crisp display at any size
- **Efficient Animations**: CSS-based animations for smooth performance

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions, please open an issue in the repository.
