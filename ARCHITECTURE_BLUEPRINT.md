# Logistics & Approval Centralization Platform: Architecture Blueprint

This blueprint outlines a robust, scalable, and MVP-focused architecture designed to completely eliminate the phone-based request bottleneck for your 100+ branches. By centralizing requests, streamlining your approval process (including partial approvals), and providing a self-serve queue for your internal transporters, this platform will drastically reduce call volume while maintaining strict auditability.

## Assumptions
- **Volume:** ~120 material requests per day across 100+ branches.
- **Offline Support:** Transporters will use a Progressive Web App (PWA) on their mobile devices, leveraging local caching to log updates offline and automatically sync when connectivity returns.
- **Catalog:** Requests are built from a centralized, Admin-defined material catalog (no free-text items).
- **Logistics Workflow:** Internal transporters pull from a shared queue of approved orders (no manual dispatching required by Admin).
- **Integrations:** MVP is entirely standalone; no integrations with existing ERP or accounting software are required initially.
- **Notifications:** Primary alerting mechanism will be Push Notifications.
- **Approvals:** Admin can perform partial approvals (e.g., approving 50 units when 100 were requested).

---

## 1. Recommended Tech Stack

To maximize speed-to-market, reduce infrastructure overhead, and easily scale to 500+ branches, a modern Serverless + PWA approach is recommended.

* **Frontend & Backend (Full-Stack Framework): Next.js (React)**
  * *Why:* Next.js allows you to build the frontend and backend API within a single repository. Its Server Actions streamline data mutation without writing boilerplate API routes. It has excellent support for PWA plugins (`next-pwa`) to handle the transporter's offline requirements.
* **Database & Auth: Supabase (PostgreSQL)**
  * *Why:* Supabase provides a managed, scalable PostgreSQL database. Its built-in Authentication and Row Level Security (RLS) enforce strict data isolation per role at the database level. It also includes cloud storage for Proof of Delivery (POD) image uploads.
* **Notifications: Firebase Cloud Messaging (FCM) or OneSignal**
  * *Why:* Reliable push notifications across iOS, Android, and Web. Ensures Branch Managers are notified of approvals and Transporters are notified of new queued orders without the high cost of SMS.
* **Hosting: Vercel**
  * *Why:* Native Next.js hosting. Zero-configuration auto-scaling, perfectly handling spikes during morning request hours.
* **State Management & Offline Sync: React Query (TanStack Query) + IndexedDB**
  * *Why:* React Query seamlessly handles caching data for offline access and can queue mutations (like a transporter updating status to "Delivered" while in a dead zone) to be retried automatically when the network returns.

---

## 2. High-Level System Architecture & Data Flow

**Component Breakdown:**

