<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Bechke Marketplace Monetization &amp; Moderation</h1><h2>Overview</h2><p>The current Bechke platform allows users to create and publish vehicle listings immediately. There is no payment requirement, moderation process, subscription management, or seller notification system.</p><p>This initiative introduces:</p><ul><li><p>Subscription-based listing monetization</p></li><li><p>Admin review and approval workflow</p></li><li><p>Listing lifecycle management</p></li><li><p>Push and email notifications</p></li><li><p>Dealer subscription plans</p></li><li><p>Listing expiry management</p></li></ul><hr><h1>Current Marketplace Flow</h1><p>Today:</p><pre><code class="language-text">Create Listing
      ↓
ACTIVE
      ↓
Visible to Buyers
</code></pre><p>Problems:</p><ul><li><p>No revenue generation</p></li><li><p>No moderation</p></li><li><p>Spam/fraud listings can be published</p></li><li><p>No seller notifications</p></li><li><p>No dealer inventory management</p></li><li><p>No listing lifecycle tracking</p></li></ul><hr><h1>Future Marketplace Flow</h1><pre><code class="language-text">Create Listing
      ↓
Select Subscription Plan
      ↓
Make Payment
      ↓
Submit For Review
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
</code></pre><hr><h1>Listing Lifecycle</h1><p>The listing lifecycle becomes the source of truth across all services.</p><pre><code class="language-text">DRAFT
   ↓
PAYMENT_PENDING
   ↓
PAYMENT_COMPLETED
   ↓
SUBMITTED
   ↓
UNDER_REVIEW

 ┌───────────────┬───────────────┐
 │               │
 ▼               ▼

REJECTED      PUBLISHED
 │               │
 ▼               ▼

EDIT        SOLD / EXPIRED
 │
 ▼

RESUBMIT
 │
 └──────► SUBMITTED
</code></pre><hr><h1>Status Definitions</h1><h2>DRAFT</h2><p>Listing has been created.</p><ul><li><p>Visible only to seller</p></li><li><p>Can be edited</p></li><li><p>Not visible to buyers</p></li></ul><hr><h2>PAYMENT_PENDING</h2><p>User has selected a subscription plan.</p><ul><li><p>Payment initiated</p></li><li><p>Listing cannot be reviewed</p></li></ul><hr><h2>PAYMENT_COMPLETED</h2><p>Payment has been successfully verified.</p><ul><li><p>Subscription activated</p></li><li><p>Listing eligible for review</p></li></ul><hr><h2>SUBMITTED</h2><p>Seller has submitted the listing.</p><ul><li><p>Waiting in review queue</p></li></ul><hr><h2>UNDER_REVIEW</h2><p>Admin is reviewing the listing.</p><ul><li><p>Not visible publicly</p></li></ul><hr><h2>REJECTED</h2><p>Listing rejected by admin.</p><ul><li><p>Rejection reason required</p></li><li><p>Seller can edit</p></li><li><p>Seller can resubmit</p></li></ul><hr><h2>PUBLISHED</h2><p>Listing approved.</p><ul><li><p>Visible in marketplace</p></li><li><p>Searchable</p></li><li><p>Buyers can send messages</p></li></ul><hr><h2>EXPIRED</h2><p>Subscription expired.</p><ul><li><p>Removed from search results</p></li><li><p>Not publicly visible</p></li></ul><hr><h2>SOLD</h2><p>Seller marked vehicle as sold.</p><ul><li><p>Archived</p></li><li><p>No longer searchable</p></li></ul><hr><h1>User Journeys</h1><h2>Individual Seller</h2><pre><code class="language-text">Create Listing
      ↓
Select Plan
      ↓
Pay
      ↓
Submit
      ↓
Review
      ↓
Publish
      ↓
Receive Leads
      ↓
Sold / Expired
</code></pre><hr><h2>Dealer</h2><pre><code class="language-text">Purchase Dealer Plan
          ↓
Create Multiple Listings
          ↓
Manage Inventory
          ↓
Receive Leads
          ↓
Renew Subscription
</code></pre><hr><h2>Admin</h2><pre><code class="language-text">Login
   ↓
Review Queue
   ↓
Approve / Reject
   ↓
Monitor Marketplace
</code></pre><hr><h1>Subscription Model</h1><h2>Individual Plans</h2>
Plan | Duration | Active Listings
-- | -- | --
Weekly | 7 Days | 1
Monthly | 30 Days | 1
Six Month | 180 Days | 1
Yearly | 365 Days | 1

<hr><h1>Subscription Rules</h1><h3>Rule 1</h3><p>A listing cannot be submitted without payment.</p><h3>Rule 2</h3><p>Every published listing must have an active subscription.</p><h3>Rule 3</h3><p>Users cannot exceed subscription quota limits.</p><h3>Rule 4</h3><p>Expired subscriptions automatically expire listings.</p><h3>Rule 5</h3><p>Rejected listings can be resubmitted without additional payment if the subscription is still active.</p><h3>Rule 6</h3><p>If a subscription expires before resubmission, the seller must purchase a new subscription.</p><hr><h1>Moderation Workflow</h1><h2>Approval Flow</h2><pre><code class="language-text">SUBMITTED
     ↓
