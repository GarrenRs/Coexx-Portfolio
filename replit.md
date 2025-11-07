# Codexx Portfolio Platform

## Overview
A professional portfolio website with an integrated admin dashboard for managing content. Built with Flask (Python), featuring a luxury gold theme, modern design, and comprehensive content management capabilities.

**Created**: November 6, 2025
**Status**: Fully operational in Replit environment

## Project Structure
```
portfolio-admin-dashboard/
├── app.py                      # Main Flask application
├── data.json                   # Portfolio data storage
├── pyproject.toml             # Python dependencies
├── static/                    # Static assets
│   ├── css/style.css         # Main stylesheet
│   ├── js/script.js          # Frontend JavaScript
│   └── assets/uploads/       # User-uploaded images
├── templates/                 # HTML templates
│   ├── index.html            # Main portfolio page
│   ├── dashboard/            # Admin dashboard templates
│   └── error pages           # 404, 500
└── documentation.html         # Complete documentation
```

## Features
- **Portfolio Display**: Hero section, about, skills, projects showcase, contact form
- **Admin Dashboard**: Secure login, content management, file uploads, analytics
- **Client Management**: Full CRUD operations for client tracking with project status, pricing, and conversion from messages
- **CV Generation**: Professional CV preview and PDF download
- **Visitor Tracking**: Real-time analytics and visitor counter
- **Message Management**: Contact form submissions with read/unread status, convert to client
- **Security**: Password hashing, session management, file upload validation

## Technology Stack
- **Backend**: Flask 3.1.1 (Python 3.11)
- **Templating**: Jinja2
- **Styling**: Bootstrap 5, Custom CSS
- **PDF Generation**: WeasyPrint
- **Authentication**: Flask sessions with Werkzeug password hashing
- **Data Storage**: JSON file-based storage

## Setup & Configuration

### Workflow
- **Name**: flask-app
- **Command**: `python app.py`
- **Port**: 5000 (webview)
- **Type**: Web application with frontend

### Dependencies
All dependencies are managed via `pyproject.toml` and installed using `uv`:
- flask, werkzeug, weasyprint
- gunicorn (for production deployment)
- flask-sqlalchemy, psycopg2-binary (available if needed)
- flask-login, flask-dance, oauthlib, pyjwt

### Environment Variables
- `SESSION_SECRET`: Flask session secret key (optional, defaults to dev key)
- `ADMIN_USERNAME`: Admin username (default: admin)
- `ADMIN_PASSWORD`: Admin password (default: admin123)
- `FLASK_ENV`: Set to 'production' for production mode

### Admin Access
- **Login URL**: `/dashboard/login`
- **Default Username**: admin
- **Default Password**: admin123
- **Important**: Change the default password immediately after first login!

## Key Routes
- `/` - Main portfolio page
- `/dashboard` - Admin dashboard (requires login)
- `/dashboard/general` - Edit profile information
- `/dashboard/projects` - Manage projects
- `/dashboard/clients` - Manage clients and projects
- `/dashboard/messages` - View contact messages
- `/cv-preview` - Preview CV
- `/download-cv` - Download CV as PDF
- `/documentation` - Complete documentation

## Data Management
- **Storage**: `data.json` file in root directory
- **Backups**: Automatic backups created on each save (keeps last 5)
- **Upload Directory**: `static/assets/uploads/`
- **Allowed File Types**: png, jpg, jpeg, gif, webp (max 16MB)

## Security Features
- Password hashing with Werkzeug
- Session-based authentication
- File upload validation and sanitization
- Secure filename handling
- XSS protection through Jinja2 auto-escaping
- CSRF protection via Flask sessions

## Recent Changes
- **Nov 7, 2025**: Client Management System Added
  - Added comprehensive client management with full CRUD operations
  - Implemented client statistics dashboard (total, active, completed, revenue)
  - Created client tracking with status management (Pending, Active, On Hold, Completed)
  - Added project price and deadline tracking
  - Implemented "Convert to Client" feature from messages
  - Updated navigation with Clients section and active project badge
  - All client templates follow luxury gold theme design
  - Full integration with existing dashboard architecture

- **Nov 6, 2025**: GitHub Import Setup Completed
  - Installed all Python dependencies (Flask, Werkzeug, WeasyPrint, Gunicorn, etc.)
  - Configured workflow 'flask-app' for port 5000 webview
  - Created .gitignore for Python project
  - Configured deployment with Gunicorn for autoscale
  - Verified application runs successfully on port 5000
  - All features operational (portfolio, dashboard, CV generation, file uploads)
  - Application ready for use and deployment

## Development Notes
- Uses JSON file storage (no database required for basic operation)
- Flask development server runs on 0.0.0.0:5000
- WeasyPrint handles PDF generation for CV downloads
- Bootstrap 5 provides responsive design framework
- Custom JavaScript handles theme toggling and animations

## Production Deployment
For production deployment on Replit:
- Uses Gunicorn WSGI server (already configured in dependencies)
- Deployment configuration uses autoscale for stateless operation
- All static assets served from `/static` directory
- Session cookies configured for security (HTTPS, HttpOnly, SameSite)

## Troubleshooting
- **Images not displaying**: Check upload directory permissions and file paths
- **Can't login**: Use default credentials admin/admin123, clear browser cache
- **PDF generation fails**: Ensure WeasyPrint is installed (already in dependencies)
- **Port conflicts**: Application is configured for port 5000 only

## User Preferences
- N/A (fresh import)
