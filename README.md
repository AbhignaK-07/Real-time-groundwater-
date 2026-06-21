# AquaTrack - Real-time Groundwater Monitoring & Analysis Platform

A professional full-stack web application for real-time groundwater monitoring, analysis, and alerts across Indian cities.

## Project Overview

AquaTrack is an enterprise-grade groundwater monitoring system with:
- **Live Dashboard** - Real-time groundwater level tracking
- **Multi-City Monitoring** - 15 major Indian cities tracked
- **Advanced Search** - Query by city, state, or pincode
- **Alert System** - Critical groundwater warnings
- **Analytics & Reports** - Detailed trend analysis
- **Interactive Map** - Visual representation of water levels
- **Professional UI** - Dark blue enterprise theme

## Technology Stack

### Frontend
- **React 18** with Vite
- **React Router DOM** for navigation
- **Recharts** for data visualization
- **Axios** for API calls
- **CSS3** with custom variables

### Backend
- **Node.js** runtime
- **Express.js** server framework
- **CORS** enabled
- **Mock Database** with 15 cities

## Quick Start

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Frontend Setup

```bash
cd AquaTrack/frontend
npm install
npm run dev
```

Frontend runs on `http://localhost:3000`

### Backend Setup

```bash
cd AquaTrack/backend
npm install
npm run dev
```

Backend runs on `http://localhost:5000`

## Project Structure

```
AquaTrack/
├── frontend/
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   ├── pages/          # Page components
│   │   ├── styles/         # CSS files
│   │   ├── App.jsx         # Main app
│   │   └── main.jsx        # Entry point
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── README.md
├── backend/
│   ├── src/
│   │   ├── controllers/    # Business logic
│   │   ├── routes/         # API routes
│   │   ├── middleware/     # Middleware
│   │   └── server.js       # Main server
│   ├── data/               # Dataset
│   ├── package.json
│   └── README.md
└── README.md (this file)
```

## Features

### 1. Login & Authentication
- Username/password login
- Session management
- Protected routes
- Demo credentials: admin / password123

### 2. Dashboard
- Real-time statistics cards
- 24-hour water level trends chart
- Rainfall analysis
- Active alerts preview
- Quick navigation buttons

### 3. Search Functionality
- Filter by city (dropdown with all 15 cities)
- Filter by state
- Filter by pincode
- Detailed result cards with all information
- Real-time search results

### 4. Interactive Map
- Visualization of all 15 monitored cities
- Color-coded status indicators
- City clickable information
- Status legend
- City comparison list

### 5. Alert System
- Critical alerts (red)
- Low level alerts (yellow)
- Rainfall alerts (blue)
- Filterable by type
- Alert statistics dashboard

### 6. Reports & Analytics
- Monthly trend analysis
- City-wise comparison
- Rainfall analysis
- System statistics
- Summary reports

## Monitored Cities

1. **Hyderabad** (Telangana) - Moderate
2. **Chennai** (Tamil Nadu) - Critical
3. **Bangalore** (Karnataka) - Good
4. **Mumbai** (Maharashtra) - Low
5. **Delhi** (Delhi) - Low
6. **Pune** (Maharashtra) - Moderate
7. **Kolkata** (West Bengal) - Low
8. **Ahmedabad** (Gujarat) - Moderate
9. **Jaipur** (Rajasthan) - Critical
10. **Lucknow** (Uttar Pradesh) - Critical
11. **Bhopal** (Madhya Pradesh) - Good
12. **Kochi** (Kerala) - Good
13. **Visakhapatnam** (Andhra Pradesh) - Moderate
14. **Nagpur** (Maharashtra) - Moderate
15. **Patna** (Bihar) - Low

## API Endpoints

### Authentication
- `POST /api/auth/login` - Login
- `POST /api/auth/register` - Register
- `POST /api/auth/logout` - Logout

### Groundwater Data
- `GET /api/groundwater` - All data
- `GET /api/groundwater/city/:city` - By city
- `GET /api/groundwater/state/:state` - By state
- `GET /api/groundwater/pincode/:pincode` - By pincode
- `GET /api/groundwater/statistics` - Statistics

### Alerts
- `GET /api/alerts` - All alerts
- `GET /api/alerts/critical` - Critical only
- `POST /api/alerts` - Create alert

### Reports
- `GET /api/reports/monthly` - Monthly report
- `GET /api/reports/city-comparison` - City comparison
- `GET /api/reports/analytics` - Analytics summary

## Color Scheme

- **Primary Dark**: #0a0e27
- **Secondary Dark**: #111633
- **Tertiary Dark**: #1a1f3a
- **Accent Blue**: #2563eb
- **Light Blue**: #3b82f6
- **Text Primary**: #e0e0e0
- **Text Secondary**: #a0a0a0
- **Success**: #10b981
- **Warning**: #f59e0b
- **Danger**: #ef4444

## Design Features

- Dark blue professional theme
- Glassmorphism effects
- Smooth animations
- Hover effects on interactive elements
- Gradient backgrounds
- Shadow depths for layering
- Responsive grid layouts
- Mobile-friendly design

## Demo Credentials

**Username**: admin  
**Password**: password123

## Performance

- Frontend: Vite for fast development & build
- Backend: Express for lightweight server
- Mock data: No database overhead
- CORS enabled for cross-origin requests
- Responsive design for all screen sizes

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Future Enhancements

- MongoDB integration
- Real-time WebSocket updates
- User roles and permissions
- Data export (CSV, PDF)
- Email notifications
- Advanced filtering
- Data visualization improvements
- Mobile app

## Installation & Running

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd AquaTrack
   ```

2. **Install Frontend Dependencies**
   ```bash
   cd frontend
   npm install
   ```

3. **Install Backend Dependencies**
   ```bash
   cd ../backend
   npm install
   ```

4. **Start Backend Server**
   ```bash
   npm run dev
   # Backend runs on http://localhost:5000
   ```

5. **Start Frontend Server** (in new terminal)
   ```bash
   cd frontend
   npm run dev
   # Frontend runs on http://localhost:3000
   ```

6. **Access the Application**
   ```
   Open browser: http://localhost:3000
   Login with: admin / password123
   ```

## Documentation

See individual README.md files in:
- `frontend/README.md` - Frontend documentation
- `backend/README.md` - Backend API documentation

## License

MIT License - Feel free to use this project for learning and commercial purposes.

## Support

For issues, questions, or suggestions, please create an issue in the repository.

---

**AquaTrack** - Making groundwater monitoring accessible and actionable.
Built with ❤️ for water conservation.
