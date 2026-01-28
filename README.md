# 🪑 FurnitureShop - Frontend Application

A modern, full-featured furniture e-commerce platform built with **React 19**, **Vite**, and **Tailwind CSS**. This frontend application provides a complete shopping experience for customers and comprehensive management tools for administrators.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Available Scripts](#available-scripts)
- [Key Features Breakdown](#key-features-breakdown)
- [API Integration](#api-integration)
- [State Management](#state-management)
- [Components Overview](#components-overview)
- [Admin Dashboard](#admin-dashboard)
- [Contributing](#contributing)

## ✨ Features

### Customer Features
- 🛍️ **Product Browsing**: Browse furniture products with advanced filtering and search
- 🔍 **Advanced Filtering**: Filter by category, price range, ratings, and more
- 🛒 **Shopping Cart**: Add/remove products, manage quantities, persistent cart storage
- 💳 **Checkout & Payment**: Seamless checkout process with payment integration
- 👤 **User Accounts**: Register, login, and manage user profile
- 📦 **Order Management**: Track orders, view order details and payment status
- 💬 **AI Chatbot**: Interactive chatbot widget for customer support
- ⭐ **Product Reviews**: Read and filter products by ratings
- 🎯 **Product Categories**: Browse products by category
- 🏷️ **Discount Products**: Featured discounted items section

### Admin Features
- 📊 **Dashboard Analytics**: Real-time statistics, revenue tracking, sales insights
- 📦 **Product Management**: Full CRUD operations for products (add, edit, delete, bulk actions)
- 🏷️ **Category Management**: Manage product categories
- 👥 **User Management**: View and manage customer accounts
- 📋 **Order Management**: Track, update, and manage customer orders
- ⭐ **Review Management**: Monitor and manage product reviews
- 💰 **Revenue Reports**: Detailed financial reports and analytics
- 📈 **Charts & Graphs**: Visual representation of business metrics (Recharts)

## 🛠️ Tech Stack

### Frontend Framework & Build
- **React 19.2.0** - UI library
- **Vite 7.2.4** - Fast build tool and dev server
- **React Router DOM 7.11.0** - Client-side routing
- **React DOM 19.2.0** - DOM rendering

### Styling
- **Tailwind CSS 3.4.19** - Utility-first CSS framework
- **PostCSS 8.5.6** - CSS processing
- **AutoPrefixer 10.4.23** - CSS vendor prefixes

### Data & API
- **Axios 1.13.2** - HTTP client with interceptors
- **Recharts 3.6.0** - React charting library for analytics

### UI Components
- **Lucide React 0.562.0** - Beautiful, lightweight icon library

### Development Tools
- **ESLint 9.39.1** - Code linting
- **React Fast Refresh** - Fast component updates during development

## 📁 Project Structure

```
furniture-frontend/
├── public/                          # Static assets
├── src/
│   ├── admin/                       # Admin panel pages
│   │   ├── AdminDashboard.jsx       # Main admin dashboard with analytics
│   │   ├── AdminProduct.jsx         # Product management page
│   │   ├── AdminProductAdd.jsx      # Add new product form
│   │   ├── AdminProductEdit.jsx     # Edit existing product
│   │   ├── AdminOrder.jsx           # Order management
│   │   ├── AdminOrderDetail.jsx     # Order detail view
│   │   ├── AdminUser.jsx            # User management
│   │   ├── AdminCategory.jsx        # Category management
│   │   ├── AdminReview.jsx          # Review management
│   │   ├── AdminRevenue.jsx         # Revenue & analytics reports
│   │   ├── AdminLogin.jsx           # Admin authentication
│   │   └── AdminLayout.jsx          # Admin layout wrapper
│   │
│   ├── api/                         # API integration
│   │   ├── api.jsx                  # Axios instance with interceptors
│   │   └── ChatService.jsx          # Chatbot API service
│   │
│   ├── components/                  # Reusable components
│   │   ├── Header.jsx               # Main navigation header
│   │   ├── HeaderPage.jsx           # Page sub-header
│   │   ├── Footer.jsx               # Footer component
│   │   ├── ProductCard.jsx          # Product card display
│   │   ├── FilterBar.jsx            # Product filtering sidebar
│   │   ├── AdvancedFilter.jsx       # Advanced search & filter modal
│   │   ├── ChatbotWidget.jsx        # AI chatbot widget
│   │   ├── ChatbotWidget.css        # Chatbot styling
│   │   ├── AdminRoute.jsx           # Protected admin route wrapper
│   │   ├── ProtectedRoute.jsx       # Protected user routes
│   │
│   ├── context/                     # React Context state management
│   │   ├── AuthContext.jsx          # User authentication & login state
│   │   └── CartContext.jsx          # Shopping cart state management
│   │
│   ├── pages/                       # User-facing pages
│   │   ├── HomePage.jsx             # Product listing with categories & search
│   │   ├── ProductDetail.jsx        # Individual product detail page
│   │   ├── CartPage.jsx             # Shopping cart display
│   │   ├── Checkout.jsx             # Checkout & payment page
│   │   ├── LoginPage.jsx            # User login page
│   │   ├── RegisterPage.jsx         # User registration page
│   │   ├── Profile.jsx              # User profile management
│   │   ├── MyOrders.jsx             # User's order history
│   │   ├── OrderDetail.jsx          # Order detail & tracking
│   │   └── PaymentReturn.jsx        # Payment confirmation page
│   │
│   ├── assets/                      # Images, fonts, and static files
│   ├── App.jsx                      # Main app component with routing
│   ├── App.css                      # Global app styles
│   ├── index.css                    # Global CSS reset & utilities
│   └── main.jsx                     # React app entry point
│
├── index.html                       # HTML template
├── package.json                     # Project dependencies
├── vite.config.js                   # Vite configuration
├── tailwind.config.js               # Tailwind CSS configuration
├── postcss.config.js                # PostCSS configuration
├── eslint.config.js                 # ESLint configuration
└── README.md                        # This file
```

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn package manager
- Backend API running on `http://localhost:8080/api`

### Installation Steps

1. **Clone the repository**
```bash
git clone <repository-url>
cd furniture-frontend
```

2. **Install dependencies**
```bash
npm install
```

3. **Configure API base URL** (if needed)
Edit `src/api/api.jsx` and update the `baseURL`:
```javascript
const api = axios.create({
  baseURL: 'http://localhost:8080/api',  // Update this URL
  ...
})
```

4. **Start development server**
```bash
npm run dev
```
The application will be available at `http://localhost:5173`

## 📜 Available Scripts

```bash
# Start development server with hot reload
npm run dev

# Build for production
npm run build

# Preview production build locally
npm run preview

# Run ESLint to check code quality
npm lint
```

## 🎯 Key Features Breakdown

### 1. **Product Management**
- **Homepage**: Display all products with pagination
- **Filtering**: Filter by category, price range, ratings
- **Search**: Real-time product search functionality
- **Product Detail**: Detailed product view with image gallery, specifications
- **Add to Cart**: Quick add-to-cart with quantity selection

### 2. **Shopping Cart**
- Persistent storage using localStorage
- Add, remove, update quantity operations
- Real-time cart total calculation
- Automatic shipping fee calculation (50,000 VND for orders < 2,000,000 VND)
- Clear visual feedback for cart actions

### 3. **User Authentication**
- Registration with email validation
- Login with JWT token authentication
- Secure token storage in localStorage
- Auto-logout on token expiration
- Protected routes for authenticated users

### 4. **Checkout & Payment**
- Multi-step checkout process
- Payment gateway integration (support for various payment methods)
- Order confirmation with receipt
- Payment status tracking

### 5. **Order Management**
- View all user orders with pagination
- Detailed order information
- Payment status tracking
- Order history with timestamps

### 6. **Admin Dashboard**
- Real-time statistics dashboard
- Revenue tracking by period
- Product statistics (total, active, low stock)
- Recent orders list
- Revenue charts and analytics
- Quick navigation to management modules

### 7. **Admin Product Management**
- List all products with pagination and sorting
- Search products by name
- Bulk selection and bulk delete operations
- Edit existing products
- Add new products with image upload
- Export/Import functionality support

### 8. **Chatbot Integration**
- AI-powered customer support chatbot
- Session-based conversation history
- Real-time message exchange
- Chat history management

## 🔌 API Integration

### API Configuration
The application uses Axios for HTTP requests with the following configuration:

```javascript
// Base URL
baseURL: 'http://localhost:8080/api'

// Automatic Token Management
- Request interceptor adds JWT token from localStorage
- Response interceptor handles errors and token expiration
- Auto-logout on 401 Unauthorized response

// Timeouts
timeout: 10000 (10 seconds)
```

### Main API Endpoints Used

#### Products
- `GET /products` - List all products
- `GET /products/:id` - Get product details
- `GET /products/search` - Search products with filters
- `GET /products/category/:id` - Get products by category
- `GET /products/best-selling` - Get best-selling products
- `GET /products/high-rated` - Get high-rated products
- `GET /products/discounted` - Get discounted products
- `GET /products/paginated` - Paginated product list
- `POST /products` - Create product
- `PUT /products/:id` - Update product
- `DELETE /products/:id` - Delete product

#### Orders
- `GET /orders` - List user orders
- `GET /orders/:id` - Get order details
- `GET /orders/paginated` - Paginated orders (admin)
- `POST /orders` - Create order
- `PUT /orders/:id` - Update order

#### Authentication
- `POST /auth/register` - Register new user
- `POST /auth/login` - User login
- `POST /auth/admin-login` - Admin login
- `GET /auth/profile` - Get user profile

#### Admin
- `GET /products/statistics` - Product statistics
- `GET /reports/revenue/quick` - Quick revenue report
- `GET /categories` - List categories
- `GET /reviews` - List reviews
- `GET /users` - List users

#### Chatbot
- `POST /chatbot/chat` - Send chat message
- `GET /chatbot/history/:sessionId` - Get chat history
- `DELETE /chatbot/history/:sessionId` - Clear chat history

## 💾 State Management

### AuthContext
Manages user authentication state:
```javascript
{
  user: { fullName, email, id, ... } | null,
  login(userData),        // Set user and token
  logout()               // Clear auth state
}
```

### CartContext
Manages shopping cart state:
```javascript
{
  cartItems: [{ id, name, price, discountPrice, quantity, ... }],
  cartCount: number,
  addToCart(product),           // Add product with duplicate handling
  removeFromCart(productId),    // Remove product
  updateQuantity(productId, qty), // Update product quantity
  clearCart()                   // Clear entire cart
}
```

**Storage**: Both contexts persist data to localStorage for session recovery.

## 🧩 Components Overview

### Shared Components
- **Header**: Main navigation with search, cart, user menu
- **HeaderPage**: Sub-header for page titles and breadcrumbs
- **Footer**: Footer with company info and links
- **ProductCard**: Reusable product display component
- **AdvancedFilter**: Modal for advanced product filtering
- **ChatbotWidget**: Floating chatbot widget

### Route Protection
- **AdminRoute**: Protects admin pages, redirects unauthenticated users to admin login
- **ProtectedRoute**: Protects user pages, redirects to login if needed

## 📊 Admin Dashboard

The admin dashboard provides comprehensive insights:

### Dashboard Sections
1. **Statistics Cards**
   - Monthly revenue
   - Total product count
   - Total orders
   - User count

2. **Charts & Analytics**
   - Revenue trend chart (Area Chart)
   - Product category distribution (Pie Chart)
   - Recent orders list
   - Performance metrics

3. **Quick Actions**
   - Navigate to product management
   - Navigate to order management
   - Navigate to revenue reports
   - Add new product button

### Admin Management Pages
- **Products**: Full CRUD with bulk operations
- **Orders**: List, detail view, status update
- **Users**: View user list and details
- **Categories**: Manage product categories
- **Reviews**: Monitor product reviews
- **Revenue**: Detailed financial reports

## 🤝 Contributing

To contribute to this project:

1. Create a feature branch (`git checkout -b feature/AmazingFeature`)
2. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
3. Push to the branch (`git push origin feature/AmazingFeature`)
4. Open a Pull Request

### Code Standards
- Use ESLint for code quality
- Follow React best practices and hooks patterns
- Use Tailwind CSS for styling
- Keep components focused and reusable
- Add comments for complex logic

## 📝 Environment Setup

Create a `.env` file (if needed for future configurations):
```
VITE_API_BASE_URL=http://localhost:8080/api
VITE_APP_NAME=FurnitureShop
```

## 🐛 Troubleshooting

### Common Issues

1. **API Connection Error**
   - Ensure backend server is running on port 8080
   - Check `src/api/api.jsx` baseURL configuration
   - Verify network connectivity

2. **Cart Data Not Persisting**
   - Check browser localStorage settings
   - Clear browser cache and try again
   - Verify localStorage is not disabled

3. **Admin Routes Returning to Login**
   - Ensure admin token is valid
   - Check token expiration in backend
   - Clear localStorage and re-login

4. **Build Errors**
   - Run `npm install` to ensure all dependencies are installed
   - Check Node.js version compatibility (v16+)
   - Clear node_modules and reinstall if needed: `rm -rf node_modules && npm install`

## 📞 Support

For issues and questions:
- Check existing issues in the repository
- Create a new issue with detailed description
- Include error messages and reproduction steps

## 📄 License

This project is proprietary and confidential. Unauthorized copying of this project is strictly prohibited.

---

**Happy coding! 🚀**

Built with ❤️ using React, Vite, and Tailwind CSS
