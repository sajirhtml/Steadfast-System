<div align="center">

# 📦 Steadfast Courier System

**From chat message to doorstep, without retyping a thing.**

Order management and courier dispatch for online shops that sell through social media, running entirely inside Google Sheets.

![Google Apps Script](https://img.shields.io/badge/Google_Apps_Script-4285F4?logo=google&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?logo=googlesheets&logoColor=white)
![REST API](https://img.shields.io/badge/Steadfast_REST_API-0b1020)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<img src="docs/workflow.svg" alt="Workflow: an order is pasted into the sheet, parsed into columns, sent to the courier, then tracked until delivery" width="100%">

</div>

## The problem

Orders arrive as free-form chat messages. Someone has to copy each name, phone number and address into a spreadsheet, type it all again into the courier's portal, then keep checking whether the parcel arrived.

This script turns that into three menu clicks, with no server and no hosting bill.

## Features

| | |
|---|---|
| 🧾 **One-click parsing** | Splits an order line into name, phone, address, product, size and prices |
| 🔢 **Automatic order IDs** | Numbers orders in sequence (`#1001`, `#1002`, …) and timestamps them |
| 🚚 **Courier dispatch** | Creates the parcel through the Steadfast API and saves its ID back to the row |
| 🔄 **Bulk status sync** | Updates every open order at once, skipping delivered and cancelled ones |
| ⚠️ **Clear errors** | Stops if name, phone or amount is missing, and shows what the courier rejected |
| 🤖 **AI-assisted input** | A ready-made [prompt](PROMPT.md) turns messy chat messages into the order format |

## How it works

```mermaid
sequenceDiagram
    actor Seller
    participant Sheet as Google Sheet
    participant Script as Apps Script
    participant API as Steadfast API

    Seller->>Sheet: Paste order line
    Seller->>Script: Parse invoice
    Script->>Sheet: Fill columns, assign order ID
    Seller->>Script: Dispatch
    Script->>API: Create order
    API-->>Script: Parcel ID
    Script->>Sheet: Save parcel ID
    Seller->>Script: Sync statuses
    Script->>API: Check each open parcel
    API-->>Script: Delivery status
    Script->>Sheet: Update status
```

## Setup

1. **Create a Google Sheet** with a tab named `Orders` and these columns:

   | A | B | C | D | E | F | G |
   |---|---|---|---|---|---|---|
   | Order ID | Date | Customer name | Phone | Address | Parcel ID | Product |

   | H | I | J | K | L | M | P |
   |---|---|---|---|---|---|---|
   | Size | Quantity | Unit price | Delivery fee | Total | Status | Raw input |

2. Open **Extensions → Apps Script**, then paste in [`Code.js`](Code.js).
3. Replace `YOUR_API_KEY_HERE` and `YOUR_SECRET_KEY_HERE` with your Steadfast credentials.
4. Save, reload the sheet, and approve the permissions. A **📦 Steadfast System** menu appears.

## Usage

Put one order per row in column **P**, in this format:

```
Name | Phone | Address | Product | Size | Total | Delivery
```

```
John Doe | 01712345678 | House 42, Gulshan-2, Dhaka | K2 | 42 | 1500 | 120
```

Select the row, then use the menu:

| Menu item | Result |
|---|---|
| **Step 1: Parse Invoice** | Fills the row and assigns an order ID |
| **Step 2: Dispatch to Steadfast** | Creates the parcel and saves its ID |
| **🔄 Sync Delivery Statuses** | Refreshes all open orders |

### Status mapping

| Steadfast says | Sheet shows |
|---|---|
| `in_review` | Pending |
| `pending` | Shipped |
| `delivered` | Delivered |
| `cancelled`, `partial_delivered` | Cancelled |

## Keeping your keys safe

For anything beyond personal use, store the credentials in **Project Settings → Script Properties** instead of in the code:

```javascript
const API_KEY = PropertiesService.getScriptProperties().getProperty('API_KEY');
const SECRET_KEY = PropertiesService.getScriptProperties().getProperty('SECRET_KEY');
```

## Troubleshooting

| Message | Fix |
|---|---|
| "Please paste the Gemini output into Column P first!" | Column P of the selected row needs an order line separated by `\|` |
| "Name, Phone, or Total COD is missing" | Run Step 1 and check the row |
| "Connection Error" | Check your API credentials and internet connection |

## Author

Built by [**Sajir Hamid**](https://github.com/sajirhtml). Released under the [MIT License](LICENSE).
