# Privacy Policy — B-JPN

Effective date: 2026-07-20 (last reviewed: 2026-07-25)

B-JPN ("we") is a Japan-based retailer selling on Amazon.com as a merchant-fulfilled
seller and shipping orders directly to buyers. This policy, which summarizes our
internal privacy, data handling, and data classification policies, describes how we
collect, process, store, use, share, and dispose of the personal information of
buyers who purchase from our Amazon.com storefront.

## What we collect

To fulfill an order we retrieve, through Amazon's Selling Partner API, the buyer's
name, shipping address, and phone number for that specific order. We do not collect
payment information (payments are processed entirely by Amazon), and we do not use
cookies or operate a webstore of our own.

## How we use it

Buyer information is used solely to fulfill the order: creating the shipment,
printing the shipping label, and resolving delivery problems. We never use it for
marketing, profiling, or any other purpose, and we never sell or rent personal
information.

## Data classification and processing records

We classify the data we handle into three classes with defined handling rules:

| Class | Examples | Handling |
|---|---|---|
| Buyer personal information (PII) | name, shipping address, phone number | Encrypted vault, audited access, deleted no later than 30 days after delivery |
| Confidential business data | order records, pricing, inventory | Access-restricted production systems |
| Operational data | system logs, metrics | Access-controlled; security logs kept 12 months; logs contain no PII |

We maintain a record of processing activities for buyer PII covering each data
element from collection to disposal:

| Data element | Source | Purpose | Storage & protection | Recipients | Disposal |
|---|---|---|---|---|---|
| Buyer name, shipping address, phone number | Amazon SP-API, retrieved per order via a Restricted Data Token | Shipping that order | AES-256-GCM application-layer encryption; append-only audit log of every access | Carrier and forwarding agent, for delivery only | Deleted no later than 30 days after order delivery |
| Order identifiers (no PII) | Amazon SP-API | Order management, tax and accounting records | Access-restricted database | None | Statutory retention period |

## How we protect it

Order PII is stored on a single access-restricted server, encrypted at the
application layer with AES-256-GCM. Every access to PII is recorded in an
append-only audit log, monitored by automated anomaly detection and alerting.
The server is located in the United States; encrypted backups exclude buyer PII by
design, and this exclusion is machine-verified on every backup run.

## Who we share it with

The buyer's name, address, and phone number are shared only with the carriers and
shipping agents needed to deliver the order (for example FedEx and our forwarding
agent). They receive it solely to transport and deliver the package. No other third
party receives buyer information. We review the service providers that receive
buyer data at least annually.

## How long we keep it

Buyer PII is deleted no later than 30 days after order delivery, in accordance with
Amazon's Data Protection Policy (our systems enforce deletion within 29 days of
retrieval, which is stricter). A retention ledger prevents re-retrieval from
extending the deadline. Order records required for tax and accounting are retained
without buyer PII (order identifiers only) for the legally required period.

## Legal compliance

As a Japan-based business we comply with Japan's Act on the Protection of Personal
Information (APPI) and with Amazon's Data Protection Policy and Acceptable Use
Policy governing buyer data. We monitor changes to applicable privacy regulations
and platform policies as part of a documented review process, and we retain records
of these reviews.

## Your rights

Buyers may ask what personal information of theirs we hold, and may request its
correction or deletion, or object to its processing, by contacting us at
crossandcloser@gmail.com or through the "Contact seller" option on our Amazon
storefront. We respond within 5 business days. Because our only source of buyer
data is Amazon order fulfillment and our systems delete buyer PII within 30 days of
delivery automatically, deletion requests are normally already satisfied by the
time we receive them; we will confirm completion on request.

## Staff and confidentiality

The business is operated solely by its owner; no employees or contractors have
access to buyer personal information. If staff are ever added, they will be bound
by contractual confidentiality obligations covering personal information before
receiving any access, and access will be granted on a need-to-know basis with
individual accounts.

## Policy review

This policy and the underlying data handling controls are reviewed at least
annually, and whenever our processing activities change. Material changes are
posted on this page with an updated revision date.
