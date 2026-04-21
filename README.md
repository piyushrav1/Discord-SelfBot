# Discord Shop Selfbot 🚀

A feature-rich Discord selfbot designed for shop automation, cryptocurrency tracking (LTC), and account utility management. Built with `discord.js-selfbot-v13`.

> [!WARNING]
> **Disclaimer**: Selfbots are against Discord's Terms of Service. Using this script can lead to your account being banned. Use it at your own risk, preferably on an alternative account.

---

## ✨ Features

### 🛒 Shop & Stock Management
- **Stocks**: Manage your inventory with `.addst`, `.removest`, and `.viewst`.
- **Auto-Responder**: Custom keyword triggers and responses stored in `autorespondersok.json`.
- **Auto-Claim**: Automatically messages in specific categories/channels.

### 💰 Cryptocurrency (LTC)
- **`.bal <address>`**: Check real-time LTC balance in USD and LTC.
- **`.tr <address>`**: View total transactions and history for an address.
- **`.ltc`**: Quick access to your LTC payment address.
- **`.pp`**: Quick access to your PayPal payment info.

### 🛠️ Utilities
- **AFK System**: Auto-reply when mentioned (`.afk true [reason]`).
- **Purge**: Clear your own messages (`.purge <count>`).
- **Token Checker**: Validate Discord tokens and check account age.
- **Avatar Setter**: Change your avatar via URL (`.setav <url>`).
- **Calculator**: Fast math via `.calc`.

---

## 🚀 Setup Instructions

### 1. Prerequisites
- [Node.js](https://nodejs.org/) (v16 or higher recommended)
- A Discord Account Token

### 2. Installation
Clone the repository and install dependencies:
```bash
git clone https://github.com/piyushrav1/Discord-SelfBot.git
cd Discord-SelfBot
npm install
```

### 3. Configuration
Create a `.env` file in the root directory and add your credentials:
```env
# Discord Configuration
DISCORD_TOKEN=your_discord_token_here
OWNER_ID=your_discord_user_id

# Payment Details
PAYPAL_EMAIL=your_email@example.com
LTC_ADDRESS=your_ltc_address_here
```

### 4. Run the Bot
```bash
node index.js
```

---

## 🛠️ Commands
| Command | Description |
| --- | --- |
| `.help` | Show all available commands |
| `.afk` | Enable/Disable AFK mode |
| `.stocks` | View current inventory |
| `.purge` | Delete your recent messages |
| `.price` | Check real-time crypto prices |
| `.checktoken` | Verify a Discord token |

---

## 🤝 Contribution
Feel free to fork this project and submit pull requests for any improvements or new features!
