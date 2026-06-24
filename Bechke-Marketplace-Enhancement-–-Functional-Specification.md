# Plan: Three New Microservices — Admin, Subscription/Payment, Notification

## Context
The current Bechke system has no ad approval workflow, no monetisation, and no user notifications. All ads go live immediately (`ACTIVE`) with no payment gate or admin oversight. Three new services will introduce a full ad lifecycle (Draft → Published → Expired), Razorpay-based subscriptions, admin approval, and email/push notifications.

---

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

### `ad-status-events` payload
```json
{
  "vehicleSourceId": "string",
  "sellerKeycloakId": "string",
  "sellerEmail": "string",
  "vehicleTitle": "string",
  "newStatus": "SUBMITTED | PAYMENT_PENDING | PAYMENT_COMPLETED | UNDER_REVIEW | PUBLISHED | REJECTED | EXPIRED",
  "reason": "string (nullable)",
  "changedAt": "ISO-8601"
}
```

---

## 1. subscription-service (port 9195)

### Database (Flyway, MySQL)

**subscription_plan**
```sql
plan_id       BIGINT PK AUTO_INCREMENT
plan_name     VARCHAR(64) NOT NULL   -- WEEKLY, MONTHLY, SIX_MONTH, YEARLY, STARTER, PROFESSIONAL, DEALER_PRO
user_type     ENUM('INDIVIDUAL','BUSINESS') NOT NULL
price_paise   BIGINT NOT NULL        -- stored in paise (₹ × 100)
duration_days INT NOT NULL
max_active_ads INT NOT NULL DEFAULT 1  -- 1 for individual plans, 15/60/200 for biz
description   TEXT
active        BOOLEAN DEFAULT TRUE
```

**Seed data (V1 migration):**
| plan_name | user_type | price_paise | duration_days | max_active_ads |
|---|---|---|---|---|
| WEEKLY | INDIVIDUAL | 50000 | 7 | 1 |
| MONTHLY | INDIVIDUAL | 120000 | 30 | 1 |
| SIX_MONTH | INDIVIDUAL | 500000 | 180 | 1 |
| YEARLY | INDIVIDUAL | 900000 | 365 | 1 |
| STARTER | BUSINESS | 499900 | 30 | 15 |
| PROFESSIONAL | BUSINESS | 1299900 | 30 | 60 |
| DEALER_PRO | BUSINESS | 2999900 | 30 | 200 |

**user_subscription**
```sql
subscription_id   BIGINT PK AUTO_INCREMENT
keycloak_id       VARCHAR(64) NOT NULL INDEX
organization_id   BIGINT NULL
plan_id           BIGINT FK → subscription_plan
vehicle_source_id VARCHAR(128) NULL INDEX  -- null for org-level subscriptions
status            ENUM('ACTIVE','EXPIRED','CANCELLED') DEFAULT 'ACTIVE'
starts_at         DATETIME NOT NULL
expires_at        DATETIME NOT NULL
razorpay_sub_id   VARCHAR(128)            -- for recurring
created_at, updated_at
```

**payment_transaction**
```sql
transaction_id    BIGINT PK AUTO_INCREMENT
subscription_id   BIGINT FK → user_subscription
razorpay_order_id VARCHAR(128) UNIQUE
razorpay_payment_id VARCHAR(128)
razorpay_signature  VARCHAR(512)
amount_paise      BIGINT NOT NULL
status            ENUM('CREATED','PAID','FAILED','REFUNDED') DEFAULT 'CREATED'
created_at, updated_at
```

### REST Endpoints (gateway prefix `/subscriptions/**` → `/api/v1/**`)

```
GET  /api/v1/subscriptions/plans                   list available plans (public)
POST /api/v1/subscriptions/create-order            create Razorpay order → returns orderId + amount
     body: { planId, vehicleSourceId? }
POST /api/v1/subscriptions/verify-payment          verify Razorpay signature → activate subscription
     body: { razorpayOrderId, razorpayPaymentId, razorpaySignature }
GET  /api/v1/subscriptions/my                      current user's subscriptions (X-User-Id)
POST /api/v1/subscriptions/{id}/cancel             cancel + refund if within 24h
GET  /api/v1/subscriptions/active-ad-count         how many active ads user has vs plan limit
```

### Razorpay Flow
1. `POST /create-order` → call Razorpay Orders API → store `payment_transaction` (status=CREATED) → return `{ orderId, amount, currency: "INR", keyId }`
2. Mobile opens Razorpay SDK checkout
3. On success, mobile calls `POST /verify-payment` with signature
4. Backend HMAC-SHA256 verifies signature using `RAZORPAY_KEY_SECRET`
5. On valid: update `payment_transaction` (PAID), update `user_subscription` (ACTIVE), publish `ad-status-events` with `PAYMENT_COMPLETED`

### Kafka (producer)
After payment verified → publish `ad-status-events`:
```json
{ "vehicleSourceId": "...", "newStatus": "PAYMENT_COMPLETED", ... }
```

### Config (env vars)
```
RAZORPAY_KEY_ID=rzp_test_xxx
RAZORPAY_KEY_SECRET=yyy
SUBSCRIPTION_DB_URL=jdbc:mysql://mysql:3306/subscription_db
```

---

## 2. admin-service (port 9194)

### Database (Flyway, MySQL)

**admin_listing_review**
```sql
review_id         BIGINT PK AUTO_INCREMENT
vehicle_source_id VARCHAR(128) NOT NULL UNIQUE INDEX
seller_keycloak_id VARCHAR(64) NOT NULL
vehicle_title     VARCHAR(256)
status            ENUM('PENDING','APPROVED','REJECTED') DEFAULT 'PENDING'
reviewed_by       VARCHAR(64) NULL   -- admin's Keycloak sub
rejection_reason  TEXT NULL
submitted_at      DATETIME NOT NULL
reviewed_at       DATETIME NULL
```

