# DERLINH Farm Management System

## Overview
A farm management system for managing cattle records, health information, and sales tracking. Built with Node.js/Express backend and vanilla JavaScript frontend.

## Project Structure
- `server/` - Express.js backend server
  - `index.js` - Main server file with API endpoints
  - `data/` - JSON file storage for cattle, sales, and deleted records
- `images/` - Farm and cattle images for the website
- Root directory - Frontend HTML pages
  - `index.html` - Dashboard with PIN authentication
  - `add.html` - Add/edit cattle records
  - `records.html` - View and search cattle records
  - `sales.html` - Sales tracking
  - `deleted.html` - Deleted records audit log

## Recent Changes
- **2025-10-17**: Initial Replit setup and feature enhancements
  - Configured server to run on port 5000 (Replit requirement)
  - Updated server to bind to 0.0.0.0 for public access
  - Fixed static file serving path
  - Installed Node.js dependencies
  - Created workflow for server
  - Added professional farm images to dashboard
  - **Security Enhancement**: Implemented session-based PIN authentication
    - Navigation links are blocked until PIN is entered
    - All pages (add, records, sales, deleted) redirect to dashboard if no PIN is stored
    - PIN persists across page refreshes during the same session
    - PIN is cleared only when the browser tab/window is closed
    - No access to any page without entering the correct PIN first
  - **PIN Management**: Added secure PIN change functionality
    - Users can change PIN by entering old PIN, new PIN, and confirmation
    - PIN change endpoint protected with authentication
    - PIN stored in file system (server/data/pin.json)
  - **Location Tracking**: Added location field to cattle records
    - Location field required when adding/editing cattle
    - Search functionality filters by location (e.g., "Tsumeb")
    - Location included in CSV export
  - **Statistics Dashboard**: Added farm statistics display
    - Shows total cattle count on dashboard
    - Real-time updates via /api/stats endpoint

## Technology Stack
- **Backend**: Node.js, Express.js
- **Frontend**: HTML, CSS, Vanilla JavaScript
- **Storage**: File-based JSON storage
- **Authentication**: PIN-based (968100)

## Features
- Cattle record management (add, edit, delete)
- Photo upload support (base64 encoding)
- Sales tracking
- Search functionality
- CSV export
- Deleted records audit trail
- PIN-protected write operations

## Environment
- Port: 5000 (configured for Replit)
- Host: 0.0.0.0
- Data storage: `server/data/*.json`
