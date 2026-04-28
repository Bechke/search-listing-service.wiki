# Bechke – Product & System Requirements Document

## Overview
Bechke is a marketplace platform (mobile + web) enabling users to buy and sell items across multiple categories such as fashion, furniture, properties, electronics, and vehicles. The platform supports individual sellers, business users, subscriptions, payments, messaging, and admin moderation.

---

# 1. Goals

## 1.1 Business Goals
- Enable seamless buying and selling experience
- Monetize via listings and subscriptions
- Support both individual and business sellers
- Build scalable and low-cost platform

## 1.2 Technical Goals
- Modular and scalable architecture
- Low infrastructure cost (MVP-first approach)
- High availability and observability
- Secure payment and user data handling

---

# 2. User Types

- Guest User
- Buyer
- Seller
- Business User (Organization-based)
- Admin / Staff

---

# 3. User Capabilities

## 3.1 Guest
- Browse listings
- Search listings
- View listing details

## 3.2 Buyer
- Create profile
- Search and filter listings
- View seller listings
- Initiate chat (with consent)

## 3.3 Seller
- Create profile
- Post listings
- Manage listings
- Subscribe to plans

## 3.4 Business User
- Create organization
- Add/manage team members (RBAC: Owner, Staff)
- Bulk/manage listings
- Subscription management

## 3.5 Admin
- Approve/reject listings
- Monitor payments
- Manage platform activity

---

# 4. Listings & Categories

## 4.1 Categories

### Fashion
- Subcategories: Clothes, Shoes, Socks, Belt, Bags, Others
- Filters: Men, Women, Kids, Other

### Furniture
- Sofa, Dining, Decor, Kitchen, Bathroom, Bedroom, Garden, Other

### Properties
- Commercial, Residence, PG & Guest House, Lands & Plot
- Filters:
  - Rent / Sale
  - Type (Flat/Apartment, House/Villa, Farm)
  - BHK, Bathrooms, Furnishing

### Electronics & Appliances
- Mobile Phones, Tablets, Laptops, Computers, Accessories
- TV, Fridge, Camera, AC, Washing Machine, Kitchen Appliances
- Filter: Brand

### Vehicles
- Cars, Bikes, Scooters, Bicycles, Parts, Others
- Filters:
  - Brand, Year, Fuel, Transmission, KM Driven, Ownership

---

## 4.2 Listing Requirements
Each listing must include:
- Title
- Description
- Category & Subcategory
- Location (Country, City, Neighbourhood)
- Price (optional for some categories)
- Images

---

## 4.3 Listing Lifecycle
Draft → Submitted → Payment Pending → Payment Completed → Admin Approval → Published → Expired

---

# 5. Search & Discovery

## 5.1 Filters
- Location (Country, City, Neighbourhood)
- Category & Subcategory
- Keyword (Title/Description)

## 5.2 Sorting
- Latest
- Price
- Popularity (future)

## 5.3 Approach
- MVP: DB-based filtering with indexes
- Phase 2: Elasticsearch/OpenSearch

---

# 6. Pricing & Monetization

## 6.1 Listing Pricing
- Weekly: ₹500
- Monthly: ₹1200
- 6 Months: ₹5000
- Yearly: ₹9000

## 6.2 Featured Listings
- Additional ₹1000
- Higher ranking in search results

## 6.3 Pricing Strategy
- Configurable via admin panel (DB-driven)
- No hardcoding

---

# 7. Subscription Plans

## 7.1 User Segments
- Premium Users
- Business Users

## 7.2 Plans
- Weekly
- Monthly

## 7.3 Benefits
- Discounted/free listings
- Featured listings included
- Higher posting limits

## 7.4 Approach
- Store plans in DB
- Attach to user/org
- Cron jobs for expiry and renewal reminders

---

# 8. Payment System

## 8.1 Supported Methods
- UPI
- Cards
- Net Banking

## 8.2 Flow
1. Create payment order
2. User completes payment
3. Payment gateway sends webhook
4. System updates payment status
5. Trigger events (notifications, listing activation)

## 8.3 Requirements
- Always rely on webhook confirmation
- Store transaction ID and receipt
- Handle retries and failures

## 8.4 Recommended Providers
- Razorpay (India-focused)
- Stripe (optional)

---

# 9. Notification System

## 9.1 Channels
- Email
- WhatsApp
- In-app

## 9.2 Events
- Ad published
- Payment success/failure
- Subscription updates
- Admin approval/rejection

## 9.3 Approach
- Event-driven system
- Notification service processes events
- Retry mechanism for failures
- Template-based messages

---

# 10. Messaging System

## 10.1 Features
- Buyer ↔ Seller chat
- Enabled only after mutual consent
- Message retention: 30 days

## 10.2 Approach
- MVP: Polling-based chat
- Phase 2: WebSocket-based real-time chat
- DB with TTL (auto-delete messages)

---

# 11. Admin System

## 11.1 Capabilities
- Admin login
- Dashboard for:
  - Pending listings
  - Payment verification
  - Approvals/rejections

## 11.2 Workflow
Listing Submitted → Payment Verified → Admin Approval → Published

## 11.3 Requirements
- Audit logs (who approved/rejected)
- Notifications for pending actions
- Search & filtering

---

# 12. Business User Management

## 12.1 Features
- Organization creation
- Invite users
- Assign roles (Owner, Staff)

## 12.2 Data Model
Organization → Users → Listings → Subscriptions

---

# 13. System Architecture

## 13.1 Approach
- Start with Modular Monolith (MVP)
- Move to microservices as scale increases

## 13.2 Core Modules
- User Service
- Listing Service
- Payment Service
- Notification Service
- Chat Service
- Admin Service

## 13.3 API Gateway
- Central entry point
- Handles auth, routing, rate limiting

---

# 14. Monitoring & Observability

## 14.1 Logging
- Centralized logging system

## 14.2 Metrics
- Application metrics
- Payment success/failure rates

## 14.3 Alerts
- System crashes
- Payment failures
- Notification failures

## 14.4 Tools (Suggested)
- Prometheus + Grafana
- ELK Stack / Cloud Logging

---

# 15. Deployment & Infrastructure

## 15.1 Cloud Platforms
- Amazon Web Services (AWS)
- Google Cloud Platform (GCP)

## 15.2 MVP Deployment
- Single VM or serverless
- Docker-based deployment

## 15.3 CI/CD
Pipeline:
Code → Build → Test → Deploy → Notify

Tools:
- GitHub Actions

---

# 16. Cost Optimization

- Use free-tier services
- Prefer serverless where possible
- Auto-scaling enabled
- Single-region deployment (initially)
- Managed services over self-hosted

---

# 17. Security Considerations

- Authentication & Authorization (JWT/OAuth)
- Secure payment handling
- Data encryption (in transit & at rest)
- Input validation and rate limiting

---

# 18. Marketing & Growth

## 18.1 Strategy
- Organic growth (SEO, sharing)
- Paid ads (Google, Meta)

## 18.2 Features
- Referral system
- Social sharing (WhatsApp)

---

# 19. MVP Scope

## Include
- Listings & Categories
- Basic Search
- Payment Integration
- Admin Approval
- Email Notifications

## Exclude (Phase 2)
- WhatsApp notifications
- Real-time chat (start simple)
- AI recommendations
- Advanced search (Elasticsearch)

---

# 20. Future Enhancements

- AI-based recommendations
- Fraud detection
- Advanced analytics dashboard
- Multi-language support
- Mobile app (if starting with web)

---