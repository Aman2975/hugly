# Hugli Printing Press - Deployment Guide

## 🚀 Hosting Options Overview

### **Recommended Hosting Services:**
1. **Vercel** (Frontend) + **Railway/Render** (Backend) - Easiest
2. **Netlify** (Frontend) + **Heroku** (Backend) - Popular
3. **DigitalOcean** (Full Stack) - More Control
4. **AWS** (Full Stack) - Enterprise Level

---

## 🎯 **Option 1: Vercel + Railway (Recommended - Easiest)**

### **Step 1: Prepare Your Code**

#### **Frontend Preparation:**
```bash
# In your frontend directory
cd frontend

# Create environment file
echo "REACT_APP_API_URL=https://your-backend-url.railway.app/api" > .env.production

# Build the project
npm run build
```

#### **Backend Preparation:**
```bash
# In your backend directory
cd backend

# Create environment file
echo "NODE_ENV=production" > .env
echo "PORT=5000" >> .env
echo "DB_HOST=your-mysql-host" >> .env
echo "DB_USER=your-mysql-user" >> .env
echo "DB_PASSWORD=your-mysql-password" >> .env
echo "DB_NAME=hugli_printing" >> .env
echo "JWT_SECRET=your-super-secret-jwt-key" >> .env
```

### **Step 2: Deploy Backend to Railway**