### REST Endpoints (gateway prefix `/admin/**` → `/api/v1/admin/**`)
All require `admin` Keycloak role — gateway filter checks `X-User-Roles` contains `admin`.

```
GET  /api/v1/admin/listings/pending          paginated queue of PENDING reviews
GET  /api/v1/admin/listings/reviewed         paginated history (APPROVED + REJECTED)
POST /api/v1/admin/listings/{id}/approve     approve + publish ad
POST /api/v1/admin/listings/{id}/reject      reject with required `reason` body field
GET  /api/v1/admin/users                     list users (proxies to search-listing-service /persons)
GET  /api/v1/admin/subscriptions             proxies subscription-service for admin visibility
```

### Kafka
- **Consumer** (`ad-status-events`): on `PAYMENT_COMPLETED` → create `admin_listing_review` row (status=PENDING)
- **Producer** (`ad-status-events`): on approve → publish `PUBLISHED`; on reject → publish `REJECTED`

### Keycloak: `admin` realm role
Add manually via Keycloak admin console. Gateway routing filter: only allow `/admin/**` for requests where `X-User-Roles` contains `admin`.

---

## 3. notification-service (port 9196)

### Database (Flyway, MySQL)

**device_token**
```sql
token_id      BIGINT PK AUTO_INCREMENT
keycloak_id   VARCHAR(64) NOT NULL INDEX
fcm_token     VARCHAR(512) NOT NULL
platform      ENUM('IOS','ANDROID') NOT NULL
updated_at    DATETIME NOT NULL
UNIQUE(keycloak_id, platform)
```

**notification_log**
```sql
notification_id BIGINT PK AUTO_INCREMENT
keycloak_id     VARCHAR(64) NOT NULL INDEX
type            VARCHAR(64)  -- AD_SUBMITTED, AD_APPROVED, AD_REJECTED, MSG_RECEIVED, SUBSCRIPTION_EXPIRING
channel         ENUM('EMAIL','PUSH')
subject         VARCHAR(256)
body            TEXT
status          ENUM('SENT','FAILED') DEFAULT 'SENT'
sent_at         DATETIME NOT NULL
```

### REST Endpoints (gateway prefix `/notifications/**` → `/api/v1/notifications/**`)
```
POST /api/v1/notifications/device-token   register FCM token
     body: { fcmToken, platform: "IOS|ANDROID" }
GET  /api/v1/notifications/my             notification history (paginated)
```

### Kafka Consumer (`ad-status-events` + `vehicle-ads`)
| Event | Email | Push |
|---|---|---|
| `PAYMENT_COMPLETED` | "Your ad is under review" | Yes |
| `PUBLISHED` | "Your ad is now live!" | Yes |
| `REJECTED` | "Your ad was rejected: {reason}" | Yes |
| `EXPIRED` | "Your ad has expired — renew?" | Yes |
| vehicle-ads CREATE (to seller) | — | "New message received" (when msg service adds this) |

### Tech
- **Email**: Spring `JavaMailSender` + SMTP (Gmail/SendGrid). Template: simple HTML via Thymeleaf
- **Push**: Firebase Admin SDK (`FirebaseMessaging.send(Message)`)
- SMS: deferred (placeholder interface `SmsGateway` with no-op impl)

### Config
```
MAIL_HOST=smtp.gmail.com
MAIL_USERNAME=noreply@bechke.com
MAIL_PASSWORD=xxx
FCM_SERVICE_ACCOUNT_JSON_PATH=/config/firebase-adminsdk.json
NOTIFICATION_DB_URL=jdbc:mysql://mysql:3306/notification_db
```

---

## 4. admin-web (React + Vite)

