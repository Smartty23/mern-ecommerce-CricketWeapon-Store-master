# MERN eCommerce Cricket Weapon Store

A full-stack MERN (MongoDB, Express, React, Node.js) eCommerce application for cricket equipment.

## Features

- 🛒 Full-featured shopping cart
- 🔐 User authentication & authorization
- 👤 User profile with order history
- 💳 Payment integration with Stripe
- 📦 Order management system
- 🎨 Admin dashboard for product/order/user management
- 📱 Responsive design with Material-UI v5
- 🔍 Product search and filtering
- ⭐ Product reviews and ratings
- 📧 Email notifications

## Tech Stack

### Frontend
- React 18
- Material-UI (MUI) v5
- Redux for state management
- React Router v5
- Axios for API calls
- Stripe for payments

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT authentication
- Cloudinary for image uploads
- Nodemailer for emails

## Prerequisites

- Node.js (v18-v22 recommended)
- MongoDB
- Stripe account
- Cloudinary account (for image uploads)

## Installation

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd mern-ecommerce-CricketWeapon-Store-master
```

### 2. Install Backend Dependencies
```bash
npm install
```

### 3. Install Frontend Dependencies
```bash
cd frotend
npm install --legacy-peer-deps
cd ..
```

### 4. Configure Environment Variables

Create `backend/config/config.env` file:

```env
# Database
MONGO_URI=mongodb://localhost:27017/cricket-weapon-store

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_EXPIRE=7d

# Server Configuration
PORT=5000
NODE_ENV=development

# Cloudinary Configuration
CLOUDINARY_NAME=your-cloudinary-name
API_KEY=your-cloudinary-api-key
API_SECRET=your-cloudinary-api-secret

# Stripe Payment Configuration
STRIPE_SECRET_KEY=sk_test_your-stripe-secret-key
STRIPE_API_KEY=pk_test_your-stripe-publishable-key

# Email Configuration
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SERVICE=gmail
SMTP_MAIL=your-email@gmail.com
SMTP_PASSWORD=your-app-password
```

## Running the Application

### Development Mode

**Start Backend:**
```bash
npm start
```
Backend runs on http://localhost:5000

**Start Frontend:**
```bash
cd frotend
npm start
```
Frontend runs on http://localhost:3002

### Production Mode

**Build Frontend:**
```bash
cd frotend
npm run build
```

## Project Structure

```
├── backend/
│   ├── config/          # Configuration files
│   ├── controller/      # Route controllers
│   ├── db/             # Database connection
│   ├── middleWare/     # Custom middleware
│   ├── model/          # Mongoose models
│   ├── route/          # API routes
│   ├── utils/          # Utility functions
│   └── server.js       # Entry point
├── frotend/
│   ├── public/         # Static files
│   └── src/
│       ├── actions/    # Redux actions
│       ├── component/  # React components
│       ├── constants/  # Redux constants
│       ├── reducers/   # Redux reducers
│       └── store.jsx   # Redux store
└── package.json        # Root package.json
```

## API Endpoints

### Products
- `GET /api/v1/products` - Get all products
- `GET /api/v1/product/:id` - Get single product
- `POST /api/v1/admin/product/new` - Create product (Admin)
- `PUT /api/v1/admin/product/:id` - Update product (Admin)
- `DELETE /api/v1/admin/product/:id` - Delete product (Admin)

### Users
- `POST /api/v1/register` - Register user
- `POST /api/v1/login` - Login user
- `GET /api/v1/logout` - Logout user
- `GET /api/v1/profile` - Get user profile
- `PUT /api/v1/profile/update` - Update profile

### Orders
- `POST /api/v1/order/new` - Create order
- `GET /api/v1/order/:id` - Get order details
- `GET /api/v1/orders/me` - Get user orders
- `GET /api/v1/admin/orders` - Get all orders (Admin)

## Known Issues

- Backend requires Node.js v18-v22 (compatibility issue with v25)
- Some Material-UI v4 components migrated to v5

## Updates Made

- ✅ Migrated from Material-UI v4 to MUI v5
- ✅ Updated all dependencies to latest compatible versions
- ✅ Fixed import paths for 37+ component files
- ✅ Added proper MUI theme configuration
- ✅ Maintained React Router v5 compatibility

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License - see the LICENSE file for details.

## Author

itsCodeWithDEv

## Acknowledgments

- Material-UI for the component library
- Stripe for payment processing
- Cloudinary for image management
