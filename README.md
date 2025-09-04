# Hugli Printing Press - Full-Stack Web Application

A professional printing business website built with React.js frontend and Express.js backend. The website showcases services and products for Hugli Printing Press, a comprehensive printing solutions provider.

## 🚀 Project Overview

**Company:** Hugli Printing Press  
**Type:** Business Website (Service & Product Showcase)  
**Tech Stack:** React.js + Express.js  
**Purpose:** Professional printing services and products showcase  

## 📁 Project Structure

```
hugli-printing-press/
├── backend/
│   ├── data/                    # JSON data files
│   ├── server.js               # Express server
│   └── package.json            # Backend dependencies
├── frontend/
│   ├── public/                 # Static files
│   ├── src/
│   │   ├── components/         # React components
│   │   │   ├── services/       # Individual service components
│   │   │   ├── products/       # Individual product components
│   │   │   ├── HomePage.js     # Landing page
│   │   │   ├── Services.js     # Services page
│   │   │   ├── Products.js     # Products page
│   │   │   └── Header.js       # Navigation header
│   │   ├── context/            # React Context (if needed)
│   │   ├── services/           # API services
│   │   └── App.js              # Main App component
│   └── package.json            # Frontend dependencies
└── package.json                # Root package.json
```

## 🎨 Design & Theme

**Color Scheme:** Blue and Off-White
- Primary Blue: `#1e3a8a` (Dark Blue)
- Secondary Blue: `#3b82f6` (Bright Blue)
- Background: `#f8fafc` (Off-White)
- Text: `#475569` (Slate Gray)

**Design Features:**
- Modern, professional appearance
- Responsive design for all devices
- Blue gradient backgrounds
- Card-based layouts with hover effects
- Consistent typography and spacing

## 🛠️ Services Offered

### Core Services (9 Services)
1. **Digital Printing** - High-quality digital printing with fast turnaround
2. **Offset Printing** - Professional offset printing for large volumes
3. **Business Cards** - Premium business cards with various finishes
4. **Brochures & Flyers** - Marketing materials and promotional content
5. **Banners & Signage** - Large format printing for events
6. **Book Printing** - Complete book printing from design to binding
7. **Labels & Stickers** - Custom labels for product branding
8. **Packaging Design** - Eco-friendly packaging solutions
9. **Graphic Design** - Professional design services

## 🛍️ Products Available

### Product Categories (9 Products)
1. **Visiting Cards** - Premium business cards with die-cut options
2. **Pamphlets & Posters** - High-impact marketing materials
3. **Garment Tags** - Professional tags for clothing lines
4. **Files** - Office and hospital filing solutions
5. **Letter Heads** - Professional stationery
6. **Envelopes** - Matching stationery envelopes
7. **Digital Paper Printing** - High-quality digital printing
8. **ATM Pouches** - Innovative business card alternatives
9. **Bill Books** - Professional invoice books

## 🏗️ Technical Architecture

### Frontend (React.js)
- **Framework:** React 18+
- **Routing:** React Router DOM
- **Styling:** CSS3 with modern features
- **Components:** Modular component structure
- **State Management:** React Context (if needed)

### Backend (Express.js)
- **Framework:** Express.js
- **Data Storage:** JSON files
- **CORS:** Enabled for cross-origin requests
- **API Endpoints:** RESTful API structure

## 📱 Pages & Routes

### Current Routes:
- `/` - HomePage (Landing page with company overview)
- `/services` - Services page (Detailed service offerings)
- `/products` - Products page (Product showcase)

