# Bechke – Product Requirements

## 1. User Types & Profiles

### User Types
- Guest (default user)
- Buyer
- Seller
- Business User (organization-based sellers)
- Admin / Staff

### Capabilities
- Guest users can browse and search listings without login
- Buyers & Sellers can:
  - Create and manage profiles
  - Save preferences (future scope)

### Business Users
- Organization-based accounts with:
  - Multiple users (RBAC: Owner, Staff)
  - Centralized listing and subscription management

---

## 2. Listings & Categories

### Categories

#### Fashion
- Subcategories:
  - Clothes, Shoes, Socks, Belt, Bags, Others
- Filters:
  - Men / Women / Kids / Other

#### Furniture
- Subcategories:
  - Sofa, Dining, Decor, Kitchen, Bathroom, Bedroom, Garden, Other

#### Properties
- Subcategories:
  - Commercial, Residence, PG & Guest House, Lands & Plot, Other
- Filters:
  - Rent / Sale  
  - Type (Flat/Apartment, House/Villa, Farm)  
  - BHK, Bathrooms, Furnishing  

#### Electronics & Appliances
- Subcategories:
  - Mobile Phones, Tablets, Laptops, Computers, Accessories, TV, Fridge, Camera, AC, Washing Machine, Kitchen Appliances, Others
- Filters:
  - Brand

#### Vehicles
- Subcategories:
  - Cars, Bikes, Scooters, Bicycles, Parts, Others
- Filters:
  - Brand, Year, Fuel, Transmission, KM Driven, Ownership

---

### Listing Capabilities
- Sellers can:
  - Post listings under single or multiple categories
  - Add images, description, and pricing

### Listing Fields
- Title
- Description
- Category & Subcategory
- Location
- Price (optional depending on category)

### Listing Lifecycle

---

## 3. Search & Discovery

### Buyer Capabilities
- View individual listings
- View all listings from a seller

### Search Filters
- Location:
  - Country, City, Neighbourhood
- Category:
  - Subcategory-based filtering
- Keyword:
  - Ad title / description

### Enhancements (Future Scope)
- Sorting:
  - Latest, Price, Popularity
- AI-based recommendations

---

## 4. Pricing & Monetization

### Listing Pricing (Initial)
- Weekly: ₹500
- Monthly: ₹1200
- 6 Months: ₹5000
- Yearly: ₹9000

### Featured Listings
- Additional fee: ₹1000
- Benefits:
  - Higher visibility
  - Top search placement

---

## 5. Subscription Plans

### User Segments
- Premium Users
- Business Users

### Plans
- Weekly
- Monthly

### Benefits
- Free or discounted listings
- Featured listings included
- Higher posting limits

---

## 6. Payment System
- Support:
  - UPI, Cards, Net Banking

### Features
- Subscription payments
- Listing payments
- Invoice/receipt generation
- Payment status tracking
- Webhook handling

---

## 7. Notification System

### Channels
- Email
- WhatsApp
- In-app notifications

### Events
- Ad published
- Payment confirmation
- Subscription updates
- Admin approval/rejection

---

## 8. Messaging System (Buyer ↔ Seller)
- Chat enabled only after mutual consent

### Features
- Real-time messaging
- 30-day message retention (auto-delete)

### Optional Enhancements
- Spam reporting
- Read receipts

---

## 9. Admin & Moderation System

### Capabilities
- Admin login
- Dashboard to:
  - View listings
  - Verify payment status
  - Approve/reject ads

### Workflow

### Requirements
- Audit logs
- Notification for pending approvals
- Search & filtering

---

## 10. Monitoring & Reliability

### Observability
- Centralized logging
- Distributed tracing

### Alerts
- Application failures
- Payment failures
- Notification failures

### SRE
- SLA/SLO definition
- Health checks

---

## 11. Deployment & Infrastructure

### Cloud Options
- AWS
- GCP

### Goals
- Low-cost deployment
- High scalability

### Approach
- CI/CD pipelines
- Infrastructure as Code
- Serverless (for cost optimization)

---

## 12. Cost Optimization
- Use free-tier services
- Prefer managed services
- Auto-scaling
- Optimize storage and compute

---

## 13. Marketing & Growth
- Partner with digital marketing agency

### Channels
- SEO / SEM
- Social media campaigns

### Optional
- Referral system
- Promotional credits