# Zeeva Merchant Backend API

A comprehensive Node.js backend API for the Zeeva merchant application, built with Express.js, Prisma ORM, and PostgreSQL.

## 🚀 Features

- **Complete Merchant Management**: Registration, authentication, profile management
- **Product Management**: CRUD operations for products and variants
- **Order Management**: Accept/reject orders, pickup OTP generation
- **Store Management**: Online/offline toggle, store timings
- **Analytics Dashboard**: Revenue, orders, products statistics
- **Payout System**: Weekly/monthly payout tracking
- **Category Management**: Domain-based product categorization
- **JWT Authentication**: Secure token-based authentication
- **Prisma ORM**: Type-safe database operations
- **PostgreSQL**: Robust relational database

## 🛠️ Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: PostgreSQL
- **ORM**: Prisma
- **Authentication**: JWT (jsonwebtoken)
- **Password Hashing**: bcrypt
- **Validation**: Built-in request validation

## 📁 Project Structure

```
├── src/
│   ├── config/
│   │   ├── db.js          # Database configuration
│   │   └── index.js       # App configuration
│   ├── routes/
│   │   └── merchant.routes.js  # All merchant API routes
│   ├── app.js            # Express app setup
│   └── server.js         # Server entry point
├── prisma/
│   └── schema.prisma     # Database schema
├── scripts/              # Utility scripts
│   ├── seed-merchant.js
│   ├── add-products.js
│   ├── check-token.js
│   └── ...
├── package.json
├── .env.example
└── README.md
```

## 🔧 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Sahithya-Gandhe/zeeva-backend.git
   cd zeeva-backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   ```bash
   cp .env.example .env
   ```
   Update the `.env` file with your database credentials and JWT secret.

4. **Database Setup**
   ```bash
   # Generate Prisma client
   npx prisma generate

   # Run database migrations
   npx prisma db push

   # (Optional) Seed the database
   node scripts/seed-merchant.js
   ```

5. **Start the server**
   ```bash
   # Development mode
   npm run dev

   # Production mode
   npm start
   ```

## 📚 API Documentation

Base URL: `http://localhost:3000/api/merchant`

### 🔐 Authentication

#### Register Merchant
```http
POST /api/merchant/register
```

**Request Body:**
```json
{
  "phone": "+1234567890",
  "email": "merchant@example.com",
  "password": "SecurePassword123",
  "storeName": "My Meat Shop",
  "ownerName": "John Doe",
  "domainId": "domain-uuid-here",
  "location": "40.7128,-74.0060",
  "fullAddress": "123 Main St, New York, NY 10001",
  "pincode": "10001",
  "documents": [
    {
      "type": "PAN",
      "fileUrl": "https://example.com/pan.pdf"
    },
    {
      "type": "GSTIN",
      "fileUrl": "https://example.com/gst.pdf"
    }
  ],
  "bankDetails": {
    "accountHolder": "John Doe",
    "accountNumber": "1234567890",
    "ifscCode": "BANK0001234",
    "payoutCycle": "WEEKLY"
  }
}
```

#### Login
```http
POST /api/merchant/login
```

**Request Body:**
```json
{
  "email": "merchant1@example.com",
  "password": "Merchant@123"
}
```

### 👤 Profile Management

#### Get Profile
```http
GET /api/merchant/profile
Authorization: Bearer {token}
```

#### Update Profile
```http
PUT /api/merchant/profile
Authorization: Bearer {token}
```

#### Toggle Store Status
```http
PUT /api/merchant/toggle-status
Authorization: Bearer {token}
```

### 🕐 Store Timings

#### Get Store Timings
```http
GET /api/merchant/timings
Authorization: Bearer {token}
```

#### Update Store Timings
```http
POST /api/merchant/timings
Authorization: Bearer {token}
```

### 📦 Product Management

#### Get All Products
```http
GET /api/merchant/products?isActive=true&categoryId=cat-uuid
Authorization: Bearer {token}
```

#### Create Product
```http
POST /api/merchant/products
Authorization: Bearer {token}
```

#### Update Product
```http
PUT /api/merchant/products/:id
Authorization: Bearer {token}
```

#### Delete Product
```http
DELETE /api/merchant/products/:id
Authorization: Bearer {token}
```

### 🏷️ Product Variants

#### Update Variant
```http
PUT /api/merchant/variants/:id
Authorization: Bearer {token}
```

#### Add Variant to Product
```http
POST /api/merchant/products/:productId/variants
Authorization: Bearer {token}
```

