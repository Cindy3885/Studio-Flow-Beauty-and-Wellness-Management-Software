# StudioFlow
### Your business, flowing better.

**A practical, mobile-friendly business management platform for small beauty, personal-care and wellness businesses.**

StudioFlow is designed to make running a small business easier by bringing everyday business operations together in one approachable application. It helps business owners manage customers, appointments, services, invoices, payments, products, stock, suppliers and everyday administration without needing complicated business software or bookkeeping knowledge.

🌐 **Live Application:** https://studioflow.cindy-swig26.workers.dev/#/

---

# 1. PRODUCT OVERVIEW

| Detail | Description |
|---|---|
| Product | StudioFlow |
| Tagline | Your business, flowing better. |
| Initial Market | South Africa |
| Initial Currency | South African Rand (ZAR) |
| Primary Audience | Small beauty, personal-care and wellness businesses |
| Development Approach | Lightweight, practical and modular |
| Design Priority | Mobile-first and responsive |
| Development Budget | Free development tools and services wherever possible |
| Accounting Integration | Optional future FinFlow integration |

StudioFlow is designed for:

- Independent hairdressers and hair salons.
- Barbers.
- Nail technicians and nail salons.
- Beauty therapists.
- Lash and brow technicians.
- Waxing specialists.
- Massage therapists.
- Spas and wellness studios.
- Mobile beauty professionals.
- Home-based beauty businesses.
- Small beauty and personal-care teams.

The initial focus is small businesses and independent professionals, not large corporate salons, franchises or enterprise operations.

**The guiding principle:** Someone with very little computer experience should be able to open StudioFlow, follow its guidance and confidently manage the essential daily operations of their business.

---

# 2. THE THREE CORE PILLARS

## 2.1 What's Next?

A practical business guidance dashboard that identifies actions requiring attention using actual information stored in the application.

Examples include:

- Upcoming appointments.
- Unconfirmed appointments.
- Quotations awaiting a response.
- Unpaid or overdue invoices.
- Customers requiring follow-up.
- Products running low.
- Supplier orders awaiting delivery.
- Expenses requiring attention.
- Payments awaiting synchronisation.

### Requirements

- Use actual application data.
- Prioritise urgent and overdue actions.
- Automatically update when relevant records change.
- Avoid duplicate reminders.
- Never display completed tasks as outstanding.
- Allow appropriate reminders to be dismissed or completed.
- Provide clear next actions.
- Link reminders directly to the relevant record or action.

The initial implementation should use straightforward, maintainable business rules. No paid AI service or AI API should be required.

## 2.2 StudioFlow Guide

A friendly visual mascot that helps users understand and navigate the application.

StudioFlow Guide is a structured application assistant, not an expensive AI chatbot.

It should recognise common requests, understand predefined intents and navigate users to the correct application sections.

Examples:

- "I want to add a customer."
- "Show me today's appointments."
- "I need to book someone."
- "Where can I see unpaid invoices?"
- "How do I add a new service?"
- "I need to order more products."
- "Show me what needs attention."

### Requirements

- Recognise common words and synonyms.
- Use a maintainable intent dictionary.
- Navigate to relevant application pages.
- Open relevant records where appropriate.
- Explain application features.
- Guide users through simple tasks.
- Ask clarifying questions when necessary.
- Provide helpful fallback guidance.

The Guide must perform real navigation and useful actions. It must not be purely decorative.

## 2.3 Connected Business Processes

StudioFlow should connect everyday business activities to reduce repetitive administration and unnecessary data entry.

Example workflow:

1. Add a customer.
2. Create an appointment.
3. Link the appointment to the customer and selected service.
4. Complete the appointment.
5. Generate an invoice using the appointment details.
6. Record a payment against the invoice.
7. Update the customer's history.
8. Make relevant operational information available for reporting and optional FinFlow integration.

Information should be captured once and reused wherever appropriate.

---

# 3. BUSINESS SETUP AND ONBOARDING

Provide a guided setup process that helps business owners configure their businesses.

Information should include:

- Business name.
- Business type.
- Owner and contact details.
- Business address.
- Contact information.
- Business logo.
- Country and currency.
- Date and time settings.
- VAT registration status and relevant VAT details.
- Basic invoice numbering preferences.
- Business opening hours.
- Services and appointment durations.

The setup experience should explain what information is needed and why.