1. **Go to [Railway.app](https://railway.app)**
2. **Sign up/Login** with GitHub
3. **Click "New Project"** → **"Deploy from GitHub repo"**
4. **Select your repository** and choose the `backend` folder
5. **Add Environment Variables:**
   ```
   NODE_ENV=production
   PORT=5000
   DB_HOST=your-mysql-host
   DB_USER=your-mysql-user
   DB_PASSWORD=your-mysql-password
   DB_NAME=hugli_printing
   JWT_SECRET=your-super-secret-jwt-key
   ```
6. **Deploy** - Railway will automatically build and deploy
7. **Copy the deployment URL** (e.g., `https://your-app.railway.app`)

### **Step 3: Deploy Frontend to Vercel**

1. **Go to [Vercel.com](https://vercel.com)**
2. **Sign up/Login** with GitHub
3. **Click "New Project"** → **Import your repository**
4. **Configure:**
   - **Framework Preset:** Create React App
   - **Root Directory:** `frontend`
   - **Environment Variables:**
     ```
     REACT_APP_API_URL=https://your-backend-url.railway.app/api
     ```
5. **Deploy** - Vercel will automatically build and deploy
6. **Your site will be live** at `https://your-app.vercel.app`

---

## 🎯 **Option 2: Netlify + Heroku**

### **Step 1: Deploy Backend to Heroku**

1. **Install Heroku CLI** from [heroku.com](https://devcenter.heroku.com/articles/heroku-cli)
2. **Login to Heroku:**
   ```bash
   heroku login
   ```
3. **Create Heroku App:**
   ```bash
   cd backend
   heroku create your-app-name-backend
   ```
4. **Add MySQL Database:**
   ```bash
   heroku addons:create jawsdb:kitefin
   ```
5. **Set Environment Variables:**
   ```bash
   heroku config:set NODE_ENV=production
   heroku config:set JWT_SECRET=your-super-secret-jwt-key
   ```
6. **Deploy:**
   ```bash
   git add .
   git commit -m "Deploy to Heroku"
   git push heroku main
   ```

### **Step 2: Deploy Frontend to Netlify**

1. **Go to [Netlify.com](https://netlify.com)**
2. **Sign up/Login** with GitHub
3. **Click "New site from Git"** → **Choose your repository**
4. **Configure:**
   - **Base directory:** `frontend`
   - **Build command:** `npm run build`
   - **Publish directory:** `frontend/build`
   - **Environment Variables:**
     ```
     REACT_APP_API_URL=https://your-app-name-backend.herokuapp.com/api
     ```
5. **Deploy** - Netlify will automatically build and deploy

---

## 🎯 **Option 3: DigitalOcean (Full Stack)**

### **Step 1: Create DigitalOcean Droplet**

1. **Go to [DigitalOcean.com](https://digitalocean.com)**
2. **Create Droplet:**
   - **Image:** Ubuntu 20.04 LTS
   - **Size:** Basic $12/month (2GB RAM)
   - **Region:** Choose closest to your users
3. **Connect via SSH:**
   ```bash
   ssh root@your-droplet-ip
   ```

### **Step 2: Install Required Software**

```bash
# Update system
apt update && apt upgrade -y

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
apt-get install -y nodejs

# Install MySQL
apt install mysql-server -y

# Install Nginx
apt install nginx -y

# Install PM2 (Process Manager)
npm install -g pm2
```

### **Step 3: Setup Database**

```bash
# Secure MySQL installation
mysql_secure_installation

# Create database
mysql -u root -p
CREATE DATABASE hugli_printing;
CREATE USER 'hugli_user'@'localhost' IDENTIFIED BY 'your-secure-password';
GRANT ALL PRIVILEGES ON hugli_printing.* TO 'hugli_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### **Step 4: Deploy Application**

```bash
# Clone your repository
git clone https://github.com/yourusername/hugli-printing.git
cd hugli-printing

# Setup Backend
cd backend
npm install
cp .env.example .env
# Edit .env with your database credentials
npm start

# Setup Frontend
cd ../frontend
npm install
npm run build

# Copy build files to Nginx
cp -r build/* /var/www/html/
```

### **Step 5: Configure Nginx**

```bash
# Create Nginx configuration
nano /etc/nginx/sites-available/hugli-printing

# Add this configuration:
server {
    listen 80;
    server_name your-domain.com;
    
    # Frontend
    location / {
        root /var/www/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }
    
    # Backend API
    location /api {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}

# Enable the site
ln -s /etc/nginx/sites-available/hugli-printing /etc/nginx/sites-enabled/
nginx -t
systemctl restart nginx
```

---

## 🎯 **Option 4: AWS (Enterprise Level)**

### **Step 1: AWS Setup**

1. **Create AWS Account** at [aws.amazon.com](https://aws.amazon.com)
2. **Create RDS MySQL Database:**
   - Go to RDS → Create Database
   - Choose MySQL
   - Set database name: `hugli_printing`
   - Set master username and password
   - Choose appropriate instance size

### **Step 2: Deploy Backend to AWS Elastic Beanstalk**

1. **Install AWS CLI** and **EB CLI**
2. **Initialize Elastic Beanstalk:**
   ```bash
   cd backend
   eb init
   eb create production
   ```
3. **Set Environment Variables:**
   ```bash
   eb setenv NODE_ENV=production
   eb setenv DB_HOST=your-rds-endpoint
   eb setenv DB_USER=your-db-user
   eb setenv DB_PASSWORD=your-db-password
   eb setenv DB_NAME=hugli_printing
   eb setenv JWT_SECRET=your-jwt-secret
   ```
4. **Deploy:**
   ```bash
   eb deploy
   ```

### **Step 3: Deploy Frontend to AWS S3 + CloudFront**

1. **Create S3 Bucket** for static hosting
2. **Upload build files:**
   ```bash
   cd frontend
   npm run build
   aws s3 sync build/ s3://your-bucket-name
   ```
3. **Setup CloudFront** for CDN and custom domain

---

## 🔧 **Environment Variables Reference**

### **Backend (.env):**
```env
NODE_ENV=production
PORT=5000
DB_HOST=your-mysql-host
DB_USER=your-mysql-user
DB_PASSWORD=your-mysql-password
DB_NAME=hugli_printing
JWT_SECRET=your-super-secret-jwt-key-here
```

### **Frontend (.env.production):**
```env
REACT_APP_API_URL=https://your-backend-url.com/api
```

---

## 🗄️ **Database Setup for Production**

### **MySQL Database Schema:**
```sql
-- Run these commands in your production database
CREATE DATABASE hugli_printing;
USE hugli_printing;

-- Users table
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    company VARCHAR(255),
    role ENUM('user', 'admin') DEFAULT 'user',
    status ENUM('active', 'inactive') DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP NULL
);

-- Orders table
CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    customer_name VARCHAR(255) NOT NULL,
    customer_email VARCHAR(255) NOT NULL,
    customer_phone VARCHAR(20),
    customer_company VARCHAR(255),
    status ENUM('pending', 'confirmed', 'in_progress', 'completed', 'cancelled') DEFAULT 'pending',
    delivery_type VARCHAR(50),
    delivery_address TEXT,
    delivery_date DATE,
    delivery_time VARCHAR(50),
    special_instructions TEXT,
    preferences JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Order items table
CREATE TABLE order_items (
    id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_name VARCHAR(255) NOT NULL,
    product_description TEXT,
    product_icon VARCHAR(10),
    quantity INT NOT NULL DEFAULT 1,
    options JSON,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE
);

-- Create admin user
INSERT INTO users (name, email, password, role) VALUES 
('Admin', 'admin@hugli.com', '$2b$10$your-hashed-password', 'admin');
```

---

## 🔐 **Security Checklist**

### **Before Going Live:**
- ✅ **Change default admin password**
- ✅ **Use strong JWT secret** (32+ characters)
- ✅ **Enable HTTPS** (SSL certificate)
- ✅ **Set up database backups**
- ✅ **Configure firewall rules**
- ✅ **Use environment variables** for secrets
- ✅ **Enable CORS** for your domain only
- ✅ **Set up monitoring** and logging

---

## 📊 **Monitoring & Maintenance**

### **Health Checks:**
```bash
# Check if your API is working
curl https://your-backend-url.com/api/health

# Check database connection
mysql -h your-db-host -u your-user -p -e "SELECT 1"
```

### **Logs:**
- **Vercel/Netlify:** Built-in logging
- **Railway/Heroku:** `heroku logs --tail`
- **DigitalOcean:** `pm2 logs`
- **AWS:** CloudWatch logs

---

## 💰 **Cost Estimates**

### **Monthly Costs:**
- **Vercel + Railway:** $0-20/month
- **Netlify + Heroku:** $0-25/month
- **DigitalOcean:** $12-24/month
- **AWS:** $20-50/month

---

## 🚀 **Quick Start Commands**

### **For Vercel + Railway:**
```bash
# 1. Prepare backend
cd backend
echo "NODE_ENV=production" > .env
echo "PORT=5000" >> .env
# Add your database credentials

# 2. Prepare frontend
cd ../frontend
echo "REACT_APP_API_URL=https://your-backend.railway.app/api" > .env.production
npm run build

# 3. Deploy to Railway (via GitHub)
# 4. Deploy to Vercel (via GitHub)
```

---

## 📞 **Support & Troubleshooting**

### **Common Issues:**
1. **CORS errors:** Check API URL in frontend
2. **Database connection:** Verify credentials
3. **Build failures:** Check Node.js version
4. **Environment variables:** Ensure they're set correctly

### **Getting Help:**
- Check the logs in your hosting platform
- Verify environment variables
- Test API endpoints manually
- Check database connectivity

---

*Choose the hosting option that best fits your needs and budget. Vercel + Railway is recommended for beginners, while DigitalOcean offers more control for advanced users.*