### Page Features:
- **HomePage:** Welcome section, About Us, Services grid, Footer
- **Services:** Service cards with features, process steps, CTA
- **Products:** Product cards with options, features, CTA

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd hugli-printing-press
   ```

2. **Install all dependencies:**
   ```bash
   npm run install-all
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```

### Available Scripts

**Root Level:**
- `npm run dev` - Start both frontend and backend
- `npm run server` - Start backend only
- `npm run client` - Start frontend only
- `npm run install-all` - Install all dependencies

**Frontend:**
- `npm start` - Start React development server
- `npm run build` - Build for production
- `npm test` - Run tests

**Backend:**
- `npm start` - Start production server
- `npm run dev` - Start development server with nodemon

## 🎯 Key Features

### ✅ Implemented Features:
- **Responsive Design** - Works on all devices
- **Modular Components** - Easy to maintain and extend
- **Professional UI** - Blue and off-white theme
- **Service Showcase** - Detailed service information
- **Product Display** - Comprehensive product catalog
- **Navigation** - Clean, intuitive navigation
- **Hover Effects** - Interactive card animations

### 🔄 Removed Features:
- **E-commerce Functionality** - No shopping cart or checkout
- **Product List** - Replaced with product showcase
- **Cart System** - Removed for business focus

## 📝 Component Structure

### Services Components:
```
src/components/services/
├── index.js                    # Export all services
├── ServiceCard.css            # Shared service card styles
├── DigitalPrinting.js         # Individual service component
├── OffsetPrinting.js          # Individual service component
├── BusinessCards.js           # Individual service component
├── BrochuresFlyers.js         # Individual service component
├── BannersSignage.js          # Individual service component
├── BookPrinting.js            # Individual service component
├── LabelsStickers.js          # Individual service component
├── PackagingDesign.js         # Individual service component
└── GraphicDesign.js           # Individual service component
```

### Products Components:
```
src/components/products/
├── index.js                    # Export all products
├── ProductCard.css            # Shared product card styles
├── VisitingCards.js           # Individual product component
├── PamphletsPosters.js        # Individual product component
├── GarmentTags.js             # Individual product component
├── Files.js                   # Individual product component
├── LetterHeads.js             # Individual product component
├── Envelopes.js               # Individual product component
├── DigitalPaperPrinting.js    # Individual product component
├── ATMPouches.js              # Individual product component
└── BillBooks.js               # Individual product component
```

## 🎨 Styling Architecture

### CSS Files:
- `App.css` - Global styles and theme
- `HomePage.css` - Landing page styles
- `Services.css` - Services page styles
- `Products.css` - Products page styles
- `Header.css` - Navigation header styles
- `ServiceCard.css` - Shared service card styles
- `ProductCard.css` - Shared product card styles

### Design Patterns:
- **Mobile-First** - Responsive design approach
- **Component-Based** - Modular CSS architecture
- **Consistent Spacing** - Standardized margins and padding
- **Hover Effects** - Interactive user experience

## 🔧 Development Notes

### Current Status:
- ✅ Home page with company overview
- ✅ Services page with 9 service components
- ✅ Products page with 9 product components
- ✅ Responsive design implementation
- ✅ Blue and off-white theme applied
- ✅ Navigation system
- ✅ Modular component structure

### Future Enhancements:
- [ ] About Us page implementation
- [ ] Contact page with form
- [ ] Image galleries for services/products
- [ ] SEO optimization
- [ ] Performance optimization
- [ ] Content management system
- [ ] Blog/news section

## 🚀 Deployment

### Production Build:
```bash
# Build frontend
cd frontend
npm run build

# Start backend
cd ../backend
npm start
```

### Environment Setup:
- Frontend runs on port 3000 (development)
- Backend runs on port 5000 (development)
- Production build creates optimized static files

## 📞 Contact Information

**Company:** Hugli Printing Press  
**Website:** [Your domain here]  
**Email:** info@hugliprinting.com  
**Services:** Professional printing and design solutions  

## 📄 License

This project is proprietary software for Hugli Printing Press.

---

## 🔄 Session Resume Guide

### To Resume Development:

1. **Navigate to project directory:**
   ```bash
   cd hugli-printing-press
   ```

2. **Install dependencies (if needed):**
   ```bash
   npm run install-all
   ```

3. **Start development server:**
   ```bash
   npm run dev
   ```

4. **Access the application:**
   - Frontend: http://localhost:3000
   - Backend: http://localhost:5000

### Key Files to Remember:
- `frontend/src/App.js` - Main routing configuration
- `frontend/src/components/Header.js` - Navigation component
- `frontend/src/components/Services.js` - Services page
- `frontend/src/components/Products.js` - Products page
- `frontend/src/components/HomePage.js` - Landing page

### Recent Changes:
- Removed e-commerce functionality (Shop button, Cart, Checkout)
- Implemented modular service and product components
- Applied blue and off-white color scheme
- Created responsive design for all pages

---

**Last Updated:** [Current Date]  
**Version:** 1.0.0  
**Status:** Active Development