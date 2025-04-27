# 🚀 PayTrack — Modern M-Pesa Payment Infrastructure

**PayTrack** is a comprehensive fintech platform that simplifies M-Pesa payment integration for businesses and developers. Built with enterprise-grade security and reliability, PayTrack provides complete payment infrastructure with wallet management, payment links, webhooks, and a powerful developer dashboard.

---

## ✨ Key Features

- 💳 **Payment Processing**: STK Push, C2B Collections, B2C/B2B Disbursements
- 🔗 **Payment Links**: Shareable links with QR codes for easy collection
- 🔐 **Security**: API key management, JWT auth, Google OAuth, signed webhooks
- 💰 **Wallet & Ledger**: Real-time balance tracking with complete transaction history
- 📊 **Dashboard**: Analytics, transaction monitoring, and customer insights
- 🔔 **Webhooks**: Event-driven notifications with automatic retries

---

## 🏗 Architecture

**Stack**: Flask (Backend) + Next.js (Frontend) + PostgreSQL + Redis + Celery

- **Backend**: Flask 3.0.3 RESTful API with comprehensive payment processing
- **Frontend**: Next.js 15 dashboard with React 19 and Turbopack
- **Database**: PostgreSQL with SQLAlchemy ORM
- **Cache/Queue**: Redis for sessions, rate limiting, and task queue
- **Workers**: Celery for background job processing
- **Payment Gateway**: Safaricom M-Pesa Daraja API

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8+, Node.js 18+, PostgreSQL 12+, Redis 6+

### Backend Setup
```bash
cd PayTrack/server
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp env.example .env  # Configure your environment
flask db upgrade
python app.py
```

### Frontend Setup
```bash
cd PayTrack/payfront
npm install
npm run dev
```

### Docker Deployment
```bash
cd PayTrack/server
docker-compose up --build
```

---

## 📡 API Examples

### Authentication
```bash
Authorization: Bearer sk_test_your_api_key_here
```

### Initiate STK Push
```bash
POST /api/payment_request
{
  "amount": "100.00",
  "currency": "KES",
  "request_ref": "unique_reference_id",
  "mpesa_number": "254712345678"
}
```

### Check Payment Status
```bash
GET /api/payment/{request_ref}/status
```

### Send Money (B2C/B2B)
```bash
POST /api/disburse_request
{
  "amount": "500.00",
  "request_ref": "disbursement_ref_123",
  "mpesa_number": "254712345678"
}
```

### Create Payment Link
```bash
POST /payment/links
{
  "amount": "1500.00",
  "description": "Product Purchase",
  "currency": "KES"
}
```

### Webhook Events
- `payment.success` / `payment.failed`
- `disbursement.success` / `disbursement.failed`

---

## 📊 Dashboard Features

- **Overview**: Real-time metrics, revenue analytics, success rates
- **Transactions**: Filterable list, export capabilities, status tracking
- **Payment Links**: Create/manage links, QR codes, performance analytics
- **Wallet**: Balance display, transaction ledger, payout management
- **API & Integrations**: Key generation, webhook config, test/live toggle
- **Settings**: Tenant config, M-Pesa credentials, security settings

---

## 🚢 Deployment

### Environment Variables
```bash
DATABASE_URL=postgresql://user:pass@host:port/dbname
SECRET_KEY=your_secret_key_here
REDIS_URL=redis://localhost:6379/0
MPESA_ENV=live
MPESA_CONSUMER_KEY=your_key
MPESA_CONSUMER_SECRET=your_secret
MPESA_SHORTCODE=your_shortcode
MPESA_PASSKEY=your_passkey
```

### Production Checklist
1. Use managed PostgreSQL (Neon, AWS RDS, DigitalOcean)
2. Use managed Redis (Redis Cloud, AWS ElastiCache)
3. Deploy backend on cloud platforms (AWS, GCP, DigitalOcean)
4. Deploy frontend on Vercel or Netlify
5. Ensure Celery workers and beat scheduler are running
6. Set up monitoring (Sentry, DataDog)

---

## 💰 Pricing

| Plan | Rate | Includes |
|------|------|----------|
| **Standard** | 1.5% per successful collection | Free test mode, no monthly fees |
| **Settlements & Payouts** | Instant | Normal M-Pesa B2C/B2B charges apply |

✅ No monthly fees • Free test mode • Instant settlements • Unlimited API requests

---


## 📞 Contact

**Jasper Munene**  
📧 Email: [devjaspermunene@gmail.com](mailto:devjaspermunene@gmail.com)  

---

**Build Africa's next generation of fintech with PayTrack.**