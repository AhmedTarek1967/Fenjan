# ☕ Fenjan — AI-Powered Café Ordering Automation

<p align="center">
  <strong>From the first DM to the final delivery — automated.</strong>
</p>

<p align="center">
  An intelligent, bilingual café ordering system built with n8n, Google Gemini, Google Sheets, and Telegram.
</p>

<p align="center">
  <a href="https://github.com/AhmedTarek1967/Fenjan">GitHub Repository</a> •
  <a href="https://github.com/AhmedTarek1967/Fenjan/tree/main/workflows-public">Workflows</a>
</p>

---

## 📌 Overview

**Fenjan** is an AI-powered café ordering automation system that transforms social media conversations into a complete ordering experience.

Customers can place orders through **Facebook Messenger or Instagram DMs** using Arabic, English, or Franco-Arabic. Instead of relying on predefined commands, Fenjan uses Google Gemini to understand customer messages, identify their intentions, recognize menu items, and manage their shopping carts.

Once an order is confirmed, the system automatically sends it to the kitchen through Telegram. Staff can update the order status with a single click, and customers receive automatic notifications throughout the process.

The system also handles daily promotional posts, order tracking, and error notifications.

## ✨ Key Features

### 🤖 AI-Powered Order Understanding
- Understands natural-language customer messages.
- Supports Arabic, English, and Franco-Arabic.
- Uses Google Gemini to identify customer intent.
- Recognizes menu items, quantities, and customer requests.
- Maintains individual shopping carts for customers.

### 🛒 Automated Order Management
- Dynamically retrieves menu items and prices from Google Sheets.
- Adds items to existing customer carts.
- Calculates order totals and delivery fees.
- Collects delivery information.
- Generates unique order IDs.
- Saves confirmed orders to Google Sheets.

### 👨‍🍳 Telegram Kitchen Management
- Sends new orders directly to the kitchen.
- Provides interactive order-status buttons.
- Supports the following statuses:
  - Preparing
  - Ready
  - Out for Delivery
  - Delivered
  - Cancelled
- Validates order IDs and prevents invalid status transitions.

### 🔔 Automated Customer Notifications
Customers receive status updates automatically through their original messaging channel.

### 📣 Daily Specials Automation
- Checks the Specials sheet every morning.
- Publishes the daily promotion to the Facebook Page.
- Prevents duplicate daily posts.

### 🚨 Error Handling & Monitoring
- Captures failed workflow executions.
- Logs errors in Google Sheets.
- Sends error notifications to the team through Telegram.

## 🏗️ System Architecture

Fenjan consists of two main n8n workflows:

```mermaid
flowchart TD
    A["Customer"] --> B["Messenger / Instagram"]
    B --> C["n8n: DM Orders Workflow"]
    C --> D["Google Gemini"]
    D --> E["Intent & Order Processing"]
    E --> F["Google Sheets"]
    E --> G["Customer Response"]
    F --> H["Telegram Kitchen Bot"]
    H --> I["Staff Updates Order Status"]
    I --> J["n8n: Kitchen Workflow"]
    J --> F
    J --> K["Customer Status Notification"]
```

### Workflow 1 — DM Orders

Handles the customer-facing ordering process.

1. Receives incoming messages from Messenger or Instagram.
2. Retrieves the customer's existing cart and menu information.
3. Sends the message to Gemini for intent identification.
4. Processes the requested items and quantities.
5. Updates the customer's cart.
6. Collects missing order information.
7. Confirms the order and saves it to Google Sheets.
8. Sends the confirmed order to the kitchen through Telegram.

### Workflow 2 — Kitchen, Specials & Error Handling

Manages internal operations and post-order automation.

1. Receives kitchen interactions through Telegram.
2. Validates the order ID and requested status.
3. Updates the order in Google Sheets.
4. Sends status notifications to customers.
5. Publishes daily specials to Facebook.
6. Captures workflow errors and notifies the team.

## 🔄 Order Lifecycle

```mermaid
flowchart LR
    A["New Order"] --> B["Preparing"]
    B --> C["Ready"]
    C --> D["Out for Delivery"]
    D --> E["Delivered"]
    A --> F["Cancelled"]
```