UNDER_REVIEW
     ↓
PUBLISHED
</code></pre><hr><h2>Rejection Flow</h2><pre><code class="language-text">SUBMITTED
     ↓
UNDER_REVIEW
     ↓
REJECTED
     ↓
Edit Listing
     ↓
RESUBMIT
     ↓
UNDER_REVIEW
</code></pre><hr><h1>Rejection Rules</h1><p>Administrators must provide a rejection reason.</p><p>Examples:</p><ul><li><p>Missing images</p></li><li><p>Duplicate listing</p></li><li><p>Invalid pricing</p></li><li><p>Incomplete information</p></li><li><p>Suspicious or fraudulent content</p></li></ul><hr><h1>Notification Requirements</h1><h2>Payment Successful</h2><p>Seller receives:</p><p>"Your payment was successful. Your listing is now under review."</p><hr><h2>Listing Approved</h2><p>Seller receives:</p><p>"Your listing is now live."</p><hr><h2>Listing Rejected</h2><p>Seller receives:</p><p>"Your listing was rejected. Please review the comments and resubmit."</p><hr><h2>Listing Expired</h2><p>Seller receives:</p><p>"Your listing has expired. Renew your subscription to reactivate it."</p><hr><h2>New Buyer Message</h2><p>Seller receives:</p><p>"You have received a new message regarding your listing."</p><hr><h1>Mobile Application Changes</h1><h2>New Subscription Flow</h2><pre><code class="language-text">Create Listing
      ↓
Choose Plan
      ↓
Razorpay Payment
      ↓
Payment Verification
      ↓
Ad Submitted For Review
</code></pre><hr><h2>My Listings</h2><p>Status badges:</p><ul><li><p>DRAFT</p></li><li><p>UNDER REVIEW</p></li><li><p>PUBLISHED</p></li><li><p>REJECTED</p></li><li><p>EXPIRED</p></li><li><p>SOLD</p></li></ul><hr><h2>Rejected Listings</h2><p>Seller can:</p><pre><code class="language-text">View Reason
     ↓
Edit Listing
     ↓
Resubmit
</code></pre><hr><h1>Admin Portal</h1><p>Administrators can:</p><ul><li><p>View pending review queue</p></li><li><p>Approve listings</p></li><li><p>Reject listings</p></li><li><p>View review history</p></li><li><p>View users</p></li><li><p>View subscriptions</p></li></ul><hr><h1>Migration Requirements</h1><p>Existing listings with:</p><pre><code class="language-text">ACTIVE
</code></pre><p>must be migrated to:</p><pre><code class="language-text">PUBLISHED
</code></pre><p>during application startup.</p><hr><h1>Milestone 1 – Subscription Platform</h1><h2>Goal</h2><p>Introduce monetization.</p><h3>Deliverables</h3><ul><li><p>Subscription Plans</p></li><li><p>Razorpay Integration</p></li><li><p>Payment Verification</p></li><li><p>Subscription Tracking</p></li><li><p>Quota Enforcement</p></li></ul><h3>Success Criteria</h3><p>A listing cannot be published without payment.</p><hr><h1>Milestone 2 – Marketplace Moderation</h1><h2>Goal</h2><p>Introduce review and approval workflow.</p><h3>Deliverables</h3><ul><li><p>Admin Review Queue</p></li><li><p>Approval Workflow</p></li><li><p>Rejection Workflow</p></li><li><p>Resubmission Workflow</p></li></ul><h3>Success Criteria</h3><p>No listing becomes visible without approval.</p><hr><h1>Milestone 3 – Notification Platform</h1><h2>Goal</h2><p>Keep sellers informed.</p><h3>Deliverables</h3><ul><li><p>Push Notifications</p></li><li><p>Email Notifications</p></li><li><p>Notification History</p></li></ul><h3>Success Criteria</h3><p>Sellers receive lifecycle notifications automatically.</p><hr><h1>Milestone 4 – Dealer Plans</h1><h2>Goal</h2><p>Support business sellers.</p><h3>Deliverables</h3><ul><li><p>Starter Plan</p></li><li><p>Professional Plan</p></li><li><p>Dealer Pro Plan</p></li><li><p>Quota Enforcement</p></li></ul><h3>Success Criteria</h3><p>Businesses can manage multiple active listings.</p><hr><h1>Definition of Done</h1><p>The marketplace enhancement is complete when:</p><ol><li><p>Listings require an active subscription.</p></li><li><p>Payments are verified through Razorpay.</p></li><li><p>Listings require admin approval.</p></li><li><p>Rejected listings can be edited and resubmitted.</p></li><li><p>Active subscriptions allow free resubmission.</p></li><li><p>Expired subscriptions automatically expire listings.</p></li><li><p>Sellers receive push and email notifications.</p></li><li><p>Dealer plans support multiple active listings.</p></li><li><p>Only approved listings appear in search results.</p></li><li><p>Existing ACTIVE listings are migrated to PUBLISHED.</p></li><li><p>Sellers can track listing status throughout the lifecycle.</p></li></ol></body></html><!--EndFragment-->
</body>
</html>