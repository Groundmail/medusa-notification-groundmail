<p align="center">
  <a href="https://groundmail.dev?utm_source=github&utm_medium=readme&utm_campaign=medusa-notification-groundmail">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://app.groundmail.dev/images/github/readme-logo-dark.png">
      <img alt="Groundmail" src="https://app.groundmail.dev/images/github/readme-logo-light.png" height="44">
    </picture>
  </a>
</p>

<h1 align="center">Groundmail for Medusa</h1>

<p align="center">
  A <a href="https://medusajs.com">Medusa</a> v2 notification provider for the Groundmail transactional email API.<br>
  Order confirmations, shipping updates and password resets go out on the <code>email</code> channel through Groundmail.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/medusa-notification-groundmail"><img alt="npm" src="https://img.shields.io/npm/v/medusa-notification-groundmail?color=a3461f&label=npm"></a>
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-b48f62"></a>
</p>

<p align="center">
  <a href="https://docs.groundmail.dev/frameworks/medusa?utm_source=github&utm_medium=readme&utm_campaign=medusa-notification-groundmail">Docs</a> ·
  <a href="https://app.groundmail.dev/signup?utm_source=github&utm_medium=readme&utm_campaign=medusa-notification-groundmail">Get a free account</a> ·
  <a href="https://groundmail.dev?utm_source=github&utm_medium=readme&utm_campaign=medusa-notification-groundmail">groundmail.dev</a>
</p>

---

## Install

```bash
npm install medusa-notification-groundmail
```

```bash
GROUNDMAIL_API_KEY=gm_your_key_here
```

## Configure

```ts
// medusa-config.ts
module.exports = defineConfig({
  // ...
  modules: [
    {
      resolve: '@medusajs/medusa/notification',
      options: {
        providers: [
          {
            resolve: 'medusa-notification-groundmail',
            id: 'groundmail',
            options: {
              channels: ['email'],
              api_key: process.env.GROUNDMAIL_API_KEY,
              from: 'Acme <orders@yourdomain.com>',
            },
          },
        ],
      },
    },
  ],
})
```

## Send

From a subscriber or workflow:

```ts
await notificationModuleService.createNotifications({
  to: order.email,
  channel: 'email',
  template: 'order-placed',
  data: { order: { display_id: order.display_id, total: order.total } },
})
```

Without `content`, the provider sends the [Groundmail template](https://docs.groundmail.dev/templates?utm_source=github&utm_medium=readme&utm_campaign=medusa-notification-groundmail) whose id or alias matches `template`, with `data` as its variables. Nested keys are joined with underscores, so `{{order_display_id}}` in the template reads `data.order.display_id`.

To send your own markup instead, pass `content: { subject, html, text }`.

## Options

| Option | Purpose |
|--------|---------|
| `api_key` | Groundmail API key. Falls back to `GROUNDMAIL_API_KEY` |
| `from` | Default From address, on a verified domain |
| `reply_to` | Default Reply-To address |
| `templates` | Map Medusa template names to Groundmail templates, e.g. `{ "order-placed": "order_confirmation" }` |
| `base_url` | Override the API base URL |

`provider_data` on a notification can carry `cc`, `bcc`, `replyTo`, `tags`, `headers`, `idempotencyKey` and `scheduledAt`.

## Contributing

Found a bug or want something added? [Open an issue](https://github.com/Groundmail/medusa-notification-groundmail/issues). This code is published here on each release, so we port fixes rather than merging pull requests directly. The HTTP client itself is the [`groundmail`](https://www.npmjs.com/package/groundmail) package.

## Why Groundmail

- **Mailboxes for your agents.** Give an agent its own email address: it receives mail, replies in the thread and picks up sign-up codes on its own. No account needed to start. [Agent mailboxes](https://groundmail.dev/features/mailboxes/?utm_source=github&utm_medium=readme&utm_campaign=medusa-notification-groundmail)
- **Sign-in codes on their own IPs.** Transactional email (sign-in codes, password resets, receipts) sends from its own IPs. Product email and opt-in newsletters share IPs built for that kind of mail, so a newsletter never shares a pool with your password resets. We run our own mail servers and never send cold outreach or bought lists.
- **Start free.** Free covers 3,000 emails a month. After that, pay as you go is $15 a month with 20,000 emails included, then from $0.70 per 1,000, less as you grow. [Pricing](https://groundmail.dev/pricing/?utm_source=github&utm_medium=readme&utm_campaign=medusa-notification-groundmail)
- **Built for code and for agents.** REST API, SMTP, SDKs for Node, Python, Go, PHP and Ruby, a CLI, and an MCP server for Claude, ChatGPT and Cursor.

## All Groundmail libraries

| Use | Package |
|-----|---------|
| Node.js / TypeScript | [`groundmail`](https://www.npmjs.com/package/groundmail) on npm |
| Python (Django), Go, Ruby (Rails Action Mailer) | [Groundmail/groundmail-sdks](https://github.com/Groundmail/groundmail-sdks) |
| PHP | [Groundmail/groundmail-php](https://github.com/Groundmail/groundmail-php) |
| Laravel | [Groundmail/groundmail-laravel](https://github.com/Groundmail/groundmail-laravel) |
| Symfony Mailer | [Groundmail/groundmail-symfony-mailer](https://github.com/Groundmail/groundmail-symfony-mailer) |
| Nodemailer | [Groundmail/groundmail-nodemailer](https://github.com/Groundmail/groundmail-nodemailer) |
| NestJS | [Groundmail/nestjs-groundmail](https://github.com/Groundmail/nestjs-groundmail) |
| Strapi | [Groundmail/strapi-provider-email-groundmail](https://github.com/Groundmail/strapi-provider-email-groundmail) |
| Medusa | [Groundmail/medusa-notification-groundmail](https://github.com/Groundmail/medusa-notification-groundmail) |
| AdonisJS | [Groundmail/adonisjs-groundmail](https://github.com/Groundmail/adonisjs-groundmail) |
| Phoenix (Swoosh) | [Groundmail/swoosh_groundmail](https://github.com/Groundmail/swoosh_groundmail) |
| CLI | [`groundmail-cli`](https://www.npmjs.com/package/groundmail-cli) on npm |
| MCP server (Claude, ChatGPT, Cursor) | [Groundmail/groundmail-mcp](https://github.com/Groundmail/groundmail-mcp) |
| Agent skills and Claude Code plugin | [Groundmail/groundmail-skills](https://github.com/Groundmail/groundmail-skills) |
| Email templates (React Email, MJML, HTML) | [Groundmail/email-templates](https://github.com/Groundmail/email-templates) |

[Website](https://groundmail.dev?utm_source=github&utm_medium=readme&utm_campaign=medusa-notification-groundmail) · [Docs](https://docs.groundmail.dev?utm_source=github&utm_medium=readme&utm_campaign=medusa-notification-groundmail) · [Pricing](https://groundmail.dev/pricing/?utm_source=github&utm_medium=readme&utm_campaign=medusa-notification-groundmail) · [Sign up free](https://app.groundmail.dev/signup?utm_source=github&utm_medium=readme&utm_campaign=medusa-notification-groundmail)
