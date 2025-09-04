# Hugli Printing Press - Complete Setup Guide

This guide will help you set up the complete Hugli Printing Press web application with MySQL database backend.

## 🏗️ Project Structure

```
hugli/
├── frontend/          # React.js frontend application
├── backend/           # Express.js backend with MySQL
└── SETUP_GUIDE.md    # This setup guide
```

## 📋 Prerequisites

Before starting, make sure you have:

1. **Node.js** (v14 or higher) - [Download here](https://nodejs.org/)
2. **MySQL Server** (v8.0 or higher) - [Download here](https://dev.mysql.com/downloads/mysql/)
3. **Git** (optional) - [Download here](https://git-scm.com/)

## 🚀 Quick Setup

### Step 1: Install MySQL

1. **Download and install MySQL Server**
2. **Start MySQL service**
3. **Create a root user password** (remember this!)

### Step 2: Setup Backend

1. **Navigate to backend directory**:
   ```bash
   cd backend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure database connection**:
   
   Edit `config/database.js` and update the database credentials:
   ```javascript
   const pool = mysql.createPool({
     host: 'localhost',           // Your MySQL host
     user: 'root',                // Your MySQL username
     password: 'your_password',   // Your MySQL password
     database: 'hugli_printing_db', // Database name
     port: 3306                   // MySQL port
   });
   ```

4. **Setup database**:
   ```bash
   npm run setup
   ```

5. **Start backend server**:
   ```bash
   npm start
   ```

   The backend will run on `http://localhost:5000`

### Step 3: Setup Frontend

1. **Navigate to frontend directory**:
   ```bash
   cd frontend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start frontend development server**:
   ```bash
   npm start
   ```

   The frontend will run on `http://localhost:3000`

## 🔧 Detailed Configuration

### Database Configuration

#### Option 1: Direct Configuration
Edit `backend/config/database.js`:

```javascript
const pool = mysql.createPool({
  host: 'localhost',
  user: 'root',
  password: 'your_mysql_password',
  database: 'hugli_printing_db',
  port: 3306,
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0
});
```

#### Option 2: Environment Variables
Create `backend/.env` file:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=hugli_printing_db
DB_PORT=3306
PORT=5000
NODE_ENV=development
```

### Frontend Configuration

The frontend automatically connects to `http://localhost:5000` for the backend API.

To change the backend URL, create `frontend/.env`:

```env
REACT_APP_API_URL=http://localhost:5000/api
```

## 📊 Database Schema

The application uses the following MySQL tables:

### Products Table
- `id` - Primary key
- `name` - Product name
- `description` - Product description
- `category` - Product category
- `icon` - Emoji icon
- `image_url` - Product image URL
- `created_at` - Creation timestamp
- `updated_at` - Last update timestamp

### Orders Table
- `id` - Primary key (UUID)
- `customer_name` - Customer name
- `customer_email` - Customer email
- `customer_phone` - Customer phone
- `customer_company` - Customer company
- `total_amount` - Order total
- `status` - Order status (pending, processing, completed, cancelled)
- `created_at` - Creation timestamp
- `updated_at` - Last update timestamp

### Order Items Table
- `id` - Primary key
- `order_id` - Foreign key to orders table
- `product_name` - Product name
- `product_description` - Product description
- `product_icon` - Product icon
- `quantity` - Item quantity
- `options` - JSON object with product options
- `created_at` - Creation timestamp

### Contact Messages Table
- `id` - Primary key
- `name` - Contact name
- `email` - Contact email
- `phone` - Contact phone
- `company` - Contact company
- `subject` - Message subject
- `message` - Message content
- `service_type` - Type of service inquired about
- `status` - Message status (new, read, replied)
- `created_at` - Creation timestamp
- `updated_at` - Last update timestamp

## 🌐 API Endpoints

### Health Check
- **GET** `/api/health` - Check if the API is running

### Products
- **GET** `/api/products` - Get all products
- **GET** `/api/products/:id` - Get a specific product

### Orders
- **GET** `/api/orders` - Get all orders
- **GET** `/api/orders/:id` - Get a specific order
- **POST** `/api/orders` - Create a new order
- **PUT** `/api/orders/:id/status` - Update order status

### Contact
- **GET** `/api/contact` - Get all contact messages
- **POST** `/api/contact` - Submit a contact form
- **PUT** `/api/contact/:id/status` - Update contact message status

## 🧪 Testing the Application

### 1. Test Backend
Visit `http://localhost:5000/api/health` - you should see:
```json
{
  "message": "Hugli Printing Press API is running",
  "timestamp": "2024-01-01T00:00:00.000Z",
  "status": "healthy"
}
```

### 2. Test Frontend
Visit `http://localhost:3000` - you should see the Hugli Printing Press website.

### 3. Test Contact Form
1. Go to the Contact page
2. Fill out the contact form
3. Submit the form
4. Check the database for the new contact message

### 4. Test Order System
1. Go to Products page
2. Add items to cart
3. Go to Cart page
4. Click "Proceed to Checkout"
5. Fill out customer information
6. Submit the order
7. Check the database for the new order

## 🐛 Troubleshooting

### Backend Issues

#### Database Connection Failed
```
❌ MySQL database connection failed: ER_ACCESS_DENIED_ERROR
```
**Solution**: Check your MySQL credentials in `config/database.js`

#### Port Already in Use
```
Error: listen EADDRINUSE: address already in use :::5000
```
**Solution**: Change the port in `config/database.js` or kill the process using port 5000

#### Database Doesn't Exist
```
❌ Database initialization failed: ER_BAD_DB_ERROR
```
**Solution**: Run `npm run setup` to create the database and tables

### Frontend Issues

#### API Connection Failed
```
Failed to fetch
```
**Solution**: Make sure the backend is running on port 5000

#### CORS Errors
```
Access to fetch at 'http://localhost:5000' from origin 'http://localhost:3000' has been blocked by CORS policy
```
**Solution**: The backend already has CORS enabled, make sure it's running

### MySQL Issues

#### MySQL Service Not Running
**Windows**: Start MySQL service from Services
**macOS**: `brew services start mysql`
**Linux**: `sudo systemctl start mysql`

#### Permission Denied
```sql
GRANT ALL PRIVILEGES ON hugli_printing_db.* TO 'root'@'localhost';
FLUSH PRIVILEGES;
```

## 🚀 Production Deployment

### Backend Deployment
1. Set `NODE_ENV=production`
2. Use a production MySQL database
3. Set up proper environment variables
4. Use PM2 or similar process manager

### Frontend Deployment
1. Build the frontend: `npm run build`
2. Serve the build folder with a web server
3. Update API URL for production

## 📝 Development Commands

### Backend
```bash
npm start          # Start production server
npm run dev        # Start development server with nodemon
npm run setup      # Setup database tables and sample data
```

### Frontend
```bash
npm start          # Start development server
npm run build      # Build for production
npm test           # Run tests
```

## 🎯 Features

### ✅ Completed Features
- **Home Page** - Welcome section, services overview, about section
- **Services Page** - Detailed service information
- **Products Page** - Product catalog with categories
- **Product Detail Pages** - Individual product pages with options
- **Cart System** - Add/remove items, quantity management
- **Checkout System** - Order placement with customer information
- **Contact Form** - Customer inquiry submission
- **About Us Page** - Company information and Google Maps
- **MySQL Database** - Persistent data storage
- **RESTful API** - Complete backend API
- **Responsive Design** - Mobile-friendly interface
- **Notification System** - Success/error messages

### 🔄 Data Flow
1. **Frontend** → User interactions
2. **API Service** → HTTP requests to backend
3. **Backend** → Express.js server
4. **MySQL Database** → Data persistence
5. **Response** → Back to frontend

## 📞 Support

If you encounter any issues:

1. Check the troubleshooting section above
2. Verify all prerequisites are installed
3. Check the console for error messages
4. Ensure MySQL service is running
5. Verify database credentials

## 🎉 Success!

Once everything is set up, you should have:

- ✅ Frontend running on `http://localhost:3000`
- ✅ Backend running on `http://localhost:5000`
- ✅ MySQL database with sample data
- ✅ Working contact form
- ✅ Working order system
- ✅ Responsive design

Your Hugli Printing Press web application is now ready to use! 🚀