### 📋 Order Management

#### Get All Orders
```http
GET /api/merchant/orders?status=PENDING_MERCHANT_ACCEPTANCE&limit=50&offset=0
Authorization: Bearer {token}
```

#### Accept Order
```http
PUT /api/merchant/orders/:id/accept
Authorization: Bearer {token}
```

#### Reject Order
```http
PUT /api/merchant/orders/:id/reject
Authorization: Bearer {token}
```

#### Mark Order Ready for Pickup
```http
PUT /api/merchant/orders/:id/ready
Authorization: Bearer {token}
```

### 📊 Analytics & Reports

#### Get Dashboard Statistics
```http
GET /api/merchant/dashboard
Authorization: Bearer {token}
```

#### Get Payouts
```http
GET /api/merchant/payouts
Authorization: Bearer {token}
```

### 🗂️ Categories

#### Get Categories
```http
GET /api/merchant/categories
Authorization: Bearer {token}
```

## 🧪 Testing Scripts

The `scripts/` directory contains various utility scripts for testing and setup:

- `seed-merchant.js` - Create sample merchant data
- `add-products.js` - Add sample products
- `check-token.js` - Validate JWT tokens
- `test-merchant-routes.js` - Test all merchant routes
- `create-second-merchant.js` - Create additional test merchants

Run any script with:
```bash
node scripts/script-name.js
```

## 🔑 Authentication

All endpoints except `/register` and `/login` require authentication.

**Header:**
```
Authorization: Bearer YOUR_JWT_TOKEN
```

**Token expires in:** 7 days (configurable in `.env`: `JWT_EXPIRES_IN`)

## 📱 Order Status Flow

```
PENDING_MERCHANT_ACCEPTANCE
          ↓ (accept)
    MERCHANT_ACCEPTED
          ↓ (mark ready)
    READY_FOR_PICKUP
          ↓ (rider picks up)
    ASSIGNED_TO_RIDER → PICKED_UP → DELIVERED
```

## 🚀 Quick Start

1. **Start server:**
   ```bash
   npm run dev
   ```

2. **Login:**
   ```
   POST /api/merchant/login
   Email: merchant1@example.com
   Password: Merchant@123
   ```

3. **Use token in all subsequent requests:**
   ```
   Authorization: Bearer {your_token}
   ```

4. **View in Prisma Studio:**
   ```bash
   npx prisma studio
   ```
   Open http://localhost:5555

## 📋 Environment Variables

Create a `.env` file with:

```env
DATABASE_URL="postgresql://username:password@localhost:5432/zeeva_db"
JWT_SECRET="your-super-secret-jwt-key"
JWT_EXPIRES_IN="7d"
PORT=3000
NODE_ENV="development"
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 📞 Support

For support or questions, please open an issue in the GitHub repository.
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Update `.env` with your Azure PostgreSQL credentials:

```env
# Azure PostgreSQL Configuration
DATABASE_URL="postgresql://zeeva:YOUR_PASSWORD@zeeva-db-server.postgres.database.azure.com:5432/postgres?sslmode=require"
AZURE_DB_SERVER="zeeva-db-server.postgres.database.azure.com"
DB_USER=zeeva
DB_NAME=postgres

# Server Configuration
PORT=3000
NODE_ENV=development

# JWT Authentication
JWT_SECRET="your-super-secret-jwt-key-min-32-characters"
JWT_EXPIRES_IN=7d

# OTP Configuration
OTP_LENGTH=6
OTP_EXPIRY_MINUTES=10
PICKUP_OTP_LENGTH=4

# Business Configuration
MIN_PAYOUT_THRESHOLD=500
```

### 4. Setup Azure PostgreSQL Firewall

**Important**: Add your IP to Azure PostgreSQL firewall rules

1. Go to [Azure Portal](https://portal.azure.com)
2. Navigate to your PostgreSQL Server: `zeeva-db-server`
3. Click **Networking** (or Connection Security)
4. Click **Add current client IP address** or add manually
5. Click **Save** and wait 1-2 minutes

### 5. Initialize Database

```bash
# Generate Prisma Client
npx prisma generate

# Push schema to Azure PostgreSQL
npx prisma db push
```

Expected output:
```
✔ Generated Prisma Client
Your database is now in sync with your Prisma schema. Done in X.XXs
```

### 6. Seed Test Data (Optional)

#### Method A: Direct database seeding (Recommended - Faster)

```bash
node scripts/seed-test-merchant.js --direct
```

#### Method B: Using API routes (tests your endpoints)

```bash
# Terminal 1: Start the server
npm start