Business details must remain editable after onboarding.

---

# 4. CORE APPLICATION MODULES

## 4.1 Customer Management

A central customer database containing:

- Customer names and contact details.
- Email addresses.
- Optional addresses.
- Notes and preferences.
- Appointment history.
- Invoice history.
- Payment history.
- Outstanding balances.
- Relevant documents and attachments.

Support:

- Customer search and filtering.
- Adding and editing customers.
- Archiving customers.
- Potential duplicate detection.
- Complete customer histories.
- Consistent customer information across the application.

Avoid unnecessary customer-profile complexity.

## 4.2 Enquiries and Leads

Allow businesses to record potential customers before they become customers.

Capture:

- Name.
- Contact information.
- Enquiry date.
- Requested service.
- Notes.
- Enquiry status.
- Follow-up date.

Suggested statuses:

- New.
- Contacted.
- Waiting for response.
- Converted.
- Not proceeding.

Enquiries should be convertible into customer records without requiring information to be entered again.

Outstanding follow-ups should appear in What's Next?

## 4.3 Service Management

Allow businesses to create and manage services.

Examples:

- Haircuts.
- Hair colouring.
- Manicures.
- Pedicures.
- Facials.
- Massages.
- Lash extensions.
- Brow treatments.
- Waxing.

Each service should support:

- Service name.
- Description.
- Standard price.
- Duration.
- Optional category.
- Active or inactive status.
- Optional notes.

Historical invoices and completed transactions must retain their original recorded prices when service prices change.

## 4.4 Appointments and Calendar

Provide practical appointment management with:

- Day, week and month views.
- Appointment creation and editing.
- Appointment cancellation.
- Customer and service linking.
- Appointment duration.
- Appointment notes.
- Appointment status tracking.
- Double-booking protection.
- Upcoming appointment views.
- Search and filtering.

Suggested statuses:

- Requested.
- Confirmed.
- Completed.
- Cancelled.
- No-show.

Appointment details should carry forward into customer history and the invoicing process.

A simple online booking page is a later development stage, not a prerequisite for the core application.

## 4.5 Invoicing and Payments

StudioFlow supports operational invoicing and payment recording.

Features include:

- Manual invoice creation.
- Invoice generation from completed appointments.
- Services and product line items.
- Discounts.
- Configured VAT treatment where applicable.
- Invoice numbering.
- Downloadable and printable PDF invoices.
- Full and partial payments.
- Deposits.
- Payment dates and amounts.
- Outstanding balances.
- Overdue invoice tracking.
- Invoice history.
- Appropriate corrections and credit notes.
- Duplicate payment protection.

Payment methods may include:

- Cash.
- EFT.
- Card.
- Other manually recorded methods.

**Important:** Creating an invoice does not mean that payment has been received. StudioFlow must never claim that a payment was processed through a payment gateway unless a real, tested payment integration exists.

StudioFlow is not intended to replace FinFlow's full accounting engine.

## 4.6 Products and Basic Stock Management

Support basic retail products and business consumables.

Features include:

- Product management.
- Product descriptions and categories.
- Selling prices.
- Optional purchase costs.
- Current stock quantities.
- Minimum stock levels.
- Stock received.
- Stock used.
- Stock sold.
- Manual stock adjustments.
- Low-stock warnings.
- Stock movement history.
- Product sales linked to invoices.

The initial release should remain practical and avoid sophisticated warehouse functionality.

## 4.7 Suppliers and Purchasing

Support basic supplier records and purchasing workflows.

The purchasing process should allow users to:

1. Select a supplier.
2. Record products or supplies ordered.
3. Capture quantities and expected costs.
4. Track order status.
5. Confirm actual delivery.
6. Update stock only when goods are received.
7. Retain purchase history.

Suggested statuses:

- Draft.
- Ordered.
- Partially received.
- Received.
- Cancelled.

## 4.8 Basic Expense Capture

Allow users to record ordinary business expenses.

Examples include:

- Rent.
- Electricity.
- Cleaning supplies.
- Product purchases.
- Internet.
- Equipment.
- Other business expenses.

Expense records should support:

- Expense date.
- Description.
- Category.
- Amount.
- Payment method.
- Optional supplier.
- Optional attachment.
- Notes.

Search, filtering and export functionality should be available.

This is operational expense capture, not a replacement for proper accounting.

