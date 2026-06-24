## Current State

Today Bechke supports:

* User Registration & Login
* Vehicle Listings
* Search Listings
* Messaging between Buyer and Seller

Current Listing Flow:

```text
Create Listing
      ↓
ACTIVE
      ↓
Visible to Buyers
```

### Problems

* No revenue model
* No moderation process
* Spam listings can be published
* No seller notifications
* No dealer plans
* No listing lifecycle management

---

# Future State

Every listing should follow the below journey:

```text
Create Listing
      ↓
Select Subscription Plan
      ↓
Make Payment
      ↓
Admin Review
      ↓
Approved
      ↓
Published
      ↓
Receive Buyer Messages
      ↓
Sold / Expired
```

---

# Listing Lifecycle

```text
DRAFT
      ↓
PAYMENT_PENDING
      ↓
PAYMENT_COMPLETED
      ↓
SUBMITTED
      ↓
UNDER_REVIEW

      ┌───────────────┐
      │               │
      ▼               ▼

REJECTED         PUBLISHED
      │               │
      ▼               ▼

RESUBMIT       SOLD / EXPIRED
```

## Ad Lifecycle (end-to-end)

```
DRAFT  →  SUBMITTED  →  PAYMENT_PENDING  →  PAYMENT_COMPLETED
                                                      ↓
                                               UNDER_REVIEW
                                              ↙           ↘
                                         REJECTED       PUBLISHED  →  EXPIRED
                                                                   →  SOLD (existing)
```

Existing statuses `ACTIVE`, `INACTIVE`, `DELETED` are preserved; `ACTIVE` maps to `PUBLISHED` going forward.
---
---

## Service Inventory

| Service | Port | DB | Kafka role |
|---|---|---|---|
| admin-service | 9194 | MySQL | consumer + producer |
| subscription-service | 9195 | MySQL | consumer + producer |
| notification-service | 9196 | MySQL | consumer only |
| admin-web | — | — | none (calls gateway APIs) |

All three register with Eureka. All join `bechke-network` (external: true in their docker-compose.yml).

---

## Kafka Topics

| Topic | Producer | Consumers |
|---|---|---|
| `vehicle-ads` (existing) | vehicle-service | search-listing, notification-service |
| `ad-status-events` (new) | subscription-service, admin-service | vehicle-service, search-listing-service, notification-service |
| `notification-events` (new) | any service | notification-service |
# Status Definitions

## DRAFT

Listing created by seller.

Not visible to buyers.

---

## PAYMENT_PENDING

User selected a subscription plan.

Payment is in progress.

---

## PAYMENT_COMPLETED

Payment successfully verified.

Listing can now enter review process.

---

## SUBMITTED

Seller submitted listing for review.

Waiting for admin action.

---

## UNDER_REVIEW

Admin is reviewing listing.

Not visible to buyers.

---

## REJECTED

Admin rejected listing.

Seller must edit and resubmit.

---

## PUBLISHED

Admin approved listing.

Visible in marketplace.

Searchable by buyers.

---

## EXPIRED

Subscription expired.

Listing removed from marketplace.

---

## SOLD

Seller marked vehicle as sold.

Listing archived.

---

# Phase 1 - Subscription Platform

## Goal

Introduce marketplace monetization.

## Deliverables

* Subscription Plans
* Razorpay Integration
* Payment Verification
* Subscription Management
* Listing Quota Management

## User Flow

```text
Create Listing
      ↓
Select Plan
      ↓
Pay
      ↓
Payment Verified
```

## Success Criteria

User cannot publish a listing without payment.

---

# Phase 2 - Admin Moderation

## Goal

Introduce listing review and approval.

## Deliverables

* Admin Service
* Review Queue
* Approve Listing
* Reject Listing
* Resubmission Flow

## User Flow

```text
Payment Completed
        ↓
Submit Listing
        ↓
Admin Review

      ┌───────┐
      │       │

 Approved   Rejected
      │       │
      ▼       ▼

 Published  Edit
               ↓
          Resubmit
```

## Success Criteria

No listing becomes visible without admin approval.

---

# Phase 3 - Notifications

## Goal

Keep sellers informed.

## Deliverables

* Push Notifications
* Email Notifications
* Firebase Integration

## Notifications

### Payment Successful

Your listing is awaiting review.

### Listing Approved

Your listing is now live.

### Listing Rejected

Your listing requires updates.

### Listing Expired

Your subscription has expired.

### New Buyer Message

You received a new message.

---

# Phase 4 - Dealer Plans

## Goal

Support businesses and dealerships.

## Deliverables

### Individual Plans

* Weekly
* Monthly
* Six Month
* Yearly

### Dealer Plans

* Starter
* Professional
* Dealer Pro

## Business Rule

Dealers can manage multiple active listings based on their subscription quota.

---

# Final Marketplace Experience

```text
Seller Creates Listing
           ↓
Select Subscription
           ↓
Pay
           ↓
Submit
           ↓
Admin Review
           ↓
Published
           ↓
Buyer Messages
           ↓
Sold / Expired
```
**Seed data (V1 migration):**
| plan_name | user_type | price_paise | duration_days | max_active_ads |
|---|---|---|---|---|
| WEEKLY | INDIVIDUAL | 5000 | 7 | 1 |
| MONTHLY | INDIVIDUAL | 12000 | 30 | 1 |
| SIX_MONTH | INDIVIDUAL | 50000 | 180 | 1 |
| YEARLY | INDIVIDUAL | 90000 | 365 | 1 |
| STARTER | BUSINESS | 499900 | 30 | 15 |
| PROFESSIONAL | BUSINESS | 1299900 | 30 | 60 |
| DEALER_PRO | BUSINESS | 2999900 | 30 | 200 |

**user_subscription**
---

# Definition of Done

The marketplace enhancement is complete when:

1. Listings require an active subscription.
2. Payments are verified through Razorpay.
3. Listings require admin approval.
4. Rejected listings can be resubmitted.
5. Sellers receive notifications.
6. Expired subscriptions automatically expire listings.
7. Dealer plans support multiple listings.
8. Only approved listings are visible in search.
9. Existing ACTIVE listings are migrated to PUBLISHED.

```
```
