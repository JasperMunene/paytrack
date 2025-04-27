# 🚀 PayTrack — Modern M-Pesa Payment Infrastructure for Developers

**PayTrack** is a comprehensive fintech platform that simplifies M-Pesa payment integration for businesses and developers. Built with enterprise-grade security and reliability, PayTrack provides a complete payment infrastructure with wallet management, payment links, webhooks, and a powerful developer dashboard.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Architecture](#-architecture)
- [Technology Stack](#-technology-stack)
- [Getting Started](#-getting-started)
- [API Documentation](#-api-documentation)
- [Dashboard Features](#-dashboard-features)
- [Deployment](#-deployment)
- [Pricing](#-pricing)
- [License](#-license)
- [Contact](#-contact)

---

## 🎯 Overview

PayTrack is a full-stack fintech platform designed to streamline M-Pesa payment processing for businesses of all sizes. The platform consists of:

- **Backend API Server**: Flask-based RESTful API with comprehensive payment processing capabilities
- **Frontend Dashboard**: Next.js-powered web application for managing payments, analytics, and configurations
- **Worker Services**: Celery-based background job processing for webhooks and scheduled tasks
- **Database Layer**: PostgreSQL for reliable data persistence with Redis for caching and session management

### What Makes PayTrack Different?

- **Multi-Tenant Architecture**: Isolated tenant workspaces with individual wallets and API keys
- **Payment Links**: Generate shareable payment links with QR codes for easy collection
- **Comprehensive Webhooks**: Signed webhook callbacks with replay protection and automatic retries
- **Real-Time Wallet**: Live balance tracking with detailed transaction ledgers
- **Developer-First**: Token-scoped API keys, sandbox mode, and extensive API documentation
- **Production-Ready**: Built with security, scalability, and reliability in mind

---

## ✨ Key Features

### 💳 Payment Processing

- **STK Push (Lipa Na M-Pesa)**: Initiate customer payments with M-Pesa push notifications
- **C2B Collections**: Accept customer-to-business payments
- **B2C Disbursements**: Send money to customer M-Pesa accounts
- **B2B Transfers**: Business-to-business paybill and till number transfers
- **Payment Status Tracking**: Real-time payment status queries and updates

### 🔗 Payment Links

- **Shareable Links**: Generate unique payment links for products or services
- **QR Code Support**: Automatic QR code generation for each payment link
- **Custom Amounts**: Fixed or variable amount payment links
- **Transaction Tracking**: Monitor all transactions associated with each link
- **Link Management**: Create, update, and deactivate payment links via dashboard

### 🔐 Security & Authentication

- **API Key Management**: Generate and manage test/live API keys with scoped permissions
- **JWT Authentication**: Secure dashboard access with JSON Web Tokens
- **Google OAuth**: Single sign-on support for dashboard users
- **Webhook Signatures**: Cryptographically signed webhooks for tamper-proof callbacks
- **Environment Separation**: Isolated test and live environments

### 💰 Wallet & Ledger

- **Tenant Wallets**: Individual wallet for each tenant with real-time balance tracking
- **Transaction Ledger**: Complete audit trail of all wallet transactions
- **Auto-Settlements**: Configurable automatic payouts to linked bank accounts
- **Balance Reconciliation**: Automated balance verification and reporting

### 📊 Dashboard & Analytics

- **Transaction Overview**: Real-time transaction monitoring and filtering
- **Analytics Dashboard**: Payment trends, success rates, and revenue metrics
- **Customer Insights**: Customer payment behavior and patterns
- **API Integration**: API key management and webhook configuration
- **Support Center**: Help documentation and support ticket system

### 🔔 Webhooks & Notifications

- **Event-Driven**: Real-time webhook notifications for payment events
- **Retry Logic**: Automatic webhook retries with exponential backoff
- **Idempotency**: Built-in idempotency keys to prevent duplicate processing
- **Webhook Testing**: Test webhook endpoints before going live

---

## 🏗 Architecture

PayTrack follows a modern microservices-inspired architecture:

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Applications                      │
│              (Web Dashboard, Mobile Apps, APIs)              │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    Load Balancer / CDN                       │
└────────────┬───────────────────────────────┬────────────────┘
             │                               │
             ▼                               ▼
┌────────────────────────┐      ┌──────────────────────────┐
│   Next.js Frontend     │      │   Flask API Server       │
│   - Dashboard UI       │      │   - RESTful Endpoints    │
│   - Authentication     │      │   - Payment Processing   │
│   - Analytics Views    │      │   - Webhook Handling     │
└────────────────────────┘      └──────────┬───────────────┘
                                           │
                    ┌──────────────────────┼──────────────────────┐
                    │                      │                      │
                    ▼                      ▼                      ▼
         ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
         │  PostgreSQL DB   │  │   Redis Cache    │  │  Celery Workers  │
         │  - Tenants       │  │   - Sessions     │  │  - Webhooks      │
         │  - Transactions  │  │   - Rate Limits  │  │  - Scheduled Jobs│
         │  - API Keys      │  │   - Task Queue   │  │  - Notifications │
         │  - Wallets       │  └──────────────────┘  └──────────────────┘
         └──────────────────┘
                    │
                    ▼
         ┌──────────────────────────┐
         │   External Services      │
         │   - Safaricom M-Pesa API │
         │   - Google OAuth         │
         └──────────────────────────┘
```

### Component Breakdown

#### Backend (Flask API)
- **Resources**: RESTful endpoints for payments, wallets, tenants, and API keys
- **Models**: SQLAlchemy ORM models for database entities
- **Workers**: Celery tasks for background processing
- **Decorators**: Custom authentication and authorization middleware
- **Utils**: Helper functions for M-Pesa integration and webhook signing

#### Frontend (Next.js)
- **App Router**: Modern Next.js 15 with App Router architecture
- **Pages**: Dashboard, authentication, payment links, receipts, and analytics
- **Components**: Reusable UI components with Lucide icons
- **Context**: Global state management for user and tenant data

#### Database Schema
- **Tenants**: Multi-tenant isolation with individual configurations
- **Users**: Dashboard user accounts with OAuth support
- **API Keys**: Token-based authentication for API access
- **Transactions**: Complete payment and disbursement records
- **Wallets**: Real-time balance tracking and ledger entries
- **Payment Links**: Shareable payment link configurations

---

## 🛠 Technology Stack

### Backend
- **Framework**: Flask 3.0.3 with Flask-RESTful
- **Database**: PostgreSQL with SQLAlchemy ORM
- **Caching**: Redis 6.x for session management and rate limiting
- **Task Queue**: Celery 5.5.3 with Redis broker
- **Authentication**: Flask-JWT-Extended, Flask-Dance (Google OAuth)
- **Security**: Flask-Bcrypt, CORS support
- **Migrations**: Flask-Migrate (Alembic)
- **Server**: Gunicorn with eventlet workers

### Frontend
- **Framework**: Next.js 15.5.5 with React 19
- **Build Tool**: Turbopack for fast development and builds
- **Icons**: Lucide React for modern iconography
- **Styling**: CSS Modules for component-scoped styles

### Infrastructure
- **Containerization**: Docker with Docker Compose
- **Database**: PostgreSQL (Neon serverless)
- **Cache/Queue**: Redis 7
- **Payment Gateway**: Safaricom M-Pesa Daraja API

### Development Tools
- **Version Control**: Git
- **Package Management**: npm (frontend), pip (backend)
- **Environment Management**: python-dotenv

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Node.js 18+
- PostgreSQL 12+
- Redis 6+
- Docker & Docker Compose (optional)

### Backend Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd PayTrack/server
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   ```bash
   cp env.example .env
   # Edit .env with your configuration
   ```

5. **Run database migrations**
   ```bash
   flask db upgrade
   ```

6. **Start the development server**
   ```bash
   python app.py
   ```

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd PayTrack/payfront
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Access the dashboard**
   ```
   Open http://localhost:3000 in your browser
   ```

### Docker Deployment

1. **Start all services**
   ```bash
   cd PayTrack/server
   docker-compose up --build
   ```

   This starts:
   - Flask API server (port 5000)
   - Celery worker
   - Celery beat scheduler
   - Redis server (port 6379)

---

## 📡 API Documentation

### Authentication

All API requests require authentication using API keys in the Authorization header:

```bash
Authorization: Bearer sk_test_your_api_key_here
```

### Core Endpoints

#### Payment Collection

**Initiate STK Push**
```bash
POST /api/payment_request
Content-Type: application/json

{
  "amount": "100.00",
  "currency": "KES",
  "request_ref": "unique_reference_id",
  "mpesa_number": "254712345678"
}
```

**Check Payment Status**
```bash
GET /api/payment/{request_ref}/status
```

#### Disbursements

**Send Money (B2C/B2B)**
```bash
POST /api/disburse_request
Content-Type: application/json

{
  "amount": "500.00",
  "request_ref": "disbursement_ref_123",
  "mpesa_number": "254712345678",  // For B2C
  "b2b_account": {                  // For B2B
    "paybill_number": "123456",
    "account_number": "ACC001"
  }
}
```

**Check Disbursement Status**
```bash
GET /api/disburse/{disbursement_identifier}/status
```

#### Payment Links

**Create Payment Link**
```bash
POST /payment/links
Content-Type: application/json

{
  "amount": "1500.00",
  "description": "Product Purchase",
  "currency": "KES"
}
```

**Get Payment Link Details**
```bash
GET /payment/links/transactions/{link_token}
```

**Process Payment via Link**
```bash
POST /payment/links/{link_token}/pay
Content-Type: application/json

{
  "mpesa_number": "254712345678"
}
```

#### Wallet Management

**Get Wallet Balance**
```bash
GET /tenants/{tenant_id}/wallet
```

**Get Wallet Transactions**
```bash
GET /tenants/{tenant_id}/wallet/transactions
```

#### API Key Management

**Create API Key**
```bash
POST /tenants/dashboard/key
Content-Type: application/json

{
  "environment": "test",  // or "live"
  "description": "Production API Key"
}
```

**List API Keys**
```bash
GET /tenants/dashboard/key
```

**Revoke API Key**
```bash
DELETE /tenants/dashboard/key/manage
Content-Type: application/json

{
  "key_id": "key_uuid_here"
}
```

### Webhook Events

PayTrack sends webhook notifications for the following events:

- `payment.success` - Payment completed successfully
- `payment.failed` - Payment failed or was cancelled
- `disbursement.success` - Disbursement completed
- `disbursement.failed` - Disbursement failed

**Webhook Payload Example**
```json
{
  "event": "payment.success",
  "timestamp": "2025-11-27T15:30:00Z",
  "data": {
    "request_ref": "unique_reference_id",
    "amount": "100.00",
    "currency": "KES",
    "mpesa_receipt": "QGX7HKJM9P",
    "mpesa_number": "254712345678",
    "status": "completed"
  },
  "signature": "sha256_signature_here"
}
```

---

## 📊 Dashboard Features

### Authentication
- Email/password login
- Google OAuth integration
- Secure session management
- Multi-tenant access control

### Dashboard Pages

1. **Overview Dashboard**
   - Real-time transaction metrics
   - Revenue analytics
   - Payment success rates
   - Recent transactions

2. **Transactions**
   - Filterable transaction list
   - Export capabilities
   - Transaction details view
   - Status tracking

3. **Payment Links**
   - Create and manage payment links
   - QR code generation
   - Link performance analytics
   - Transaction history per link

4. **Wallet**
   - Current balance display
   - Transaction ledger
   - Payout management
   - Balance reconciliation

5. **API & Integrations**
   - API key generation
   - Webhook configuration
   - Environment toggle (test/live)
   - API documentation

6. **Settings**
   - Tenant configuration
   - M-Pesa credentials
   - Webhook URLs
   - Security settings

7. **Support & Help**
   - Documentation
   - API guides
   - Contact support
   - FAQ section

---

## 🚢 Deployment

### Environment Variables

Required environment variables (see `server/env.example`):

```bash
# Database
DATABASE_URL=postgresql://user:pass@host:port/dbname

# Security
SECRET_KEY=your_secret_key_here
DEBUG=False

# OAuth
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Redis
REDIS_URL=redis://localhost:6379/0
CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/0

# M-Pesa Configuration
MPESA_ENV=live  # or sandbox
MPESA_CONSUMER_KEY=your_consumer_key
MPESA_CONSUMER_SECRET=your_consumer_secret
MPESA_SHORTCODE=your_shortcode
MPESA_PASSKEY=your_passkey
INITIATOR_NAME=your_initiator_name
SECURITY_CREDENTIAL=your_security_credential

# API Base URL
API_BASE_URL=https://your-domain.com
```

### Production Deployment

1. **Database**: Use managed PostgreSQL (e.g., Neon, AWS RDS, DigitalOcean)
2. **Redis**: Use managed Redis (e.g., Redis Cloud, AWS ElastiCache)
3. **Application**: Deploy on cloud platforms (AWS, GCP, DigitalOcean, Heroku)
4. **Frontend**: Deploy on Vercel, Netlify, or static hosting
5. **Workers**: Ensure Celery workers and beat scheduler are running
6. **Monitoring**: Set up logging and monitoring (Sentry, DataDog, etc.)

---

## 💰 Pricing

| Plan | Rate | Includes |
|------|------|----------|
| **Standard** | 1.5% per successful collection | Free test mode, no monthly fees |
| **Settlements & Payouts** | Instant | Normal M-Pesa B2C/B2B charges apply |

### Benefits
✅ No monthly fees  
✅ Free test mode with sandbox environment  
✅ Instant settlements and payouts  
✅ Unlimited API requests  
✅ Full dashboard access  
✅ Webhook support included  

---

## 🧾 License

© 2025 PayTrack from **Geninworld Limited**  
All rights reserved.

This is proprietary software. Unauthorized copying, modification, distribution, or use of this software, via any medium, is strictly prohibited.

---

## 📞 Contact

For integrations, partnerships, or support:

**David Githehu**  
📧 Email: [Contact via website]  
🌐 Website: https://rhtr3fc9-3000.uks1.devtunnels.ms/  
📱 Phone / WhatsApp: +254 719 107332  

---

## 🌍 Build the Future

**Build Africa's next generation of fintech with PayTrack.**

Whether you're a startup, SME, or enterprise, PayTrack provides the payment infrastructure you need to scale your business. Get started today and join the digital payment revolution.

---

### Quick Links

- 📚 [API Documentation](#-api-documentation)
- 🚀 [Getting Started](#-getting-started)
- 💻 [Dashboard Features](#-dashboard-features)
- 🏗 [Architecture](#-architecture)
- 📧 [Contact Support](#-contact)