# The Rejoice Collection - Backend API

A comprehensive Node.js/Express backend API for The Rejoice Collection luxury e-commerce platform.

## Features

- **Authentication & Authorization**
  - JWT-based authentication
  - User registration and login
  - Password reset with admin approval
  - Role-based access control (Regular, Verified, VIP, Admin)
  - Account status management (Active, Frozen, Banned)

- **Product Management**
  - CRUD operations for products
  - Category-based filtering
  - Featured products
  - Stock management
  - Image upload support

- **Order Management**
  - Create orders with automatic stock deduction
  - Order status tracking
  - Payment proof upload
  - Cancellation and refund handling
  - Free shipping threshold

- **Admin Dashboard**
  - User management with roles and status
  - Order analytics and statistics
  - Revenue tracking
  - Announcement management
  - Price negotiation handling
  - Customer support chat

- **Additional Features**
  - Announcements/Advertisements system
  - Price negotiation requests
  - Password reset with security questions
  - Real-time chat support
  - Image upload (local or Cloudinary)

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT (JSON Web Tokens)
- **File Upload**: Multer
- **Security**: Helmet, CORS, Rate Limiting
- **Validation**: express-validator

## Installation

1. **Clone the repository**
   ```bash
   cd backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Start MongoDB**
   - Local: Make sure MongoDB is running on your machine
   - Or use MongoDB Atlas for cloud database

5. **Run the server**
   ```bash
   # Development mode
   npm run dev
   
   # Production mode
   npm start
   ```

The server will start on `http://localhost:5000`

## API Endpoints