# Terminal 2: Run seed script
node scripts/seed-test-merchant.js
```

**This creates:**
- ✅ 1 Domain (Meat & Poultry)
- ✅ 1 Merchant User
  - Phone: `+919876543210`
  - Email: `merchant@zeeva.com`
  - Password: `Merchant@123`
  - Status: `APPROVED`
- ✅ Complete merchant profile with documents, bank details, and store timings

## 🎯 Running the Application

### Development Mode (with auto-restart)

```bash
npm run dev
```

### Production Mode

```bash
npm start
```

**Server runs on:** `http://localhost:3000`

**Health Check:** `http://localhost:3000/health`

## 📡 API Endpoints

### Base URL
```
http://localhost:3000/api/merchant
```

### Authentication (Public Routes)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/send-otp` | Send OTP to phone number |
| POST | `/auth/verify-otp` | Verify OTP code |
| POST | `/register` | Register new merchant |
| POST | `/login` | Login with phone/email + password |

### Profile Management (Protected)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/profile` | Get merchant profile |
| PUT | `/profile` | Update merchant profile |
| PUT | `/toggle-status` | Toggle store online/offline |
| PUT | `/kyc` | Update KYC documents |
| PUT | `/bank-details` | Update bank details |

### Store Timings (Protected)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/timings` | Get store operating hours |
| POST | `/timings` | Update store timings |

### Product Management (Protected)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/products` | List all products (with pagination) |
| POST | `/products` | Create new product with variants |
| GET | `/products/:id` | Get product details |
| PUT | `/products/:id` | Update product |
| DELETE | `/products/:id` | Delete product |
| POST | `/products/:productId/variants` | Add product variant |
| PUT | `/variants/:id` | Update variant |

### Order Management (Protected)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/orders` | List orders (with filters) |
| GET | `/orders/:id` | Get order details |
| PUT | `/orders/:id/accept` | Accept order |
| PUT | `/orders/:id/reject` | Reject order with reason |
| PUT | `/orders/:id/ready` | Mark order ready (generates pickup OTP) |
| POST | `/orders/:id/verify-pickup` | Verify rider OTP for pickup |
| GET | `/orders/:id/invoice` | Get invoice data |

### Analytics & Payouts (Protected)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/dashboard` | Dashboard statistics |
| GET | `/payouts` | Payout history |
| POST | `/payouts/request` | Request manual payout |
| GET | `/analytics/summary` | Analytics summary |
| GET | `/analytics/revenue-trends` | Revenue trends chart data |
| GET | `/analytics/product-performance` | Top selling products |

### Categories (Protected)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/categories` | List categories for merchant's domain |
| GET | `/categories/:id/images` | Get category images |

### Reviews & Support (Protected)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/reviews` | Get customer reviews |
| POST | `/reviews/:id/reply` | Reply to customer review |
| GET | `/support/types` | Get complaint types |
| POST | `/support/tickets` | Create support ticket |
| GET | `/support/tickets` | Get ticket history |
| GET | `/support/tickets/:id` | Get ticket details |

## 🔐 Authentication

All protected routes require JWT token in the Authorization header:

```http
Authorization: Bearer <your-jwt-token>
```

### Example: Login and Get Profile

**PowerShell:**
```powershell
# 1. Login
$body = @{
    phone = "+919876543210"
    password = "Merchant@123"
} | ConvertTo-Json

$response = Invoke-RestMethod -Uri "http://localhost:3000/api/merchant/login" -Method POST -Body $body -ContentType "application/json"

# 2. Use token to get profile
$headers = @{
    Authorization = "Bearer $($response.token)"
}

Invoke-RestMethod -Uri "http://localhost:3000/api/merchant/profile" -Method GET -Headers $headers
```

**cURL:**
```bash
# 1. Login
TOKEN=$(curl -X POST http://localhost:3000/api/merchant/login \
  -H "Content-Type: application/json" \
  -d '{"phone": "+919876543210", "password": "Merchant@123"}' \
  | jq -r '.token')

# 2. Use token to get profile
curl -X GET http://localhost:3000/api/merchant/profile \
  -H "Authorization: Bearer $TOKEN"
```

## 🗄️ Database

### View Data with Prisma Studio

```bash
npx prisma studio
```

Opens GUI at: `http://localhost:5555`

### Main Database Models