1. **Web Client (Next.js):** Responsive web interface serving three distinct UI dashboards based on the logged-in role (Admin, Branch Manager, Transporter).
2. **PWA Layer (Service Worker):** Intercepts network requests for Transporters. Caches the app shell and active deliveries. Queues status updates locally via IndexedDB if offline.
3. **Backend API (Next.js Server Actions):** Validates business logic (e.g., ensuring a branch manager can only see their own branch's data, partial approval calculations).
4. **Database & Storage (Supabase):** Stores relational data. Enforces Row Level Security. Stores uploaded POD images.
5. **Notification Service (OneSignal/FCM):** Triggered by Next.js Server Actions upon status changes.

**Core Data Flow:**
1. **Request:** Branch Manager selects items from the Catalog UI -> Next.js -> Supabase (`requests` & `request_items` tables).
2. **Review:** Owner Dashboard polls/listens for new requests -> Owner inputs partial/full approvals -> Next.js Action updates database.
3. **Broadcast:** Approval triggers Push Notification to internal Transporter pool -> Order appears in Transporter "Available Queue".
4. **Execution:** Transporter claims order -> Status updates to `claimed` -> Transporter picks up -> Updates to `in_transit` -> Uploads POD -> Updates to `delivered`.
5. **Offline Scenario:** Transporter hits "Delivered" in dead zone -> Service Worker intercepts -> Saves to IndexedDB -> Network restored -> Service Worker pushes payload to Next.js -> Updates Supabase.

---

## 3. Core Database Schema

The database relies heavily on relational integrity to ensure strict auditability and accurate partial approvals.

* **`users`**
  * `id` (UUID, PK)
  * `email` (String)
  * `role` (Enum: `admin`, `branch_manager`, `transporter`)
  * `branch_id` (UUID, FK to `branches`, nullable for admin/transporter)

* **`branches`**
  * `id` (UUID, PK)
  * `name` (String)
  * `location` (String)

* **`materials_catalog`**
  * `id` (UUID, PK)
  * `name` (String)
  * `unit_of_measure` (String - e.g., kg, box, pallet)
  * `is_active` (Boolean)

* **`requests`**
  * `id` (UUID, PK)
  * `branch_id` (UUID, FK to `branches`)
  * `status` (Enum: `pending`, `reviewed`)
  * `admin_notes` (Text)
  * `created_at` (Timestamp)

* **`request_items`** (Allows tracking partial approvals per item)
  * `id` (UUID, PK)
  * `request_id` (UUID, FK to `requests`)
  * `material_id` (UUID, FK to `materials_catalog`)
  * `requested_qty` (Decimal)
  * `approved_qty` (Decimal, populated by Admin upon review)

* **`deliveries`**
  * `id` (UUID, PK)
  * `request_id` (UUID, FK to `requests`, 1:1)
  * `transporter_id` (UUID, FK to `users`, nullable until claimed)
  * `status` (Enum: `pending_claim`, `claimed`, `picked_up`, `in_transit`, `delivered`)
  * `proof_of_delivery_url` (String, nullable)
  * `delay_notes` (Text, nullable)
  * `updated_at` (Timestamp)

* **`audit_logs`**
  * `id` (UUID, PK)
  * `user_id` (UUID, FK to `users`)
  * `action` (String - e.g., "PARTIAL_APPROVAL", "STATUS_CHANGE")
  * `entity_type` (String - e.g., "requests", "deliveries")
  * `entity_id` (UUID)
  * `details` (JSONB - stores previous/new state)
  * `created_at` (Timestamp)

---

## 4. MVP Feature Scope vs. Phase 2/3 Enhancements

To guarantee rapid deployment and immediate reduction of phone calls, we strictly isolate MVP features from future enhancements.

**Phase 1: MVP (Focus: Call Reduction & Centralization)**
* Admin catalog management (create/edit materials).
* Branch manager request portal (select material, input qty, view status).
* Admin real-time dashboard (approve all, reject, partial approve, add notes).
* Transporter PWA (view shared pool, claim delivery, update status: picked up -> transit -> delivered).
* Offline caching and background sync for Transporters.
* Push notifications for Approvals and Dispatch queuing.
* Basic audit logging for approval actions.

**Phase 2: Enhancements (Focus: Analytics & Efficiency)**
* Real-time GPS tracking of Transporters.
* Route optimization/suggested batching of deliveries for Transporters.
* Historical reporting and forecasting dashboard for Admin (e.g., predicting branch material needs).
* Auto-approval rules for low-value or routine branch requests.

**Phase 3: Scale (Focus: Enterprise Operations)**
* Integrations with external ERP or Accounting software.
* Third-party logistics (3PL) portal for external fleets.
* Automated low-stock trigger integrations.

---

## 5. Security, RBAC & Compliance Considerations

* **Row Level Security (RLS):** Implemented directly in Supabase. Even if the Next.js API is compromised, the database itself refuses queries.
  * *Rule Example:* A user with `role = branch_manager` can only `SELECT` from `requests` where `branch_id` matches their own profile. Admin can `SELECT` all.
* **Auditability:** The `audit_logs` table acts as an append-only ledger. The Next.js Server Actions wrap database updates in a transaction that simultaneously writes the state change to the `audit_logs` table, ensuring you always know *who* approved *what* and *when*.
* **Data Isolation:** Next.js middleware checks the user's role on every route change, redirecting unauthorized access instantly (e.g., blocking a branch manager from viewing the transporter queue).
* **Secure Approvals:** Admin approval actions require an active session token validated server-side.

---

## 6. Step-by-Step Implementation Roadmap

**Phase 1: Foundation & Schema (Weeks 1-2)**
* Set up GitHub repo, Vercel project, and Supabase instance.
* Define and migrate PostgreSQL schema and setup RLS policies.
* Implement authentication and role assignment workflows.

**Phase 2: Core Workflows (Weeks 3-4)**
* Build Admin Catalog Management UI.
* Build Branch Manager Request UI and Dashboard.
* Build Admin Review Dashboard (focus heavily on UX for rapid partial/full approvals).

**Phase 3: Transporter PWA & Offline Sync (Weeks 5-6)**
* Implement Service Workers and Next PWA setup.
* Build the Transporter Shared Queue and Claim UI.
* Implement IndexedDB queue for offline status updates and background sync.
* Integrate Supabase Storage for Proof of Delivery (POD) image uploads.

**Phase 4: Notifications, Audit & Polish (Week 7)**
* Integrate OneSignal/FCM for push notifications.
* Wire up the automated Audit Log tracking for all major state changes.
* End-to-end testing mimicking low-connectivity scenarios.

**Phase 5: UAT & Rollout (Week 8)**
* User Acceptance Testing (UAT) with 2-3 trusted branches and 1-2 transporters.
* Go-live and roll out to all 100+ branches.

---

## 7. Accelerator Tools & Integrations Rationale

* **Supabase:** Eliminates the need to manually build an auth service, write raw SQL for user management, or set up AWS S3 for POD images. It's a massive accelerator for MVPs requiring relational data and strict RBAC.
* **Next.js & Vercel:** Removes dev-ops overhead. By using Server Actions, we skip building and maintaining a standalone Express.js REST API layer, cutting development time by 30%.
* **next-pwa:** An off-the-shelf Next.js plugin that instantly turns the web app into an installable mobile experience with Service Worker generation.
* **OneSignal (or Firebase Cloud Messaging):** Instead of building native iOS/Android apps just for push notifications, these tools allow us to send web push notifications reliably, directly supporting the web-first constraint.
* **React Query (TanStack Query):** Handles the complex logic of checking network status and retrying failed requests (offline sync) natively, so we don't have to write custom queueing logic from scratch.