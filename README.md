# Telegram Football Store Bot

A Telegram bot for managing orders in a football clothing store, built on n8n with an AI Agent that handles customer conversations and automatically updates inventory.

## What the Bot Does

- Responds to customers on Telegram automatically
- Classifies messages: purchase order, question, complaint, suggestion
- If a purchase order, asks for missing details (name, phone, product, size, color)
- Once all details are collected, logs the order in Google Sheets and updates inventory

## Workflow

```
Telegram Trigger
    → Get Products Sheet
    → Get Inventory Sheet
    → Code (builds the catalog)
    → AI Agent
    → If (complete purchase order?)
        → Yes: Append Order + Update Inventory + Send Reply
        → No:  Send Reply
    → Append Log
```

## Requirements

- n8n (self-hosted or cloud)
- Telegram Bot Token
- OpenRouter API Key (model: gpt-4o-mini)
- Google Sheets with 4 sheets: Products, Inventory, Orders, Sheet1

## Google Sheets Structure

**Products**
| Product_ID | Name | Price |

**Inventory**
| Product_ID | Name | Size | Color | Quantity | Reserved | Available |

**Orders**
| Timestamp | Order_ID | Customer_Name | Phone | Product_ID | Size | Color | Quantity | Status |

**Sheet1** (conversation log)
| Timestamp | User | Message | Category | AI Reply |

## Setup

1. Download `workflow.json` and import it into n8n
2. Open each node with a warning and connect your own credentials
3. In every Google Sheets node, replace `REPLACE_WITH_YOUR_SPREADSHEET_ID` with your Spreadsheet ID
4. Activate the workflow

## Notes

- The workflow contains no credentials — each user adds their own
- Inventory updates automatically on every order (Reserved and Available columns)
- The AI Agent has memory and remembers the conversation with each customer