- **User** - Authentication & user accounts (MERCHANT, CUSTOMER, RIDER, ADMIN)
- **Domain** - Business domains (Meat, Vegetables, Fruits, etc.)
- **Category** - Product categories within domains
- **Merchant** - Store profiles and settings
- **MerchantDocument** - KYC documents (PAN, GSTIN, FSSAI)
- **MerchantBankDetails** - Bank account information
- **MerchantTiming** - Store operating hours
- **Product** - Product catalog
- **ProductVariant** - Product SKUs with pricing & stock
- **Order** - Customer orders with status tracking
- **OrderItem** - Order line items
- **Payment** - Payment transactions
- **Payout** - Merchant payouts
- **Rider** - Delivery personnel
- **DeliveryTask** - Delivery assignments
- **ProductReview** - Product ratings & reviews
- **Complaint** - Support tickets & resolution

### Query Database

```bash
# View all data
node scripts/view-all-data.js

# Run custom queries
node scripts/query-database.js
```

## 🔧 Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | Required |
| `PORT` | Server port | 3000 |
| `NODE_ENV` | Environment (development/production) | development |
| `JWT_SECRET` | Secret key for JWT signing | Required |
| `JWT_EXPIRES_IN` | JWT token expiry | 7d |
| `OTP_LENGTH` | Length of OTP code | 6 |
| `OTP_EXPIRY_MINUTES` | OTP validity period | 10 |
| `PICKUP_OTP_LENGTH` | Order pickup OTP length | 4 |
| `MIN_PAYOUT_THRESHOLD` | Minimum payout amount | 500 |

### Dynamic Configuration

- **Commission Rates**: Fetched from `Domain.defaultCommission` in database
- **OTP Settings**: Configured via environment variables
- **Payout Thresholds**: Configurable per deployment
- **Store Status**: Merchants can toggle online/offline dynamically

## 🐛 Troubleshooting

### Database Connection Fails

**Error**: `Can't reach database server at zeeva-db-server.postgres.database.azure.com:5432`

**Solutions**:
1. Check Azure PostgreSQL firewall rules (add your IP)
2. Verify `DATABASE_URL` in `.env` is correct
3. Ensure `?sslmode=require` is in connection string
4. Wait 1-2 minutes after adding firewall rule

### Port Already in Use

**Error**: `EADDRINUSE: address already in use :::3000`

**Solution**: Change port in `.env`:
```env
PORT=3001
```

### OTP Not Working

- Check `OTP_LENGTH` and `OTP_EXPIRY_MINUTES` in `.env`
- In development, OTP is logged to console for testing
- Check phone number format: `+919876543210` (with country code)

### Prisma Generate Fails

**Solution**: Delete `node_modules/.prisma` and regenerate:
```bash
rm -rf node_modules/.prisma
npx prisma generate
```

## 📝 Available Scripts

```bash
# Start server
npm start                              # Production mode
npm run dev                            # Development with auto-restart

# Database
npx prisma studio                      # Open database GUI
npx prisma generate                    # Generate Prisma Client
npx prisma db push                     # Push schema changes

# Utilities
node scripts/seed-test-merchant.js --direct  # Direct DB seed
node scripts/seed-test-merchant.js     # Seed merchant via API
node scripts/view-all-data.js          # View all tables
node scripts/query-database.js         # Run custom queries
```

## 📚 Additional Documentation

- **`MERCHANT_API_COMPLETE.md`** - Complete API reference with examples
- **`DYNAMIC_CONFIGURATION_CHANGES.md`** - Configuration guide
- **`ROUTES_VALIDATION_REPORT.md`** - Route validation details

## 🔒 Security Best Practices

- ✅ All passwords hashed with bcrypt (10 rounds)
- ✅ JWT tokens with configurable expiry
- ✅ Role-based access control (RBAC)
- ✅ Environment variables for secrets
- ✅ SSL/TLS for database connections
- ✅ `.env` and service keys excluded from git
- ✅ Input validation on all routes
- ✅ OTP-based phone verification

## 🤝 Contributing

1. Create a feature branch (`git checkout -b feature/amazing-feature`)
2. Commit your changes (`git commit -m 'Add amazing feature'`)
3. Push to branch (`git push origin feature/amazing-feature`)
4. Open a Pull Request

## 📄 License

ISC License

## 👥 Team

Zeeva Development Team

## 📞 Support

For issues and questions:
- Create an issue in the repository
- Contact: support@zeeva.com

---

**Version**: 1.0.0  
**Last Updated**: November 2024  
**Status**: Production Ready ✅
