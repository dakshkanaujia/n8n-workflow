# My Apple Case AI Support Assistant

## Overview

My Apple Case AI Support Assistant is an AI-powered customer support and sales workflow built using n8n, Google Sheets, and Google Gemini.

The system can:

* Answer customer support questions using a FAQ knowledge base
* Recommend mobile cases based on customer requirements
* Handle product discovery and inventory lookup
* Place customer orders
* Store orders in Google Sheets
* Maintain conversation context using memory
* Route customer requests to the appropriate workflow automatically

---

## Features

### Intent Routing

The AI agent classifies incoming customer messages into one of the following intents:

* Sales
* Place Order
* Support
* Feedback

---

### Product Discovery

Customers can search for products naturally.

Example:

> I want an iPhone 15 cover

The system:

1. Detects the device model.
2. Searches inventory.
3. Retrieves matching products.
4. Generates a customer-friendly response.

---

### FAQ Support

The system maintains a FAQ knowledge base in Google Sheets.

If a matching FAQ is found:

* The FAQ answer is returned.

If no FAQ is found:

* Gemini generates a contextual support response.

---

### Order Placement

Customers can place orders using:

> ORDER 101

The workflow:

1. Extracts the Case ID.
2. Retrieves product information.
3. Collects:

   * Customer Name
   * Phone Number
   * Address
   * Quantity
4. Calculates order totals.
5. Stores the order in Google Sheets.
6. Returns an order confirmation.

---

### Inventory Management

Product inventory is maintained in Google Sheets.

Each product contains:

* Case ID
* Phone Model
* Case Name
* Case Type
* Price
* Quantity Available
* Sold Count

---

## Tech Stack

### Workflow Automation

* n8n

### AI

* Google Gemini 2.5 Flash

### Database

* Google Sheets

### Memory

* n8n Conversation Memory

---

## Google Sheets Structure

### Inventory

| Column             |
| ------------------ |
| Case ID            |
| Phone Model        |
| Case Name          |
| Case Type          |
| Price              |
| Quantity Available |
| Sold               |
| Image URL          |

---

### Orders

| Column       |
| ------------ |
| OrderID      |
| Timestamp    |
| CaseID       |
| CaseName     |
| PhoneModel   |
| Price        |
| Quantity     |
| CustomerName |
| PhoneNumber  |
| Address      |
| TotalAmount  |
| Status       |

---

### FAQ

| Column   |
| -------- |
| Question |
| Answer   |
| Category |

---

### Feedback

| Column           |
| ---------------- |
| Timestamp        |
| Customer Message |
| Feedback Type    |

---

## Workflow Architecture

Customer Chat

↓

Intent Router Agent

↓

Route Intent

├── Sales

│ └── Product Lookup → Gemini Response

│

├── Place Order

│ └── Extract Case ID → Product Lookup → Customer Form → Create Order → Order Confirmation

│

├── Support

│ └── FAQ Lookup → Gemini Support Response

│

└── Feedback

└── Feedback Log → Thank You Response

---

## Example Usage

### Product Search

Customer:

> I want an iPhone 15 cover

Response:

> We currently have:
>
> * Clear MagSafe
> * Silicone Blue
>
> Reply with ORDER <CaseID> to place an order.

---

### Order Placement

Customer:

> ORDER 101

Response:

> Please provide:
>
> * Name
> * Phone Number
> * Address
> * Quantity

Customer:

> Name: John Doe
> Phone Number: 9876543210
> Address: Bangalore
> Quantity: 2

Response:

> Order placed successfully.
>
> Order ID: ORD-1780604410344
>
> Product: Clear MagSafe
>
> Status: Success

---

## Future Improvements

* Payment Gateway Integration
* Order Tracking
* WhatsApp Integration
* Email Notifications
* CRM Integration
* Admin Dashboard
* Inventory Auto Sync
* Multi-language Support

---

## Author

Daksh Kanaujia

Built as an AI-powered customer support and sales automation system using n8n and Google Gemini.