**Location**: `C:\Bechke-Workspace\admin-web\` (new directory at workspace root)

**Stack**: React 18 + Vite + TypeScript + Tailwind CSS + shadcn/ui

**Pages / routes** (React Router v6):
```
/login                    Keycloak direct grant (username + password → /auth/login)
/listings                 pending queue with Approve / Reject buttons + pagination
/listings/reviewed        history table with filter by status
/users                    searchable user list
/subscriptions            subscription table + manual refund button
```

**Auth**: Keycloak direct grant (same pattern as bechke-mobile: POST to Keycloak token endpoint). `accessToken` stored in `localStorage`, attached as `Authorization: Bearer` to every `fetch` call. `PrivateRoute` HOC redirects to `/login` if no token. Pages only render if token contains `admin` role.

**API calls**: all go to `VITE_GATEWAY_URL/admin/...` — gateway enforces the admin role server-side too.

---

## 5. Changes to Existing Services

### vehicle-service
- Expand `listingStatus` enum values in MongoDB doc (add: `DRAFT`, `SUBMITTED`, `PAYMENT_PENDING`, `PAYMENT_COMPLETED`, `UNDER_REVIEW`, `PUBLISHED`, `REJECTED`, `EXPIRED`)
- Add Kafka consumer for `ad-status-events` topic to update vehicle status in MongoDB
- When user creates vehicle → status defaults to `DRAFT` (was `ACTIVE`)

### search-listing-service
- Add Kafka consumer for `ad-status-events` to sync status changes to `advertisement.status`
- Update `listing_status` column CHECK constraint to include new values

### gateway-service
- Add routing rules for `/admin/**`, `/subscriptions/**`, `/notifications/**`
- Add rate limiting entries for each
- Add role-check filter for `/admin/**` routes (reject 403 if `X-User-Roles` doesn't include `admin`)

### bechke-mobile
- **Subscription flow**: after `POST /vehicle` succeeds, redirect to plan selection screen `/subscribe/[vehicleId]`
- **Plan selection screen**: lists plans, calls `POST /subscriptions/create-order`, opens Razorpay SDK
- **Payment success**: calls `POST /subscriptions/verify-payment`, then shows "Ad under review" confirmation
- **Push token registration**: on login, call `POST /notifications/device-token` with Expo FCM token
- **Status display**: vehicle cards show status badge (`DRAFT`, `UNDER REVIEW`, `REJECTED`, etc.) in My Listings

---

## 6. Docker / Infrastructure

Each new service gets its own `docker-compose.yml`:
```yaml
# Example: admin-service/docker-compose.yml
services:
  admin-service:
    build: .
    ports: ["9194:9194"]
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/admin_db
      EUREKA_CLIENT_SERVICE_URL_DEFAULTZONE: http://discovery:8761/eureka
    networks: [bechke-network]
networks:
  bechke-network:
    external: true
```

MySQL for new services can share the existing MySQL instance (separate databases: `admin_db`, `subscription_db`, `notification_db`) or run separate containers.

Kafka must be confirmed in gateway's `docker-compose.yml` — add `bitnami/kafka` + `zookeeper` if not already present.

---

## 7. Gateway Routing Additions

| Public path | Target | Rewrite | Rate limit |
|---|---|---|---|
| `/admin/**` | admin-service:9194 | `/api/v1/admin/**` | 10/20 |
| `/subscriptions/**` | subscription-service:9195 | `/api/v1/subscriptions/**` | 10/20 |
| `/notifications/**` | notification-service:9196 | `/api/v1/notifications/**` | 10/20 |

---

## 8. Build Order

1. Gateway: add routes + admin role filter
2. subscription-service: plans seeded, Razorpay order/verify, Kafka producer
3. admin-service: review queue endpoints, Kafka consumer + producer
4. notification-service: Kafka consumer, email + push
5. vehicle-service: new status values + `ad-status-events` consumer
6. search-listing-service: `ad-status-events` consumer
7. admin-web: Next.js scaffold + listings queue page
8. bechke-mobile: subscribe flow + push token registration

---

## Verification

1. Create a vehicle listing (status should be `DRAFT`)
2. Call `GET /subscriptions/plans` — verify plans are seeded
3. Call `POST /subscriptions/create-order` — verify Razorpay order created (use test keys)
4. Call `POST /subscriptions/verify-payment` with test signature — verify `PAYMENT_COMPLETED` event on Kafka
5. Check admin-service `admin_listing_review` table has a new PENDING row
6. Open admin-web `/listings` — approve the listing
7. Verify vehicle status becomes `PUBLISHED` in MongoDB and MySQL
8. Verify email + push notification received by seller
9. Check `notification_log` table has entries

==================================================================================================================================
# Plan v2: Admin, Subscription/Payment, Notification Services
> Updated from `smooth-exploring-hammock.md` — addresses all gaps identified in review.

---

## What Changed from v1

| # | Gap | Fix in v2 |
|---|---|---|
| 1 | No expiry scheduler | `@Scheduled` job in subscription-service |
| 2 | No Razorpay webhook | New `/webhooks/razorpay` endpoint in subscription-service |
| 3 | Resubmission undefined + UNIQUE constraint blocks it | Removed UNIQUE, added `review_round`, defined resubmit flow |
| 4 | Message push broken (no Kafka event from conversation) | search-listing-service publishes to `message-events` topic |
| 5 | Existing ACTIVE vehicles not migrated | Mongock migration: ACTIVE → PUBLISHED |
| 6 | Ad count enforcement has no owner | vehicle-service calls subscription-service (sync check + circuit breaker) |
| 7 | Admin-web localStorage JWT risk | Auth code + PKCE flow via Keycloak login page |
| 8 | Next.js in build order | Corrected to React 18 + Vite throughout |
| 9 | Firebase SDK not explained | Full integration guide added |
| 10 | MySQL shared instance risk noted | One MySQL container, three logical databases, noted for prod |

---

## Payment Gateway: Razorpay

**Recommendation: Razorpay — confirmed as the right choice.**

| Gateway | India UPI | React Native SDK | Subscription API | Fee (approx) | Notes |
|---|---|---|---|---|---|
| **Razorpay** | Yes | Yes (official) | Yes | ~2% + GST | Best dev UX, market leader |
| Cashfree | Yes | Yes | Yes | ~1.75% + GST | Slightly cheaper, good API |
| PayU | Yes | Community only | Limited | ~2% | Older API, less DX |
| Stripe | Limited | Yes | Yes | ~3% | Great globally, weak UPI |

Razorpay has the best documentation, official React Native SDK, webhook support, and test mode. Use it.

**Razorpay keys needed:**
```
RAZORPAY_KEY_ID=rzp_test_xxx        # public, sent to mobile
RAZORPAY_KEY_SECRET=yyy             # private, backend only — never sent to client
RAZORPAY_WEBHOOK_SECRET=zzz        # separate secret for webhook signature validation
```

---

## Firebase Admin SDK — Push Notifications

### What it is and cost
Firebase Cloud Messaging (FCM) is Google's push delivery service. The **Firebase Admin SDK** is the server-side Java library your backend uses to send notifications to devices. **FCM is completely free** — no per-message cost, no tier limits on push notifications.

### Why Firebase over Expo Push Service
This app uses Expo, which has its own push service wrapping FCM/APNs. For production you should use Firebase Admin SDK directly:
- No dependency on Expo's infrastructure going down
- Richer notification payloads (data-only, badges, sound)
- Direct Firebase Console analytics and debugging
- FCM handles routing to APNs for iOS automatically

### Mobile-side token registration (Expo)
Use `getDevicePushTokenAsync()` — **not** `getExpoPushTokenAsync()` — to get the raw FCM token:

```typescript
// bechke-mobile: call on login, after notification permission granted
import * as Notifications from 'expo-notifications';
import * as Device from 'expo-device';

async function registerPushToken(token: string) {
  if (!Device.isDevice) return; // emulator has no token
  const { status } = await Notifications.requestPermissionsAsync();
  if (status !== 'granted') return;

  const deviceToken = await Notifications.getDevicePushTokenAsync();
  // deviceToken.type === 'android' | 'ios'
  // deviceToken.data === raw FCM token string

  await fetch(`${GATEWAY_URL}/notifications/device-token`, {
    method: 'POST',
    headers: { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' },
    body: JSON.stringify({ fcmToken: deviceToken.data, platform: deviceToken.type.toUpperCase() }),
  });
}
```

Call this in `AuthContext` after a successful login.

### Backend setup
1. Create a Firebase project at console.firebase.google.com (free)
2. Add Android app → download `google-services.json` → place in `bechke-mobile/android/app/`
3. Add iOS app → download `GoogleService-Info.plist` → place in `bechke-mobile/ios/`
4. For iOS: add APNs key in Firebase Console (Project Settings → Cloud Messaging → iOS app)
5. Service Account: Project Settings → Service Accounts → Generate New Private Key → save JSON
6. Mount the JSON into the notification-service Docker container at `/config/firebase-adminsdk.json`

### notification-service Java setup
```xml
<!-- pom.xml -->
<dependency>
  <groupId>com.google.firebase</groupId>
  <artifactId>firebase-admin</artifactId>
  <version>9.3.0</version>
</dependency>
```

```java
@Configuration
public class FirebaseConfig {
  @Value("${FCM_SERVICE_ACCOUNT_JSON_PATH}")
  private String serviceAccountPath;

  @Bean
  public FirebaseApp firebaseApp() throws IOException {
    FileInputStream serviceAccount = new FileInputStream(serviceAccountPath);
    FirebaseOptions options = FirebaseOptions.builder()
        .setCredentials(GoogleCredentials.fromStream(serviceAccount))
        .build();
    return FirebaseApp.initializeApp(options);
  }
}
```

```java
// Push send helper
public void sendPush(String fcmToken, String title, String body, Map<String, String> data) {
  Message message = Message.builder()
      .setToken(fcmToken)
      .setNotification(Notification.builder().setTitle(title).setBody(body).build())
      .putAllData(data)
      .build();
  try {
    FirebaseMessaging.getInstance().send(message);
  } catch (FirebaseMessagingException e) {
    if (e.getMessagingErrorCode() == MessagingErrorCode.UNREGISTERED) {
      deviceTokenRepository.deleteByFcmToken(fcmToken); // clean up stale tokens
    }
    log.error("FCM send failed: {}", e.getMessage());
  }
}
```

---

## Ad Lifecycle (Updated)

```
DRAFT  →  SUBMITTED  →  PAYMENT_PENDING  →  PAYMENT_COMPLETED
                                                     ↓
                                              UNDER_REVIEW
                                             ↙           ↘
                                        REJECTED       PUBLISHED  →  EXPIRED
                                           ↓                      →  SOLD (existing)
                                    (edit + resubmit,
                                     no extra payment
                                     if subscription active)
```

**Resubmission rule:** A seller whose ad is `REJECTED` may edit the listing and resubmit at no extra cost **if their subscription is still `ACTIVE`**. If the subscription has expired they must purchase again.

**Migration:** All existing MongoDB documents with `listingStatus = "ACTIVE"` are renamed to `PUBLISHED` via a Mongock migration at vehicle-service startup.

---

## Service Inventory

| Service | Port | DB | Kafka role |
|---|---|---|---|
| admin-service | 9194 | MySQL (`admin_db`) | consumer + producer |
| subscription-service | 9195 | MySQL (`subscription_db`) | consumer + producer |
| notification-service | 9196 | MySQL (`notification_db`) | consumer only |
| admin-web | — | — | none (calls gateway APIs) |

All three register with Eureka. All join `bechke-network` (`external: true`).

---

## Kafka Topics

| Topic | Producer | Consumers |
|---|---|---|
| `vehicle-ads` (existing) | vehicle-service | search-listing-service, notification-service |
| `ad-status-events` (new) | subscription-service, admin-service | vehicle-service, search-listing-service, notification-service |
| `message-events` (new) | search-listing-service | notification-service |

### `ad-status-events` payload
```json
{
  "vehicleSourceId": "string",
  "sellerKeycloakId": "string",
  "sellerEmail": "string",
  "vehicleTitle": "string",
  "newStatus": "SUBMITTED | PAYMENT_PENDING | PAYMENT_COMPLETED | UNDER_REVIEW | PUBLISHED | REJECTED | EXPIRED",
  "reason": "string (nullable — populated for REJECTED and EXPIRED)",
  "changedAt": "ISO-8601"
}
```

### `message-events` payload (new)
```json
{
  "conversationId": "long",
  "vehicleSourceId": "string",
  "vehicleTitle": "string",
  "senderKeycloakId": "string",
  "senderName": "string",
  "recipientKeycloakId": "string",
  "messagePreview": "string (first 80 chars)",
  "sentAt": "ISO-8601"
}
```

---

## 1. subscription-service (port 9195)

### Database (Flyway, MySQL — `subscription_db`)

**subscription_plan**
```sql
plan_id       BIGINT PK AUTO_INCREMENT
plan_name     VARCHAR(64) NOT NULL   -- WEEKLY, MONTHLY, SIX_MONTH, YEARLY, STARTER, PROFESSIONAL, DEALER_PRO
user_type     ENUM('INDIVIDUAL','BUSINESS') NOT NULL
price_paise   BIGINT NOT NULL
duration_days INT NOT NULL
max_active_ads INT NOT NULL DEFAULT 1
description   TEXT
active        BOOLEAN DEFAULT TRUE
```

**Seed data (V1 migration):**
| plan_name | user_type | price_paise | duration_days | max_active_ads |
|---|---|---|---|---|
| WEEKLY | INDIVIDUAL | 50000 | 7 | 1 |
| MONTHLY | INDIVIDUAL | 120000 | 30 | 1 |
| SIX_MONTH | INDIVIDUAL | 500000 | 180 | 1 |
| YEARLY | INDIVIDUAL | 900000 | 365 | 1 |
| STARTER | BUSINESS | 499900 | 30 | 15 |
| PROFESSIONAL | BUSINESS | 1299900 | 30 | 60 |
| DEALER_PRO | BUSINESS | 2999900 | 30 | 200 |

**user_subscription**
```sql
subscription_id   BIGINT PK AUTO_INCREMENT
keycloak_id       VARCHAR(64) NOT NULL INDEX
organization_id   BIGINT NULL
plan_id           BIGINT FK → subscription_plan
vehicle_source_id VARCHAR(128) NULL INDEX   -- null for org-level; set for individual
status            ENUM('ACTIVE','EXPIRED','CANCELLED') DEFAULT 'ACTIVE'
starts_at         DATETIME NOT NULL
expires_at        DATETIME NOT NULL INDEX   -- indexed for expiry scheduler
razorpay_order_id VARCHAR(128) UNIQUE NULL  -- links subscription to payment
created_at, updated_at
```

**payment_transaction**
```sql
transaction_id      BIGINT PK AUTO_INCREMENT
subscription_id     BIGINT FK → user_subscription NULL  -- null until subscription activated
razorpay_order_id   VARCHAR(128) UNIQUE NOT NULL
razorpay_payment_id VARCHAR(128) NULL
razorpay_signature  VARCHAR(512) NULL
amount_paise        BIGINT NOT NULL
status              ENUM('CREATED','PAID','FAILED','REFUNDED') DEFAULT 'CREATED'
source              ENUM('CLIENT','WEBHOOK') NULL   -- how it was confirmed
created_at, updated_at
```

### REST Endpoints (gateway prefix `/subscriptions/**` → `/api/v1/**`)

```
GET  /api/v1/subscriptions/plans
     Lists active plans. Public.

POST /api/v1/subscriptions/create-order
     body: { planId, vehicleSourceId? }
     Requires X-User-Id.
     Creates Razorpay order → stores payment_transaction (CREATED) + user_subscription (pending)
     Returns: { orderId, amount, currency: "INR", keyId }

POST /api/v1/subscriptions/verify-payment
     body: { razorpayOrderId, razorpayPaymentId, razorpaySignature }
     Requires X-User-Id.
     HMAC-SHA256 verify: sha256(orderId + "|" + paymentId, RAZORPAY_KEY_SECRET)
     On valid: update payment_transaction (PAID, source=CLIENT)
               activate user_subscription
               publish ad-status-events (PAYMENT_COMPLETED)
     Idempotent: if already PAID, return 200 without reprocessing.

POST /api/v1/subscriptions/webhooks/razorpay
     No auth header — Razorpay calls this server-to-server.
     Validate X-Razorpay-Signature header using RAZORPAY_WEBHOOK_SECRET (not KEY_SECRET).
     Handle events: payment.captured → same activation as verify-payment (source=WEBHOOK)
     Idempotent: check payment_transaction.status before processing.
     Always return 200 to Razorpay (even on duplicate events).
     Gateway must whitelist this path for unauthenticated access.

GET  /api/v1/subscriptions/my
     Returns current user's subscriptions. Requires X-User-Id.

GET  /api/v1/subscriptions/check-quota
     Query params: keycloakId, organizationId (optional)
     Called internally by vehicle-service before creating a vehicle.
     Returns: { allowed: boolean, activeAds: int, maxAds: int }
     Logic:
       - Individual: count vehicle_source_id subscriptions where status=ACTIVE and keycloak_id matches
         and compare against plan.max_active_ads
       - Business: find ACTIVE subscription by organization_id, compare active ad count vs max_active_ads

POST /api/v1/subscriptions/{id}/cancel
     Cancel + mark CANCELLED. Refund if payment < 24h old (call Razorpay Refund API).
```

### Expiry Scheduler (NEW)

Add to subscription-service — runs daily at 02:00:

```java
@Scheduled(cron = "0 0 2 * * *")
public void expireSubscriptions() {
  List<UserSubscription> expired = subscriptionRepo
      .findByStatusAndExpiresAtBefore(SubscriptionStatus.ACTIVE, LocalDateTime.now());
  for (UserSubscription sub : expired) {
    sub.setStatus(SubscriptionStatus.EXPIRED);
    subscriptionRepo.save(sub);
    // publish EXPIRED event for each vehicle covered by this subscription
    if (sub.getVehicleSourceId() != null) {
      kafkaTemplate.send("ad-status-events", AdStatusEvent.builder()
          .vehicleSourceId(sub.getVehicleSourceId())
          .sellerKeycloakId(sub.getKeycloakId())
          .newStatus("EXPIRED")
          .reason("Subscription expired")
          .changedAt(Instant.now())
          .build());
    }
    // for org subscriptions: query all PUBLISHED vehicles for org → publish EXPIRED for each
  }
}
```

### Config
```
RAZORPAY_KEY_ID=rzp_test_xxx
RAZORPAY_KEY_SECRET=yyy
RAZORPAY_WEBHOOK_SECRET=zzz
SUBSCRIPTION_DB_URL=jdbc:mysql://mysql:3306/subscription_db
```

---

## 2. admin-service (port 9194)

### Database (Flyway, MySQL — `admin_db`)

**admin_listing_review**
```sql
review_id          BIGINT PK AUTO_INCREMENT
vehicle_source_id  VARCHAR(128) NOT NULL
review_round       INT NOT NULL DEFAULT 1          -- increments on each resubmission
seller_keycloak_id VARCHAR(64) NOT NULL INDEX
vehicle_title      VARCHAR(256)
status             ENUM('PENDING','APPROVED','REJECTED') DEFAULT 'PENDING'
reviewed_by        VARCHAR(64) NULL
rejection_reason   TEXT NULL
submitted_at       DATETIME NOT NULL
reviewed_at        DATETIME NULL

UNIQUE KEY uq_vehicle_round (vehicle_source_id, review_round)
INDEX idx_status (status)
```

The `vehicle_source_id` column is **no longer UNIQUE** — multiple rounds are allowed. The application layer ensures only one `PENDING` row exists per `vehicle_source_id` at a time.

### Resubmission flow (NEW)

```
Seller edits REJECTED listing (PUT /vehicle/{id}) → vehicle stays REJECTED
Seller clicks "Resubmit" in mobile
  → Mobile calls POST /subscriptions/check-quota → subscription still ACTIVE?
    → Yes: POST /vehicle/{id}/resubmit (new vehicle-service endpoint)
        → vehicle-service sets status = SUBMITTED
        → publishes ad-status-events (SUBMITTED)
    → No (subscription expired): mobile redirects to plan selection → pay again
```

`POST /vehicle/{id}/resubmit` in vehicle-service:
- Owner-only (X-User-Id == ownerId)
- Only allowed if current status is REJECTED
- Sets status = SUBMITTED → publishes SUBMITTED event

admin-service Kafka consumer on SUBMITTED: finds existing review rows for this vehicle, determines next `review_round = max(review_round) + 1`, inserts new PENDING row.

### REST Endpoints (gateway prefix `/admin/**` → `/api/v1/admin/**`)
All require `admin` Keycloak role — gateway filter rejects 403 if `X-User-Roles` does not contain `admin`.

```
GET  /api/v1/admin/listings/pending
     Paginated queue of PENDING reviews (latest round per vehicle).

GET  /api/v1/admin/listings/reviewed
     Paginated history (APPROVED + REJECTED across all rounds).
     Filter: ?status=APPROVED|REJECTED&from=&to=

POST /api/v1/admin/listings/{reviewId}/approve
     Sets review status = APPROVED, records reviewed_by + reviewed_at.
     Publishes ad-status-events (PUBLISHED).

POST /api/v1/admin/listings/{reviewId}/reject
     body: { reason: "string (required)" }
     Sets review status = REJECTED, stores rejection_reason.
     Publishes ad-status-events (REJECTED).

GET  /api/v1/admin/users
     Proxies GET /api/v1/persons to search-listing-service (via WebClient/service discovery).

GET  /api/v1/admin/subscriptions
     Proxies GET /api/v1/subscriptions/all to subscription-service (admin visibility).
```

### Kafka

**Consumer** (`ad-status-events`):
- `SUBMITTED` → insert new `admin_listing_review` row (PENDING, next round)
- `PAYMENT_COMPLETED` → no action needed (subscription-service already published SUBMITTED as next step)

Wait — clarification on event order:
```
vehicle-service POST /vehicle → status DRAFT
mobile POST /subscriptions/create-order
mobile POST /subscriptions/verify-payment
  → subscription-service publishes PAYMENT_COMPLETED
  → subscription-service then publishes SUBMITTED (triggers review queue)
admin-service consumer sees SUBMITTED → creates PENDING review row
admin approves → publishes PUBLISHED
```

**Producer** (`ad-status-events`): PUBLISHED, REJECTED.

### Keycloak: `admin` role
Add manually in Keycloak admin console → Realm roles → Create role `admin`.
Assign to admin users via Users → Role Mappings.

---

## 3. notification-service (port 9196)

### Database (Flyway, MySQL — `notification_db`)

**device_token**
```sql
token_id      BIGINT PK AUTO_INCREMENT
keycloak_id   VARCHAR(64) NOT NULL
fcm_token     VARCHAR(512) NOT NULL
platform      ENUM('IOS','ANDROID') NOT NULL
updated_at    DATETIME NOT NULL
UNIQUE(keycloak_id, platform)   -- one token per platform per user
```

**notification_log**
```sql
notification_id BIGINT PK AUTO_INCREMENT
keycloak_id     VARCHAR(64) NOT NULL INDEX
type            VARCHAR(64)
channel         ENUM('EMAIL','PUSH')
subject         VARCHAR(256)
body            TEXT
status          ENUM('SENT','FAILED') DEFAULT 'SENT'
error_message   VARCHAR(512) NULL
sent_at         DATETIME NOT NULL
```

### REST Endpoints (gateway prefix `/notifications/**` → `/api/v1/notifications/**`)

```
POST /api/v1/notifications/device-token
     body: { fcmToken, platform: "IOS|ANDROID" }
     Requires X-User-Id.
     Upserts device_token row (keycloak_id + platform is unique).

GET  /api/v1/notifications/my
     Paginated notification history for current user. Requires X-User-Id.
```

### Kafka Consumers

**`ad-status-events` consumer:**

| newStatus | Email | Push | Template |
|---|---|---|---|
| `PAYMENT_COMPLETED` | No | Yes | "Your listing is under review. We'll notify you once approved." |
| `PUBLISHED` | Yes | Yes | "Your ad '{title}' is now live!" |
| `REJECTED` | Yes | Yes | "Your ad was not approved: {reason}" |
| `EXPIRED` | Yes | Yes | "Your ad '{title}' has expired. Renew to relist." |

**`message-events` consumer (NEW):**

| Event | Email | Push |
|---|---|---|
| New message received | No | Yes — "New message from {senderName}: {messagePreview}" |

Only sends push to `recipient.keycloakId`. Does not send email for messages (too noisy).

### Email: Spring JavaMailSender + Thymeleaf

```
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=noreply@bechke.com
MAIL_PASSWORD=app_password_here
MAIL_SMTP_AUTH=true
MAIL_SMTP_STARTTLS=true
```

Template files: `src/main/resources/templates/email/ad-published.html`, `ad-rejected.html`, `ad-expired.html`.

### Push: Firebase Admin SDK

See **Firebase Admin SDK — Push Notifications** section above for full setup.

Per-event push logic:
1. Look up `device_token` by `keycloak_id` — may have 0, 1, or 2 rows (IOS + ANDROID)
2. Send to all registered tokens for that user
3. On `UNREGISTERED` FCM error → delete stale token row

### Config
```
MAIL_HOST=smtp.gmail.com
MAIL_USERNAME=noreply@bechke.com
MAIL_PASSWORD=xxx
FCM_SERVICE_ACCOUNT_JSON_PATH=/config/firebase-adminsdk.json
NOTIFICATION_DB_URL=jdbc:mysql://mysql:3306/notification_db
```

---

## 4. admin-web (React 18 + Vite + TypeScript)

**Location**: `C:\Bechke-Workspace\admin-web\`

**Stack**: React 18 + Vite + TypeScript + Tailwind CSS + shadcn/ui + React Router v6

### Auth — PKCE flow (NOT direct grant + localStorage)

Admin credentials are higher-stakes than regular users. Use Keycloak's Authorization Code + PKCE flow:

1. Admin visits `/` → app redirects to Keycloak login page (`/realms/bechke-realm/protocol/openid-connect/auth?response_type=code&code_challenge=...`)
2. Keycloak authenticates, redirects back to `/callback?code=...`
3. App exchanges code for tokens via back-channel (`/token`)
4. `accessToken` stored **in memory only** (React state / zustand store — never localStorage)
5. `refreshToken` in `sessionStorage` (survives tab reload, cleared on tab close)
6. All `fetch` calls attach `Authorization: Bearer {accessToken}` from memory
7. On token expiry: silent refresh via refresh token
8. `PrivateRoute` checks memory token + `admin` role claim; redirects to Keycloak if missing

Use `oidc-client-ts` or `@axa-fr/react-oidc` library to handle the PKCE flow rather than building it manually.

### Pages / Routes

```
/                  → redirect to /listings (or Keycloak login if not authenticated)
/callback          → PKCE code exchange handler
/listings          → pending review queue — Approve / Reject buttons + pagination
/listings/history  → reviewed history — filter by status, date range
/users             → searchable user list (calls /admin/users)
/subscriptions     → subscription table (calls /admin/subscriptions)
```

### Env vars
```
VITE_GATEWAY_URL=http://localhost:8181
VITE_KEYCLOAK_URL=http://localhost:8080
VITE_KEYCLOAK_REALM=bechke-realm
VITE_KEYCLOAK_CLIENT_ID=admin-web
```

Add `admin-web` as a **public** Keycloak client (no client secret, PKCE only).
Set valid redirect URIs: `http://localhost:5173/*` (dev), production URL.

---

## 5. Changes to Existing Services

### vehicle-service

**a) Mongock migration (V2 — ACTIVE → PUBLISHED)**
```java
@ChangeUnit(id = "rename-active-to-published", order = "002")
public class RenameActiveToPublished {
  public void execution(MongoTemplate mongoTemplate) {
    mongoTemplate.updateMulti(
        Query.query(Criteria.where("listingStatus").is("ACTIVE")),
        Update.update("listingStatus", "PUBLISHED"),
        "vehicles"
    );
  }
}
```

**b) Expand `listingStatus` enum**
Add: `DRAFT`, `SUBMITTED`, `PAYMENT_PENDING`, `PAYMENT_COMPLETED`, `UNDER_REVIEW`, `PUBLISHED`, `REJECTED`, `EXPIRED`
Default on create: `DRAFT` (was `ACTIVE`)

**c) Kafka consumer for `ad-status-events`**
Update `listingStatus` in MongoDB when status events arrive from admin-service and subscription-service.

**d) Ad count enforcement (NEW)**
Before accepting `POST /vehicle`, call subscription-service synchronously:

```java
// In VehicleService.createVehicle()
QuotaResponse quota = subscriptionClient.checkQuota(userId, organizationId); // WebClient call
if (!quota.isAllowed()) {
  throw new ResponseStatusException(HttpStatus.PAYMENT_REQUIRED,
      "Active ad limit reached. Upgrade your plan.");
}
```

Use `@CircuitBreaker` (Resilience4j): if subscription-service is unreachable, reject with 503 rather than silently allowing. Do not silently skip the check.

**e) New endpoint: `POST /vehicle/{id}/resubmit`**
Owner-only. Allowed only if current status = `REJECTED` AND subscription check passes.
Sets status = `SUBMITTED`, publishes `ad-status-events` (SUBMITTED).

### search-listing-service

**a) Kafka consumer for `ad-status-events`**
Sync `advertisement.status` when PUBLISHED, REJECTED, EXPIRED events arrive.
Expand `listing_status` CHECK constraint in Flyway migration to include new values.

**b) Publish `message-events` to Kafka (NEW)**
In `ConversationService.sendMessage()`, after saving the `Message` row:
```java
kafkaTemplate.send("message-events", MessageEvent.builder()
    .conversationId(conversation.getId())
    .vehicleSourceId(conversation.getVehicleSourceId())
    .vehicleTitle(resolveVehicleTitle(conversation.getVehicleSourceId()))
    .senderKeycloakId(senderPerson.getKeycloakId())
    .senderName(senderPerson.getFullName())
    .recipientKeycloakId(recipientPerson.getKeycloakId())
    .messagePreview(content.length() > 80 ? content.substring(0, 80) + "…" : content)
    .sentAt(Instant.now())
    .build());
```

This applies to **both** `POST /api/v1/conversations` (first message) and `POST /api/v1/conversations/{id}/messages` (replies).

### gateway-service

**a) New routing rules** (see Gateway Routing section below)

**b) Admin role filter**
New `AdminRoleFilter` (Spring Cloud Gateway `GatewayFilter`):
- Applies only to routes with predicate `Path=/admin/**`
- Reads `X-User-Roles` header (already set by `UserIdHeaderFilter`)
- If `X-User-Roles` does not contain `admin` → return 403 `{ "error": "Forbidden" }`

**c) Webhook path whitelisted**
`/subscriptions/webhooks/razorpay` must be excluded from JWT validation (Razorpay has no auth header). Add to the public paths list in `UserIdHeaderFilter`.

### bechke-mobile

**a) Subscription flow**
After `POST /vehicle` succeeds (status = DRAFT):
- Redirect to `/subscribe/[vehicleId]` screen
- Show plan options (GET /subscriptions/plans)
- User selects plan → `POST /subscriptions/create-order`
- Open Razorpay SDK with returned `orderId`
- On success → `POST /subscriptions/verify-payment`
- Show "Ad submitted for review" confirmation screen

**b) Resubmit flow (My Listings)**
Vehicle card with status `REJECTED` shows rejection reason + "Edit & Resubmit" button.
On tap → navigate to `/post-form?vehicleId=[id]&mode=edit`
On save → call `POST /vehicle/{id}/resubmit`

**c) Push token registration**
In `AuthContext.login()` after tokens are stored, call `registerPushToken(accessToken)` (see Firebase section above).

**d) Status badges in My Listings**
Vehicle cards in `/my-listings` show colour-coded status badge:
- `DRAFT` → grey
- `UNDER_REVIEW` → amber
- `PUBLISHED` → green
- `REJECTED` → red (tappable to see reason)
- `EXPIRED` → orange

---

## 6. Docker / Infrastructure

### Kafka (confirm or add)
If Kafka is not already in gateway's `docker-compose.yml`, add:
```yaml
zookeeper:
  image: bitnami/zookeeper:3.9
  environment:
    ALLOW_ANONYMOUS_LOGIN: "yes"
  networks: [bechke-network]

kafka:
  image: bitnami/kafka:3.7
  environment:
    KAFKA_BROKER_ID: 1
    KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
    KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
    ALLOW_PLAINTEXT_LISTENER: "yes"
  depends_on: [zookeeper]
  networks: [bechke-network]
```

Create topics on startup (or let Spring auto-create):
- `vehicle-ads`
- `ad-status-events`
- `message-events`

### MySQL for new services
Share the existing MySQL container. Add three logical databases:
```sql
CREATE DATABASE admin_db;
CREATE DATABASE subscription_db;
CREATE DATABASE notification_db;
```
> **Note for production:** Run these as separate MySQL instances so a bad migration in one DB cannot lock others.

### New service compose files
Each new service (`admin-service`, `subscription-service`, `notification-service`) gets its own `docker-compose.yml`:
```yaml
services:
  admin-service:
    build: .
    ports: ["9194:9194"]
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/admin_db
      EUREKA_CLIENT_SERVICE_URL_DEFAULTZONE: http://discovery:8761/eureka
      KAFKA_BOOTSTRAP_SERVERS: kafka:9092
    networks: [bechke-network]
networks:
  bechke-network:
    external: true
```

---

## 7. Gateway Routing Additions

| Public path | Target | Rewrite | Rate limit | Auth required |
|---|---|---|---|---|
| `/admin/**` | admin-service:9194 | `/api/v1/admin/**` | 10/20 | Yes + `admin` role |
| `/subscriptions/**` | subscription-service:9195 | `/api/v1/subscriptions/**` | 10/20 | Yes (except `/plans` and `/webhooks/razorpay`) |
| `/notifications/**` | notification-service:9196 | `/api/v1/notifications/**` | 10/20 | Yes |

Public exceptions (no JWT required):
- `GET /subscriptions/plans`
- `POST /subscriptions/webhooks/razorpay`

---

## 8. Build Order

1. **gateway-service**: add routes + `AdminRoleFilter` + webhook public path
2. **search-listing-service**: `ad-status-events` consumer + `message-events` producer
3. **vehicle-service**: Mongock V2 migration + new status values + `ad-status-events` consumer + quota check + resubmit endpoint
4. **subscription-service**: plans seed + create-order + verify-payment + Razorpay webhook + expiry scheduler + check-quota endpoint
5. **admin-service**: review queue + approve/reject + Kafka consumer (SUBMITTED) + producer
6. **notification-service**: Kafka consumers + Firebase push + email
7. **admin-web**: React + Vite scaffold + PKCE auth + listings queue page + history page
8. **bechke-mobile**: push token registration + subscribe flow + resubmit flow + status badges

---

## 9. Verification Checklist

1. **Migration**: create a vehicle when Kafka is up → status should be `DRAFT` (not ACTIVE). Existing ACTIVE vehicles in Mongo should show as `PUBLISHED`.
2. **Plans**: `GET /subscriptions/plans` returns 7 seeded plans.
3. **Quota check**: POST a second vehicle as an individual seller (one subscription already active) → expect 402 PAYMENT_REQUIRED.
4. **Order**: `POST /subscriptions/create-order` with test plan → returns Razorpay orderId.
5. **Verify payment (client path)**: `POST /subscriptions/verify-payment` with test HMAC signature → subscription ACTIVE, `ad-status-events` publishes SUBMITTED.
6. **Verify payment (webhook path)**: Simulate Razorpay webhook `payment.captured` → same result, idempotent if run twice.
7. **Admin review**: Open admin-web `/listings` — new PENDING row visible. Approve → vehicle-service and search-listing-service statuses become `PUBLISHED`.
8. **Reject + resubmit**: Reject an ad with a reason → mobile My Listings shows red badge + reason. Edit and resubmit → new PENDING row in admin queue (review_round = 2).
9. **Expiry**: Manually set a subscription `expires_at` to now-1h → trigger scheduler → vehicle status becomes `EXPIRED`, email + push sent.
10. **Push notification**: After publishing, check seller device receives push. After new message, check recipient device receives push.
11. **Notification log**: `GET /notifications/my` returns entries for each event above.
12. **Admin-web auth**: Visiting `/listings` without auth redirects to Keycloak login page. After login, verify token has `admin` role; without it, access is denied.



