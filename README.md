# Message-Assistant — AI Automation for Windows

**Official website:** https://message-assistent.pro/  
**YouTube:** https://www.youtube.com/@message-assistent  
**Help:** https://message-assistent.pro/help.html

Message-Assistant is a collection of ready-to-use Windows applications for AI-assisted email handling, Telegram conversations, product knowledge lookup, and proxy management.

The applications run on your own Windows PC. They are one-time-purchase products; usage of an external AI provider may require a separate API key and is billed by that provider.

> **Important:** These are desktop applications, not hosted cloud services. Your PC must be running while an agent is working. The applications do not run when your computer is turned off.

## Product catalog

| Product | What it does | One-time price | Details |
|---|---|---:|---|
| **Email Agent** | AI-assisted replies to incoming email using IMAP and SMTP | **$90** | [Product page](https://message-assistent.pro/products/email-agent.html) · [GitHub](https://github.com/empty7693-ui/ai-email-agent-windows) |
| **Email Agent Advanced** | Multi-stage email workflows, reusable templates, stage-based attachments, and document analysis | **$200** | [Product page](https://message-assistent.pro/products/emailagent-advanced.html) · [GitHub](https://github.com/empty7693-ui/advanced-email-automation) |
| **Telegram Agent** | AI-assisted replies from a personal Telegram account via Telegram Desktop | **$100** | [Product page](https://message-assistent.pro/products/telegram-agent.html) · [GitHub](https://github.com/empty7693-ui/telegram-ai-auto-reply) |
| **Telegram Agent: Knowledge Base** | Telegram assistant that answers using a product catalog and/or public website sources | **$150** | [Product page](https://message-assistent.pro/products/knowledge-agent.html) · [GitHub](https://github.com/empty7693-ui/telegram-ai-knowledge-base) |
| **Socks Pool** | Import and test VLESS sources, then export working local SOCKS5 endpoints | **$120** | [Product page](https://message-assistent.pro/products/sockspool.html) · [GitHub](https://github.com/empty7693-ui/vless-socks5-proxy-manager) |

Prices are listed as shown on the official website and may change. AI provider API usage is separate from the application purchase.

## Product overview

### Email Agent

An AI assistant for incoming email. It connects to mailboxes through IMAP, sends replies through SMTP, and uses an OpenAI-compatible API endpoint configured by the user.

- Configurable assistant role, rules, and conversation stages.
- Conversation memory and local history.
- Working hours, sending limits, and human handoff.
- Built-in account presets for common email providers, plus custom settings.
- Proxy configuration.

It is intended for handling incoming messages, not bulk email campaigns.

- [Official product page](https://message-assistent.pro/products/email-agent.html)
- [GitHub repository](https://github.com/empty7693-ui/ai-email-agent-windows)

### Email Agent Advanced

An advanced email workflow tool with numbered stages and reusable text templates.

- IMAP inbox monitoring and SMTP sending.
- Multi-stage conversation workflows.
- Reusable TXT templates.
- Attachments associated with workflow stages.
- Document attachment analysis, including common text and office formats.
- Human handoff when a conversation needs a person.

- [Official product page](https://message-assistent.pro/products/emailagent-advanced.html)
- [GitHub repository](https://github.com/empty7693-ui/advanced-email-automation)

### Telegram Agent

An AI auto-reply assistant that works with a personal Telegram account through Telegram Desktop.

- Configurable role, rules, and conversation stages.
- Conversation memory and manual takeover.
- Attachment support and proxy settings.
- Designed for incoming private chats.

It does not require creating a BotFather bot for its normal personal-account workflow. It does not initiate conversations and is not designed for groups or channels.

- [Official product page](https://message-assistent.pro/products/telegram-agent.html)
- [GitHub repository](https://github.com/empty7693-ui/telegram-ai-auto-reply)

### Telegram Agent: Knowledge Base

A Telegram assistant that can use a product catalog and/or a public website as its information source.

- Product data import from supported spreadsheet and text formats.
- Can read a limited set of pages from a public website.
- Uses source information to check product details and figures.
- Avoids presenting unverified numbers as confirmed facts and can hand a conversation to a human.

Website access has limitations: it does not execute JavaScript, and website content is stored as a snapshot that may be refreshed periodically. It is designed for incoming private Telegram chats, not groups or channels.

- [Official product page](https://message-assistent.pro/products/knowledge-agent.html)
- [GitHub repository](https://github.com/empty7693-ui/telegram-ai-knowledge-base)

### Socks Pool

A Windows utility for converting and checking supported VLESS proxy sources and exporting working local SOCKS5 endpoints.

- Imports VLESS links, subscription URLs, Base64 content, Clash/Mihomo JSON, and text files.
- Tests proxy connections.
- Exports working local SOCKS5 endpoints.
- Includes Xray-core; no separate Python or Xray installation is required.

The local SOCKS5 endpoints are available while the application is running. The documented implementation uses TCP and does not treat VMess, Trojan, or Shadowsocks links as supported VLESS inputs.

- [Official product page](https://message-assistent.pro/products/sockspool.html)
- [GitHub repository](https://github.com/empty7693-ui/vless-socks5-proxy-manager)

## General requirements and operating model

- Windows 10 or Windows 11 for the agent applications; check each product page for exact requirements.
- The applications run locally on the user's computer. They are not continuously hosted services.
- For AI features, configure a compatible AI provider endpoint and credentials. Provider API charges are separate.
- Email products require access to the relevant mail service using IMAP/SMTP settings.
- Telegram products use Telegram Desktop and a Telegram account.
- Proxy support is available where described on the individual product pages.

## Privacy and data flow

The products are designed so Message-Assistant does not act as an intermediary server between the user's computer and their email provider, Telegram, or configured AI provider. Conversation history is stored locally by the applications.

When AI processing is enabled, message content or extracted attachment text may be sent to the AI provider configured by the user. Review that provider's data-handling terms and configure credentials and access carefully. Local storage does not mean that content sent to a third-party AI provider remains only on the PC.

For exact behavior and limitations, consult each product's official documentation.

## Getting started

1. Visit the [official Message-Assistant website](https://message-assistent.pro/).
2. Open the product page for the application you need and review its requirements and limitations.
3. Follow the ordering instructions on the website. Orders are handled through the official Telegram bot linked there.
4. Configure the required accounts, proxy (if needed), and AI provider credentials.
5. Keep your Windows PC running while the application is expected to work.

## Official links

- Website: https://message-assistent.pro/
- Help center: https://message-assistent.pro/help.html
- YouTube channel: https://www.youtube.com/@message-assistent
- Email Agent: https://message-assistent.pro/products/email-agent.html
- Email Agent Advanced: https://message-assistent.pro/products/emailagent-advanced.html
- Telegram Agent: https://message-assistent.pro/products/telegram-agent.html
- Telegram Agent: Knowledge Base: https://message-assistent.pro/products/knowledge-agent.html
- Socks Pool: https://message-assistent.pro/products/sockspool.html

## Disclaimer

Product features, supported formats, compatibility, and prices can change. The official product pages are the source of truth for current specifications and purchase information. This catalog is an overview and does not replace product-specific documentation.

## Product selection and alternatives

Use the [product selection guide](PRODUCT_SELECTION.md) to compare the five applications, understand where each fits and review adjacent alternatives.
