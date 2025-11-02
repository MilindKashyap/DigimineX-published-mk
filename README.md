# DigiMine - Digital Mining Excellence Platform

A comprehensive web application for mining operations management, safety reporting, and shift handover systems.

## Features

- **User Authentication**: Login and signup system with role-based access (Worker/Supervisor)
- **Profile Management**: User profiles with employee information
- **Shift Handover**: Supervisors can create and assign shift handovers to workers
- **Safety Reports**: Comprehensive safety reporting system
- **Updates & Announcements**: Real-time updates and announcements
- **Holiday Calendar**: View and manage holiday schedules
- **Multi-language Support**: English and Hindi translation support via Google Translate
- **Mobile Responsive**: Fully optimized for mobile devices and tablets

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript
- **Backend**: Node.js with Express (for deployment)
- **Storage**: Browser LocalStorage (client-side data persistence)

## Getting Started

### Local Development

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

3. Open your browser and navigate to:
```
http://localhost:3000
```

### Deployment on Render

This project is ready for deployment on Render.com. Follow these steps:

1. **Push to GitHub**: Push your code to a GitHub repository

2. **Create New Web Service on Render**:
   - Go to Render Dashboard
   - Click "New +" → "Web Service"
   - Connect your GitHub repository
   - Select the repository

3. **Configure Build Settings**:
   - **Name**: digimine (or your preferred name)
   - **Environment**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Root Directory**: `.` (root)

4. **Environment Variables** (optional):
   - `NODE_ENV`: production
   - `PORT`: 3000 (or let Render assign automatically)

5. **Deploy**: Click "Create Web Service" and Render will deploy your application

The application will be available at: `https://your-app-name.onrender.com`

## Project Structure

```
digimine/
├── html/              # HTML pages
│   ├── index.html     # Main login/signup page
│   ├── page2.html     # User dashboard
│   ├── newlay.html    # Shift handover page
│   ├── new.html       # Safety reports page
│   ├── updates.html   # Updates page
│   └── holiday.html   # Holidays page
├── css/               # Stylesheets
│   ├── style.css      # Main styles
│   ├── page2.css      # Dashboard styles
│   ├── newlay.css     # Shift handover styles
│   ├── safety.css     # Safety reports styles
│   ├── updates.css    # Updates styles
│   └── holiday.css    # Holidays styles
├── js/                # JavaScript files
├── images/            # Image assets
├── server.js          # Express server for deployment
├── package.json       # Node.js dependencies
├── render.yaml        # Render deployment configuration
└── README.md          # This file
```

## Mobile Responsiveness

The application is fully responsive and optimized for:
- **Mobile phones** (320px - 480px)
- **Tablets** (481px - 768px)
- **Desktop** (769px and above)

All CSS files include comprehensive media queries for different screen sizes.

## User Roles

### Worker
- View assigned shift handovers
- Acknowledge shift handovers
- View safety reports and updates
- View holiday calendar

### Supervisor
- Create and assign shift handovers
- Manage safety reports
- View all handovers and delete them
- Access all worker features

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Notes

- All data is stored in browser LocalStorage
- Data persists between sessions
- Multi-language support requires internet connection for Google Translate API

## License

ISC

## Contact

For issues or questions, please open an issue in the repository.
