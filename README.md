# Codexx - Professional Portfolio Platform

A premium, feature-rich portfolio website with an integrated admin dashboard for easy content management. Built with luxury gold theme and modern design principles.

## 🚀 Features

### 🎨 Modern Design
- **Luxury Gold Theme**: Premium Codexx branding with elegant gold accents
- **Responsive Design**: Perfect display on all devices (desktop, tablet, mobile)
- **Dark/Light Theme**: Toggle between themes with smooth transitions
- **Modern UI/UX**: Clean, professional interface with smooth animations
- **Bootstrap 5**: Latest Bootstrap framework for consistent styling

### 🛡️ Admin Dashboard
- **Secure Authentication**: Password-protected admin panel with session management
- **Content Management**: Easy-to-use interface for all portfolio sections
- **File Upload**: Secure image upload system with validation
- **Real-time Analytics**: Visitor tracking and message management
- **Responsive Admin Panel**: Mobile-friendly dashboard interface

### 📊 Portfolio Sections
- **Hero Section**: Professional introduction with profile photo and call-to-action
- **About Section**: Detailed personal/professional information
- **Skills Section**: Animated progress bars showing technical proficiencies
- **Projects Portfolio**: Showcase projects with images, descriptions, and links
- **Contact Section**: Professional contact form with message management
- **CV Generation**: Professional CV preview and PDF download functionality
- **Social Media Integration**: Links to all major social platforms

### 📈 Analytics & Tracking
- **Visitor Counter**: Real-time visitor tracking and analytics
- **Message Management**: Contact form submissions with read/unread status
- **Dashboard Statistics**: Overview of projects, skills, visitors, and messages

### 🔧 Technical Features
- **Flask Backend**: Python-based web framework
- **JSON Database**: Lightweight data storage solution
- **File Management**: Organized upload system for images
- **Security**: Input validation, secure file uploads, XSS protection
- **SEO Optimized**: Meta tags, structured data, and performance optimization

## 📋 Requirements

- Python 3.8+
- Flask
- Werkzeug
- WeasyPrint (for CV PDF generation)
- Modern web browser

## 🚀 Quick Start

### 1. Installation on Replit (Recommended)

This project is optimized for Replit deployment:
1. Fork this Repl
2. Click the Run button
3. Access your portfolio at the provided URL
4. Login to dashboard: `/dashboard/login`

Default credentials:
- **Username**: `admin`
- **Password**: `admin123`

> ⚠️ **Important**: Change the default password immediately after first login!

### 2. Local Installation

```bash
# Install dependencies
pip install flask werkzeug weasyprint

# Run the application
python app.py
```

Access at: http://localhost:5000

## 📖 Documentation

For complete documentation including setup guide, customization options, and troubleshooting:
**Visit `/documentation` route** after running the application.

## 🎯 Dashboard Sections

| Section | Purpose | Features |
|---------|---------|----------|
| **Home** | Dashboard overview | Statistics, quick actions, recent activity |
| **General** | Basic profile information | Name, title, description, profile photo |
| **About** | Detailed about section | Rich text editor, HTML support |
| **Skills** | Technical skills management | Add/remove skills, proficiency levels |
| **Projects** | Portfolio management | CRUD operations, image uploads, technology tags |
| **Contact** | Contact information | Email, phone, location management |
| **Social** | Social media links | LinkedIn, GitHub, Twitter, Instagram, etc. |
| **Messages** | Contact form messages | View, mark as read, delete messages |
| **CV Preview** | CV generation and download | Professional CV preview, PDF download |

## 📁 Project Structure

```
portfolio-admin-dashboard/
├── static/
│   ├── assets/
│   │   └── uploads/          # Uploaded images
│   ├── css/
│   │   └── style.css         # Main stylesheet
│   └── js/
│       └── script.js         # JavaScript functionality
├── templates/
│   ├── dashboard/            # Admin dashboard templates
│   ├── index.html           # Main portfolio template
│   └── 404.html             # Error page
├── app.py                   # Main Flask application
├── data.json               # Data storage
├── documentation.html      # Complete documentation
└── README.md              # This file
```

## 🔒 Security Features

- **Password Hashing**: Secure password storage with Werkzeug
- **Session Management**: Secure session handling
- **File Upload Validation**: Strict file type checking
- **XSS Protection**: Input sanitization
- **Secure Filenames**: Safe file naming conventions
- **Automatic Backups**: Data preservation (auto-cleanup of old backups)

## 🚀 Deployment on Replit

This portfolio is optimized for production deployment on Replit with:
- Gunicorn WSGI server
- Automatic scaling capabilities
- Built-in security features
- SSL/TLS support
- Zero configuration needed

Simply click Run and your portfolio is live!

## 🛠️ Configuration

### Environment Variables (Optional)

Create a `.env` file or set environment variables:

```
SESSION_SECRET=your-secure-random-secret-key
ADMIN_USERNAME=admin
ADMIN_PASSWORD=your-secure-password
FLASK_ENV=production
```

### File Uploads
- **Allowed formats**: PNG, JPG, JPEG, GIF, WebP
- **Upload directory**: `static/assets/uploads/`
- **Max file size**: 16MB
- **Recommended sizes**:
  - Profile images: 400x400px
  - Project images: 600x400px

## 🐛 Troubleshooting

**Images not displaying:**
- Check `static/assets/uploads/` directory permissions
- Verify file extensions are allowed
- Check browser console for 404 errors

**Can't login to dashboard:**
- Use default credentials: admin/admin123
- Clear browser cookies and cache
- Check SESSION_SECRET is set

**Documentation not loading:**
- Access via `/documentation` route
- Ensure documentation.html exists in root directory

For more detailed troubleshooting, visit the `/documentation` page.

## 📄 License

This project is open source and available under the MIT License.

## 🆘 Support

For support and questions:
1. Check the documentation at `/documentation`
2. Review the troubleshooting section
3. Check browser console for error messages

---

**Built with ❤️ using Flask, Bootstrap 5, and modern web technologies**

© 2025 Codexx. All rights reserved.