## 4.9 Customer Communication

Provide practical message templates for:

- Appointment confirmations.
- Appointment reminders.
- Appointment cancellations.
- Customer follow-ups.
- Outstanding invoice reminders.
- General customer messages.

Initially, users should be able to copy messages or open an appropriate external messaging application.

Mandatory paid SMS or WhatsApp services are not part of the initial release.

A message must never be marked as sent unless a real integration confirms successful delivery.

## 4.10 Documents and Attachments

Allow users to upload, view and download relevant documents and images.

Examples include:

- Customer reference images.
- Product documents.
- Supplier invoices.
- Purchase receipts.
- Business documents.

Keep storage and file-size requirements practical.

Advanced OCR and automatic document interpretation are deferred.

## 4.11 Basic Staff Support

Support small businesses that need to manage basic staff information, including:

- Staff names.
- Contact details.
- Active or inactive status.
- Assigned appointments.

Payroll, complex commissions and enterprise HR functionality are outside the initial scope.

---

# 5. FINFLOW INTEGRATION STRATEGY

**StudioFlow must work independently. FinFlow is optional.**

This is a fundamental architectural requirement.

StudioFlow manages the daily operational side of a business. FinFlow handles proper accounting and financial management.

The applications should work independently while remaining capable of connecting when a customer chooses to use both.

## 5.1 Responsibilities of StudioFlow

StudioFlow owns:

- Customers.
- Enquiries.
- Services.
- Appointments.
- Operational sales.
- Invoices.
- Payment records.
- Products.
- Stock movements.
- Suppliers.
- Purchase records.
- Basic expense capture.

## 5.2 Responsibilities of FinFlow

FinFlow owns:

- Double-entry bookkeeping.
- Accounting journals.
- Chart of accounts.
- Financial categorisation.
- Bank reconciliation.
- VAT accounting workflows.
- Financial statements.
- Accounting reports.
- Accounting adjustments.
- Full accounting functionality.

**StudioFlow must not become a second accounting application.**

## 5.3 Integration-ready Architecture

From the beginning, StudioFlow should use:

- Stable unique business and record IDs.
- Structured and consistent data models.
- Clear business-level data separation.
- Stable references for transferable records.
- Accurate dates, amounts and tax information.
- Defined API and service boundaries.
- Secure authentication and authorisation.
- Reliable record-transfer mechanisms.
- Synchronisation status and error handling.
- Duplicate prevention and idempotency.
- Audit trails for transfers and changes.

## 5.4 Future Optional Connection

When the live integration becomes available, users should be able to:

1. Open StudioFlow settings.
2. Choose to connect FinFlow.
3. Authenticate securely.
4. Select the relevant FinFlow business.
5. Configure supported record transfers.
6. Review connection status.
7. View successful transfers and errors.
8. Resolve records requiring attention.

StudioFlow must continue operating if FinFlow is disconnected or unavailable.

**No fake integrations:** A decorative connection button or simulated synchronisation must never be presented as a working FinFlow integration.

Until the real connector is implemented and tested, it must be labelled as planned.

---

# 6. REPORTS AND BUSINESS OVERVIEW

Provide straightforward operational reports, including:

- Appointments by date.
- Completed appointments.
- Cancelled appointments.
- Services performed.
- Sales and invoices.
- Payments recorded.
- Outstanding invoices.
- Product sales.
- Low-stock products.
- Basic expenses.
- Customer activity.

Reports should support date filtering and practical exports.

StudioFlow should not recreate FinFlow's financial statements or accounting reports.

---

# 7. DATA IMPORT AND MIGRATION

Provide a guided CSV import process for suitable records, including customers, services and products.

The process should:

1. Allow CSV uploads.
2. Explain the required format.
3. Support column mapping.
4. Validate information.
5. Identify missing or invalid fields.
6. Identify potential duplicates.
7. Display a preview.
8. Require user confirmation.
9. Provide a clear import result.

Records must never be silently discarded.

---

# 8. MOBILE-FIRST AND OFFLINE FUNCTIONALITY

StudioFlow must be mobile-friendly from the beginning.

The application should provide a consistent and usable experience on:

- Android phones.
- Desktop computers.
- Tablets.
- Different screen sizes and orientations.

**Mobile usability is a core requirement, not a later visual adjustment.**

## 8.1 Progressive Web Application