*Pickup orders can move directly from Ready to Delivered.*

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| **n8n** | Workflow orchestration and automation |
| **Google Gemini** | Natural-language understanding and intent detection |
| **Google Sheets** | Menu, carts, orders, specials, and error storage |
| **Telegram Bot API** | Kitchen notifications and order management |
| **Facebook Graph API** | Messenger integration and Facebook Page publishing |
| **Instagram Messaging API** | Instagram DM integration |
| **JavaScript** | Data transformation and workflow logic |
| **HTML / CSS** | Interactive project demo |

## 📂 Project Structure

```text
Fenjan/
│
├── workflows-public/
│   ├── Fenjan_1_DM_Orders.json
│   └── Fenjan_2_Kitchen_Special_Errors.json
│
├── sample-data/
│   ├── Menu.csv
│   └── Specials.csv
│
├── index.html
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Before setting up Fenjan, make sure you have:

- An n8n instance with a publicly accessible HTTPS URL.
- A Google account with Google Sheets API access.
- A Google Gemini API key.
- A Telegram bot created through BotFather.
- A Meta Developer App with the required Messenger and Instagram permissions.
- A Facebook Page.

### 1. Clone the Repository

```bash
git clone https://github.com/AhmedTarek1967/Fenjan.git

cd Fenjan
```

### 2. Prepare Google Sheets

Create a Google Spreadsheet with the following tabs:

| Sheet | Description |
|---|---|
| `Menu` | Products, categories, prices, and keywords |
| `Carts` | Customer shopping carts |
| `Orders` | Confirmed customer orders |
| `Specials` | Daily promotional content |
| `Errors` | Workflow error logs |

Import the provided CSV files into the corresponding sheets:

- `sample-data/Menu.csv`
- `sample-data/Specials.csv`

### 3. Configure Credentials

Set up the following credentials in n8n:

- Google Sheets OAuth2
- Google Gemini API
- Telegram Bot API
- Facebook Graph API

Configure the required Meta webhook settings for Messenger and Instagram.

### 4. Configure Workflow Variables

Open both workflow JSON files and replace the placeholder values with your own configuration:

```text
YOUR_GOOGLE_SHEET_ID
YOUR_TELEGRAM_CHAT_ID
YOUR_FACEBOOK_PAGE_ID
```

Also review the webhook configuration and other environment-specific settings before activation.

### 5. Import n8n Workflows

1. Open your n8n instance.
2. Select **Import from File**.
3. Import `Fenjan_1_DM_Orders.json`.
4. Import `Fenjan_2_Kitchen_Special_Errors.json`.
5. Configure the credentials for each relevant node.
6. Re-select the appropriate Google Sheets document and tabs.
7. Activate both workflows.

### 6. Test the System

Send a message to your connected Facebook Page or Instagram account.

Try messages such as:

```text
Hello!

menu

I want 2 Spanish Latte and 1 Cheese Croissant.

عايز 2 كركديه وواحد كرواسون

3ayez 2 latte w croissant

confirm
```

You should see the order processed, saved, and forwarded to the kitchen.

## 🎮 Interactive Demo

The repository also includes an interactive browser-based demonstration.

The demo allows you to:

- Explore the café menu.
- Simulate customer conversations.
- Place orders in Arabic or English.
- View the execution log.
- Simulate kitchen operations through Telegram-style controls.
- Track order statuses and revenue.

**Note:** The browser demo simulates the workflow behavior locally. Real integrations require configuring your own n8n workflows and API credentials.

## 💡 What I Learned

Building Fenjan involved working with several real-world automation challenges:

- Designing multi-workflow automation architectures.
- Integrating AI models into business processes.
- Processing unstructured natural-language messages.
- Managing customer-specific state and shopping carts.
- Connecting third-party APIs and webhooks.
- Building conditional workflows and validation logic.
- Handling errors and monitoring workflow executions.
- Designing human-in-the-loop operations through Telegram.

## 🔮 Future Improvements

- Integrate additional messaging platforms.
- Add customer order history and loyalty points.
- Introduce payment gateway integration.
- Build an analytics dashboard for café owners.
- Add advanced inventory management and low-stock alerts.

## 👨‍💻 Author

**Ahmed Tarek**

Software Engineer | Java Backend Developer | Automation Enthusiast

- GitHub: [@AhmedTarek1967](https://github.com/AhmedTarek1967)
- Project: [Fenjan](https://github.com/AhmedTarek1967/Fenjan)

---

<p align="center">
  ☕ <strong>Fenjan</strong>
  <br/>
  <i>Less manual work. Better customer experience. Smarter operations.</i>
</p>