# VIP Limo Transportation Website

## Overview
This is a VIP Limo transportation website built as a static WordPress export with Node.js backend functionality. The website provides booking services for luxury vehicle transportation in the Boston area.

## Project Structure
- **Frontend**: Static WordPress site export served by Express.js
- **Backend**: Node.js/Express API server with SQLite database  
- **Database**: SQLite with vehicle fleet data and reservation system
- **Integration**: Google Maps API for distance calculation, Stripe for payments

## Key Features
- Vehicle booking system with real-time availability
- Distance and fare calculation using Google Maps API
- Database-driven fleet management
- Reservation management system
- Responsive design optimized for mobile and desktop

## Technical Setup
- **Server**: Express.js on port 5000 (0.0.0.0 binding for Replit)
- **Database**: SQLite with auto-initialization
- **API Routes**: `/api/calculate-distance`, `/api/get-available-vehicles`, `/api/create-reservation`
- **Cache Control**: Disabled for development (no-cache headers)

## Current Status
✅ Project successfully imported and configured for Replit environment
✅ Dependencies installed and server running
✅ Database initialized with vehicle fleet data
✅ Deployment configuration set to autoscale
✅ Website accessible and functional

## API Endpoints
- `POST /api/calculate-distance` - Calculate distance and time between locations
- `POST /api/get-available-vehicles` - Get available vehicles with pricing
- `POST /api/create-reservation` - Create new booking reservation
- `GET /api/reservations` - Get all reservations (admin)

## Environment Variables
- `GOOGLE_API_KEY` - Required for Google Maps distance calculation
- Database file: `reservations.db` (auto-created)

## Recent Changes (September 18, 2025)
- Imported GitHub repository and set up Replit environment
- Installed all Node.js dependencies
- Configured server for Replit hosting (port 5000, 0.0.0.0 binding)
- Set up autoscale deployment configuration
- Database tables initialized with vehicle fleet data
- Website fully functional with booking system operational