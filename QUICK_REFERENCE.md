# Hugli Printing Press - Quick Reference

## 🚀 Quick Start Commands

### Start the Application
```bash
# Terminal 1 - Backend
cd backend
node server.js

# Terminal 2 - Frontend  
cd frontend
npm start
```

### Access URLs
- **Customer Site**: http://localhost:3000
- **Admin Panel**: http://localhost:3000/admin/login
- **API Health**: http://localhost:5000/api/health

## 🔐 Login Credentials

### Admin Login
- **Email**: admin@hugli.com
- **Password**: admin123

### Test Customer
- **Email**: test@example.com
- **Password**: password123

## 🗄️ Database Commands

### Check Database Connection
```bash
mysql -u root -p
USE hugli_printing;
SHOW TABLES;
```

### Reset Database (if needed)
```bash
mysql -u root -p
DROP DATABASE hugli_printing;
CREATE DATABASE hugli_printing;
```

## 🐛 Common Issues & Solutions

### 1. "View Details" Pages Not Working
**Problem**: Order ID showing as NaN
**Solution**: Fixed in AdminOrders.js line 86
```javascript
// OLD (causes error):
order.id.toLowerCase()

// NEW (fixed):
order.id.toString().toLowerCase()
```

### 2. Server Not Starting
**Problem**: "Cannot find module" error
**Solution**: Make sure you're in the right directory
```bash
cd backend  # NOT just "cd hugli"
node server.js
```

### 3. Database Connection Issues
**Problem**: "Database initialization failed"
**Solution**: Check MySQL is running and credentials are correct
```bash
# Check if MySQL is running
netstat -an | findstr :3306

# Test connection
mysql -u root -p
```

### 4. Frontend Not Loading
**Problem**: React app not starting
**Solution**: Check if backend is running first
```bash
# Backend must be running on port 5000
netstat -an | findstr :5000

# Then start frontend
cd frontend
npm start
```

### 5. Mobile Toggle Button Not Visible (FIXED TODAY)
**Problem**: White hamburger menu invisible on white navbar
**Solution**: Changed color to gray in Header.css
```css
.hamburger span {
  background-color: #64748b; /* Changed from white */
}
```

### 6. Admin Contact Messages Layout (FIXED TODAY)
**Problem**: Card layout taking too much space
**Solution**: Converted to table format in AdminContacts.js
- Removed Actions column for cleaner display
- Added responsive table with horizontal scrolling
- Implemented status badges instead of dropdowns

## 🔍 Debugging Commands

### Check Server Status
```bash
# Check if backend is running
netstat -an | findstr :5000

# Check if frontend is running  
netstat -an | findstr :3000

# Check if MySQL is running
netstat -an | findstr :3306
```

### View Console Logs
1. **Backend**: Check terminal where `node server.js` is running
2. **Frontend**: Open browser console (F12 → Console tab)

### Test API Endpoints
```bash
# Test health endpoint
curl http://localhost:5000/api/health

# Test admin orders (requires auth token)
curl -H "Authorization: Bearer YOUR_TOKEN" http://localhost:5000/api/admin/orders
```

## 📁 Key Files to Remember

### Frontend
- `frontend/src/App.js` - Main routing
- `frontend/src/components/admin/AdminOrderDetails.js` - Order details page
- `frontend/src/components/admin/AdminUserDetails.js` - User details page
- `frontend/src/services/api.js` - API service layer

### Backend
- `backend/server.js` - Main server file
- `backend/routes/admin.js` - Admin API routes
- `backend/config/database.js` - Database configuration

## 🎯 Current Status
- ✅ **View Details Pages**: Fixed and working
- ✅ **Admin Panel**: Fully functional
- ✅ **User Authentication**: Working
- ✅ **Order Management**: Complete
- ✅ **Database**: Properly configured
- ✅ **UI/UX Redesign**: Complete (Today's session)
- ✅ **Admin Contact Messages**: Table format with status badges
- ✅ **Mobile Responsiveness**: Fixed toggle button visibility
- ✅ **Design System**: Light colors and compact layouts

## 🎨 **Today's Major Updates (Latest Session)**

### ✅ **UI/UX Redesign Completed**
1. **Compact Design System**
   - Reduced container sizes across all components
   - Simplified button designs with light colors
   - Updated footer to be more compact
   - Consistent spacing and typography

2. **Admin Contact Messages**
   - **Converted from cards to table format** for better organization
   - **Removed Actions column** for cleaner display
   - **Blue status buttons** for visual consistency
   - **Responsive table** with horizontal scrolling on mobile

3. **Admin Dashboard**
   - **Navbar-style button layout** in single row
   - **Compact header design** with reduced padding
   - **Side-by-side button arrangement** for better space usage

4. **Mobile Fixes**
   - **Fixed white toggle button** visibility on navbar
   - **Improved mobile menu** with proper contrast
   - **Responsive layouts** for all components

### 🔧 **Technical Changes Made**
- **AdminContacts.js**: Converted to table layout, removed actions column
- **AdminContacts.css**: Added table styles, removed unused CSS
- **AdminDashboard.css**: Updated to navbar-style layout
- **index.css**: Added global design system with light colors
- **Header.css**: Fixed mobile toggle button color
- **HomePage.css**: Reduced container sizes and simplified buttons
- **Login.css & AdminLogin.css**: Simplified button designs

## 🚨 If Something Breaks

### 1. Check Server Logs
Look at the terminal where `node server.js` is running for error messages.

### 2. Check Browser Console
Open F12 → Console tab to see JavaScript errors.

### 3. Restart Everything
```bash
# Stop all processes (Ctrl+C)
# Then restart:
cd backend && node server.js
cd frontend && npm start
```

### 4. Check Database
```bash
mysql -u root -p
USE hugli_printing;
SELECT COUNT(*) FROM orders;
SELECT COUNT(*) FROM users;
```

## 📞 Emergency Contacts
- **Project**: Hugli Printing Press
- **Last Working State**: View Details pages fixed
- **Database**: MySQL with auto-created tables
- **Ports**: Frontend (3000), Backend (5000), MySQL (3306)

---
*Keep this file handy for quick troubleshooting!*