### Authentication
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/api/auth/register` | Register new user | Public |
| POST | `/api/auth/login` | Login user | Public |
| GET | `/api/auth/me` | Get current user | Private |
| PUT | `/api/auth/password` | Change password | Private |
| POST | `/api/auth/forgot-password` | Request password reset | Public |
| POST | `/api/auth/reset-password` | Reset password | Public |
| POST | `/api/auth/admin-login` | Admin login | Public |

### Users
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| GET | `/api/users` | Get all users | Admin |
| GET | `/api/users/stats` | Get user statistics | Admin |
| GET | `/api/users/:id` | Get single user | Admin |
| PUT | `/api/users/:id` | Update user | Admin |
| PUT | `/api/users/profile/me` | Update own profile | Private |
| DELETE | `/api/users/:id` | Delete user | Admin |
| POST | `/api/users/:id/message` | Send message to user | Admin |

### Products
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| GET | `/api/products` | Get all products | Public |
| GET | `/api/products/featured/list` | Get featured products | Public |
| GET | `/api/products/categories/all` | Get categories | Public |
| GET | `/api/products/:id` | Get single product | Public |
| POST | `/api/products` | Create product | Admin |
| PUT | `/api/products/:id` | Update product | Admin |
| DELETE | `/api/products/:id` | Delete product | Admin |
| PATCH | `/api/products/:id/visibility` | Toggle visibility | Admin |
| PATCH | `/api/products/:id/featured` | Toggle featured | Admin |

### Orders
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| GET | `/api/orders` | Get orders | Private |
| GET | `/api/orders/stats/overview` | Get order statistics | Admin |
| GET | `/api/orders/:id` | Get single order | Private |
| POST | `/api/orders` | Create order | Private |
| PUT | `/api/orders/:id/status` | Update order status | Admin |
| PUT | `/api/orders/:id/payment-proof` | Upload payment proof | Private |
| POST | `/api/orders/:id/cancel` | Cancel order | Private |
| POST | `/api/orders/:id/refund` | Request refund | Private |
| PUT | `/api/orders/:id/refund` | Handle refund | Admin |

### Announcements
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| GET | `/api/announcements` | Get all announcements | Public |
| GET | `/api/announcements/featured/list` | Get featured | Public |
| GET | `/api/announcements/tags/all` | Get tags | Public |
| GET | `/api/announcements/:id` | Get single | Public |
| POST | `/api/announcements` | Create | Admin |
| PUT | `/api/announcements/:id` | Update | Admin |
| PATCH | `/api/announcements/:id/active` | Toggle active | Admin |
| PATCH | `/api/announcements/:id/featured` | Toggle featured | Admin |
| DELETE | `/api/announcements/:id` | Delete | Admin |

### Negotiations
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| GET | `/api/negotiations` | Get negotiations | Private |
| GET | `/api/negotiations/stats/pending` | Get pending count | Admin |
| GET | `/api/negotiations/:id` | Get single | Private |
| POST | `/api/negotiations` | Create | Private |
| PUT | `/api/negotiations/:id/respond` | Respond | Admin |
| DELETE | `/api/negotiations/:id` | Delete | Private |

### Password Resets
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| GET | `/api/resets` | Get all requests | Admin |
| GET | `/api/resets/stats/pending` | Get pending count | Admin |
| POST | `/api/resets` | Create request | Public |
| POST | `/api/resets/:id/approve` | Approve request | Admin |
| POST | `/api/resets/:id/reject` | Reject request | Admin |
| POST | `/api/resets/verify` | Verify code | Public |

### Chats
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| GET | `/api/chats` | Get chats | Private |
| GET | `/api/chats/:id` | Get single chat | Private |
| GET | `/api/chats/user/:userId` | Get by user | Admin |
| POST | `/api/chats` | Send message | Private |
| POST | `/api/chats/:id/reply` | Reply to chat | Admin |
| GET | `/api/chats/unread/count` | Get unread count | Admin |
| PUT | `/api/chats/:id/read` | Mark as read | Private |

### Upload
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/api/upload/image` | Upload single image | Private |
| POST | `/api/upload/multiple` | Upload multiple images | Private |
| POST | `/api/upload/base64` | Upload base64 image | Private |

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| PORT | Server port | No (default: 5000) |
| MONGODB_URI | MongoDB connection string | Yes |
| JWT_SECRET | Secret key for JWT | Yes |
| JWT_EXPIRE | JWT expiration time | No (default: 30d) |
| ADMIN_EMAIL | Admin email | Yes |
| ADMIN_PASSWORD | Admin password | Yes |
| ADMIN_PASSKEY | Admin passkey | Yes |
| FRONTEND_URL | Frontend URL for CORS | No |

## Data Models

### User
- name, email, password, dob, address, phone
- role (Regular, Verified, VIP, Admin)
- status (Active, Frozen, Banned)
- isAdmin, avatar, tempPassword

### Product
- name, description, price, category, image(s)
- shipping, visible, featured, stock, sold
- ratings, reviews

### Order
- orderId, userId, items, subtotal, shipping, total
- status, paymentProof, cancellationReason
- refundStatus, refundReason

### Announcement
- title, content, tag, image, featured, active

### Negotiation
- userId, productId, originalPrice, proposedPrice
- status, adminResponse

### PasswordReset
- userId, email, code, status, tempPassword

### Chat
- userId, messages, lastMessage, isOpen

## Security Features

- Helmet.js for security headers
- CORS protection
- Rate limiting (100 requests per 15 minutes)
- Password hashing with bcrypt
- JWT authentication
- Input validation
- File type and size restrictions

## Development

```bash
# Run in development mode with auto-reload
npm run dev

# Run in production mode
npm start
```

## Deployment

### Heroku
1. Create a Heroku app
2. Add MongoDB Atlas URI to config vars
3. Deploy using Git

### Railway/Render
1. Connect your GitHub repository
2. Add environment variables
3. Deploy

### VPS (DigitalOcean, AWS, etc.)
1. Install Node.js and MongoDB
2. Clone repository
3. Set up PM2 for process management
4. Configure Nginx as reverse proxy

## License

MIT License

## Support

For support, email support@rejoicerc.com or open an issue on GitHub.