StudioFlow should be developed as a Progressive Web Application (PWA) with practical offline capabilities.

Potential offline functionality includes:

- Access to cached customer details.
- Cached upcoming appointments.
- New customer records.
- Appointment notes and updates.
- Appointment drafts.
- Invoice drafts.
- Cash payment records stored as pending transactions.
- Basic stock movement notes.
- Message templates.
- Documents and images queued for upload.

Clearly identify which functions are available offline and which require an internet connection.

## 8.2 Offline Synchronisation

The intended architecture should include:

- Cached application resources.
- IndexedDB for suitable local data.
- A durable synchronisation queue.
- Automatic synchronisation when connectivity returns.
- Manual Sync Now functionality.
- Online and offline status indicators.
- Last successful synchronisation time.
- Records awaiting synchronisation.
- Failed synchronisation notifications.
- Duplicate submission protection.
- Preservation of locally captured information until successful synchronisation.

## 8.3 Conflict Handling

Potential conflicts, such as multiple users changing the same appointment, should be identified rather than silently overwritten.

Advanced conflict-resolution functionality can be introduced later.

Offline support must be tested on Android and desktop before being declared complete.

---

# 9. SECURITY, PRIVACY AND POPIA

Security and responsible data handling must be considered from the beginning.

Requirements include:

- Secure authentication.
- Proper password hashing.
- Secure session handling.
- Server-side validation.
- Business-level data separation.
- Authorisation checks.
- Protection against unauthorised access.
- Secure document handling.
- Appropriate audit records.
- Responsible handling of personal information.
- POPIA-aware data handling for the South African market.

Frontend validation alone is insufficient.

A user must never be able to access another business's information by changing a URL or record identifier.

---

# 10. TECHNICAL AND DEVELOPMENT PRINCIPLES

StudioFlow should use a lightweight, maintainable architecture.

Priorities:

- Persistent database storage.
- Secure authentication.
- Clear frontend and backend separation.
- Server-side validation.
- Stable record identifiers.
- Structured APIs.
- Maintainable application modules.
- Responsive mobile-first frontend.
- PWA support.
- Practical offline storage.
- Reliable synchronisation.
- FinFlow integration readiness.

Avoid unnecessary microservices, complex infrastructure and expensive services.

## 10.1 Free Development Policy

**StudioFlow must be developed using free tools and genuinely free-tier services wherever practical.**

The development process must not require subscriptions or paid development services.

Development requirements:

- No mandatory paid APIs.
- No mandatory AI subscriptions.
- No paid messaging dependencies.
- No unnecessary paid hosting.
- No services that unexpectedly stop working when a trial ends.
- No credit-card-dependent service without prior approval.
- Check actual free-tier limits before adopting a technology.
- Clearly identify any feature that cannot be delivered within free-tier constraints.

If a genuinely free solution is not available, document the limitation and evaluate alternatives before introducing a cost.

The aim is to keep both development and the initial product accessible and affordable.

---

# 11. FEATURES DELIBERATELY DEFERRED

To keep development achievable, the following are not essential to the initial release:

- AI chatbot.
- Paid AI integrations.
- OCR and automatic document extraction.
- Automated WhatsApp messaging.
- Paid SMS services.
- Payment gateway integration.
- Advanced marketing automation.
- Loyalty programmes.
- Membership management.
- Advanced commission calculations.
- Payroll.
- Complex staff permissions.
- Multi-location management.
- Franchise management.
- Advanced warehouse management.
- Complex procurement workflows.
- Full accounting functionality.
- Bank feeds and bank reconciliation.
- Financial forecasting.
- Multiple third-party integrations.
- Native Android and iOS applications.
- Sophisticated offline conflict-resolution systems.

These features can be considered later if there is a genuine business need.

They must not delay delivery of the working core application.

---

# 12. DEVELOPMENT ROADMAP

Development is divided into manageable stages. Each stage must deliver working, testable functionality before progressing.

| Stage | Focus | Key Deliverables |
|---|---|---|
| 1 | Foundation | Database, authentication, business setup, navigation, dashboard, What's Next?, Guide foundation, stable IDs and FinFlow-ready architecture |
| 2 | Customers and Services | Customer records, enquiries, services, search, filtering and duplicate prevention |
| 3 | Appointments | Calendar, appointment workflows, statuses, history and double-booking protection |
| 4 | Invoicing and Payments | Invoices, PDFs, payments, deposits, balances and duplicate protection |
| 5 | Products and Suppliers | Product management, stock movements, low-stock alerts, suppliers and purchasing |
| 6 | Expenses and Reports | Expense capture, operational reports, exports and FinFlow integration contract |
| 7 | Migration and Booking | CSV import, validation, duplicate detection and basic online booking |
| 8 | Offline Functionality | PWA, IndexedDB, caching, local record capture, synchronisation and conflict identification |
| 9 | FinFlow Integration | Optional live connection, secure transfers, synchronisation, error handling and testing |
| 10 | Testing and Release | End-to-end testing, security, persistence, mobile, desktop, offline and final documentation |

---

# 13. TESTING AND ACCEPTANCE CRITERIA

A feature is not complete simply because its screen looks finished.

A feature is complete only when it works, saves data correctly and has been tested.

The complete business journey must be tested:

1. Register a business.
2. Configure its services.
3. Add a customer.
4. Record an enquiry.
5. Create an appointment.
6. Complete the appointment.
7. Generate an invoice.
8. Record a deposit or payment.
9. View the customer's history.
10. Add a product.
11. Record stock received.
12. Record a purchase.
13. Capture an expense.
14. Review What's Next?
15. View operational reports.
16. Export relevant records.
17. Work offline and synchronise captured records.
18. Confirm that no records are duplicated or lost.
19. If FinFlow is connected, transfer supported records and verify the results.
20. Disconnect FinFlow and confirm that StudioFlow continues to function independently.

Additional testing must cover:

- Invalid information.
- Missing required fields.
- Duplicate customers.
- Duplicate invoices and payments.
- Failed synchronisation.
- Interrupted internet connections.
- Multiple devices.
- Unauthorised access.
- Data persistence after logout and login.

---

# 14. DEVELOPMENT RULES

The following rules apply throughout StudioFlow development:

1. Inspect the existing project before making changes.
2. Identify what already works.
3. Preserve working functionality.
4. Do not unnecessarily rebuild existing features.
5. Do not introduce unrelated changes.
6. Do not expand the scope without a clear reason.
7. Keep the application lightweight.
8. Prioritise small business needs over enterprise features.
9. Do not introduce mandatory paid services.
10. Do not introduce mandatory AI dependencies.
11. Do not build a second accounting application inside StudioFlow.
12. Keep StudioFlow fully independent of FinFlow.
13. Design FinFlow integration capability into the architecture from the beginning.
14. Do not create fake integration buttons or simulated functionality.
15. Build in manageable stages.
16. Test each stage before moving forward.
17. Use real persistent data, not temporary demo data presented as production functionality.
18. Keep the interface simple enough for people with little computer experience.
19. Maintain clear development documentation.
20. Clearly report what is complete, what is in progress and what remains planned.

## Development Status Definitions

| Status | Meaning |
|---|---|
| COMPLETE | Implemented and tested successfully |
| IN PROGRESS | Currently being developed |
| PLANNED | Designed or documented but not implemented |
| BLOCKED | Cannot proceed because a dependency or decision is outstanding |

A page, button or placeholder does not make a feature complete.

---

# 15. FINAL PRODUCT STANDARD

StudioFlow should become a genuinely useful business-management tool for small beauty, personal-care and wellness businesses.

It should help owners:

- Manage customers.
- Manage appointments.
- Manage services.
- Create invoices.
- Record payments.
- Track products and basic stock.
- Manage suppliers and purchases.
- Capture expenses.
- Follow up on outstanding actions.
- Understand what needs attention.
- Reduce repetitive administration.

It must be easy to learn, reliable, mobile-friendly and practical.

It must work as a standalone product while offering a clear optional route to connect with FinFlow for businesses that want proper accounting and financial management.

**StudioFlow manages the day-to-day running of the business. FinFlow manages the accounting.**

They should work independently, but they should also be able to work together seamlessly when the customer chooses to connect them.

The goal is not to create the biggest application possible.

**The goal is to create a small-business product that people can actually use and benefit from.**

---

# Copyright and Ownership

© 2026 Cindy Swigelaar. All rights reserved.

StudioFlow is an independently developed business-management application concept and product.

Unauthorised copying, redistribution or commercial use of proprietary project materials is prohibited without permission.
