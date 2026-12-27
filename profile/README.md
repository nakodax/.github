# NakodaX

**Business IP Protection Platform**

## Control documents, data, and code after you send them

NakodaX is a platform for secure document sharing, secure data sharing with partners, and source code protection. It keeps your documents, data, and code encrypted and under your control after you share them. NakodaX also builds NakodaX Governor, for AI security, AI governance, and AI compliance.

NakodaX protects documents, data pipelines, media, email attachments, and software with encryption and permission checks at the point of use. You can change, limit, or revoke access at any time, including after content has been shared, downloaded, or forwarded.

🔗 **Website:** [nakodax.com](https://nakodax.com)  
💼 **LinkedIn:** [linkedin.com/company/nakodax](https://www.linkedin.com/company/nakodax)  
🐦 **X:** [x.com/nakodax](https://x.com/nakodax)  
📘 **Facebook:** [facebook.com/NakodaX](https://www.facebook.com/profile.php?id=61593930167917)  
📸 **Instagram:** [instagram.com/nakodaxtech](https://www.instagram.com/nakodaxtech)  
✉️ **Support:** [nakodax.com/support](https://nakodax.com/support)

## What we build

Traditional sharing relies on trust once content has been sent. NakodaX keeps content protected after delivery, so you can decide who can access it, what they can see, how long access lasts, and when it ends.

NakodaX does not store or access the readable version of your content. Documents are encrypted before upload, data stays in your environment, and source code remains protected inside your own software.

## Our products

### <img src="https://raw.githubusercontent.com/nakodax/.github/HEAD/profile/images/nakodax-documents-tile.svg" width="28" height="28" align="center" alt=""> NakodaX Document Protection

Protect contracts, presentations, PDFs, spreadsheets, photos, and other sensitive files.

* Require an NDA before a file opens, with a signed record of who agreed and when
* Share a whole deal in one Data Room, with one NDA for the room
* Protect attachments in Gmail and Outlook on the web
* Redact sensitive details from PDFs and images before sharing
* Add a watermark that shows who is reading

[Learn more](https://nakodax.com/documents) · [Open the platform](https://box.nakodax.com)

### <img src="https://raw.githubusercontent.com/nakodax/.github/HEAD/profile/images/nakodax-source-tile.svg" width="28" height="28" align="center" alt=""> NakodaX Source Protection

Let customers run your software on their own infrastructure without giving them a readable copy of your source code.

* Protect code written in Python, JavaScript, TypeScript, and SQL
* Connect repositories from GitHub, GitLab, and Bitbucket
* Find your most valuable code, then choose what to lock
* Give developers stand-in code, so they can build and test without the real code
* Require a second admin to approve changes to locked code
* See where protected software runs and when it last checked in

[Learn more](https://nakodax.com/source) · [Open the platform](https://app.nakodax.com)

### <img src="https://raw.githubusercontent.com/nakodax/.github/HEAD/profile/images/nakodax-data-tile.svg" width="28" height="28" align="center" alt=""> NakodaX Data Protection

Extract data from your warehouse, apply protection, and securely share it with vendors, partners, and customers.

* Connect Snowflake, Databricks, BigQuery, ClickHouse, and PostgreSQL
* Connect Amazon S3, Azure Blob Storage, Google Cloud Storage, and SFTP
* Switch off one partner without affecting the others
* Let partners ask for more time, and decide each request
* See every read, and get an alert when a feed is late or fails

[Learn more](https://nakodax.com/data) · [Open the platform](https://data.nakodax.com)

## Also from NakodaX

### <img src="https://raw.githubusercontent.com/nakodax/.github/HEAD/profile/images/governor-icon.svg" width="28" height="28" align="center" alt=""> NakodaX Governor

NakodaX Governor (also called Governor AI) is a platform for AI security, AI governance, and AI compliance. It checks the requests your apps and agents send to AI before it answers, stops sensitive data going out, and checks the reply. In preview.

* Find personal data, passwords, API keys, and card numbers in prompts, replies, and agent actions
* Allow, adjust, or block each request, with the rule that applied and the reason
* Keep an audit log of every decision as evidence
* Start in monitor mode, then enforce when you are ready
* Add it with Python, TypeScript, a REST API, or the Claude Code plugin

**Regulation packs.** Each pack is a set of rules for one regulation or risk:

| Area | Packs |
|---|---|
| Privacy and data protection | GDPR, DPDP India, personal data (US, UK, India) |
| Healthcare | HIPAA |
| Financial services | FINRA communications (Rule 2210), investment suitability, trade confirmation |
| Contracts and AI assistants | Contract review, AI assistant safety |

Governor helps you check content against these rules. It does not certify compliance or replace your own review.

[Learn more](https://governorai.studio) · [Open the platform](https://app.governorai.studio) · [Try the demo](https://demo.governorai.studio)

**Demo apps.** See Governor working inside a business app:

| Demo | For |
|---|---|
| [Check client recommendations before they are sent](https://demo.governorai.studio/demo-apps/wealth-advisor) | Wealth advisory |
| [Check broker trade confirmations before settlement](https://demo.governorai.studio/demo-apps/trade-confirmation) | Trade operations |
| [Check contracts before signing](https://demo.governorai.studio/demo-apps/legal-risk) | Legal |
| [Check data use against GDPR before launch](https://demo.governorai.studio/demo-apps/gdpr-audit) | Privacy, EU |
| [Check data use against the DPDP Act before launch](https://demo.governorai.studio/demo-apps/dpdp-desk) | Privacy, India |
| [Review a client’s DPDP documents and draft the control register](https://demo.governorai.studio/demo-apps/dpdp-review) | Chartered accountants, India |

For developers: [Claude Code plugin](https://github.com/nakodax/claude-code-plugins) · [TypeScript SDK](https://www.npmjs.com/package/@nakodax/governor) · [Python SDK](https://pypi.org/project/nkx-governor/)

#### Governor for developers, inside Claude

**Keep coding at full speed, with a compliance record that builds itself.** Governor works inside Claude Code and claude.ai. It flags API keys, passwords, and customer data that slip into prompts, tool calls, and replies, and keeps the evidence your security and compliance teams ask for.

| | What it does | What you get |
|---|---|---|
| **Claude Code plugin** | Checks each prompt against your organization's rules, and scans tool calls and replies for personal data and secrets | Runs in the background and never blocks or delays your work. Sign in once, with no API key to copy |
| **MCP connector** | Gives Claude two read-only tools: `check_message` checks text against your rules, and `scan_text` finds personal data and secrets | Ask Claude to check a message, log, or snippet before you share it, and get a decision with an audit ID |

Install the plugin in Claude Code:

```
/plugin marketplace add nakodax/claude-code-plugins
/plugin install nakodax-governor@nakodax
```

The plugin includes the connector: run `/mcp` and choose Governor to sign in. For claude.ai, add `https://api.governorai.studio/mcp` as a custom connector.

The plugin sends prompts, tool inputs and results, and replies to your Governor app. The connector sends only the text Claude passes to it. [Read the setup guide](https://governorai.studio/connect-claude).

## What NakodaX can protect

### Documents

Works with Google Drive, Microsoft SharePoint, OneDrive, Google Photos, and Dropbox.

* Revoke access after a file has been sent
* Set an expiry date for access
* Limit how many times a document can be opened
* Share selected pages, slides, rows, or columns
* Encrypt files in the browser before upload
* Let recipients open protected files without creating an account
* See document level analytics for opens and usage

### Email attachments

Encrypt attachments before they leave your device. A forwarded, archived, or leaked email does not automatically grant access to the protected attachment. You can revoke access to the attachment independently of the email.

### Photos and video

Choose who can view a photo or video, set how long access lasts, limit views, and revoke access whenever needed.

### Data

Extract data from a warehouse, protect it, and share it with the people who need it.

* Share all data or only selected data
* Filter rows for each recipient
* Hide, mask, or encrypt selected columns
* Give vendors, partners, and customers their own controlled view
* Set an expiry date for access
* Set and enforce retention periods
* End access when policy requires it, not only when a contract ends
* Load protected data into a destination warehouse
* Work with Snowflake and Databricks without requiring Enterprise editions
* Keep data in your environment without storing it on NakodaX servers

### AI Protection

AI Protection is built into NakodaX Document Protection, Data Protection, and Source Protection. Content is locked with AES-256 encryption, so a protected copy pasted into an AI tool is not readable. To let AI read part of a file, redact it or share only the part you choose.

NakodaX does not block AI tools, and it cannot protect a readable copy that someone already has.

### Source code and intellectual property

Source code is often shared with developers, vendors, and customers so they can build, maintain, deploy, or run software. Once someone receives a readable copy, it can be copied, backed up, or retained after an engagement ends.

Contracts define what should happen to that code. They do not show you who still has a copy or prevent it from being reused.

AI makes this risk larger. A copied codebase can be uploaded for analysis, generation, or refactoring. It can be reshaped into a similar product, shared with another party, or used to help build a competitor.

NakodaX lets software run on customer infrastructure while your proprietary logic remains protected and access stays under your control.

* Deploy software without handing over readable source code
* Keep proprietary code encrypted at rest
* Decrypt code only when the software runs
* Control access for each customer deployment
* End access for one customer without affecting others
* End software access automatically when a contract ends
* Reduce reliance on contracts alone to protect valuable source code

## How it works

1. **Protect at the source.** Documents are encrypted in the browser, data is protected before sharing, and source code remains encrypted until the software runs.

2. **Share as needed.** Send protected content through email, cloud storage, a data pipeline, or NakodaX.

3. **Check permission at use time.** NakodaX confirms that access is still allowed.

4. **Change access anytime.** Revoke, limit, extend, or expire access after sharing.

## Developer tools

| Tool | What it does | Install |
|---|---|---|
| [nkx](https://github.com/nakodax/nkx-cli) | Command-line tool for NakodaX Source Protection: decrypt and re-encrypt files in CI builds, and unlock protected code for approved change sessions | `brew install nakodax/tap/nkx` |
| [nkx-upload](https://github.com/nakodax/nkx-upload) | Encrypt and upload video and audio recordings up to 5 GB to NakodaX box | `brew install nakodax/tap/nkx-upload` or `scoop install nakodax/nkx-upload` |

Package sources: [homebrew-tap](https://github.com/nakodax/homebrew-tap) and [scoop-bucket](https://github.com/nakodax/scoop-bucket).

## Try it yourself

Our code is public. Our source is not. Protected by NakodaX.

| Repository | What you can do |
|---|---|
| [nkx-sample-app](https://github.com/nakodax/nkx-sample-app) | Unlock a small encrypted app on your own computer with a free trial key |
| [nkx-source-protection](https://github.com/nakodax/nkx-source-protection) | Clone it, open a file and see the encrypted source |
| [nkx-data-protection](https://github.com/nakodax/nkx-data-protection) | Clone it, open a file and see the encrypted source |
| [nkx-document-protection](https://github.com/nakodax/nkx-document-protection) | Clone it, open a file and see the encrypted source |

Read the story:

* [Our code is public. Our source is not.](https://nakodax.com/blog/what-an-encrypted-repository-looks-like-on-github)
* [Can you ship your source code to a customer without them reading it?](https://nakodax.com/blog/ship-source-code-without-readable-copy)
* [How do you protect source code in a CI build?](https://nakodax.com/blog/how-to-protect-source-code-in-ci)

## Frequently asked questions

### What is NakodaX?

NakodaX is a platform that keeps documents, data pipelines and source code under your control after you share them. Content is encrypted, and each open checks that access is still allowed.

### How is NakodaX different from password-protecting a file?

A password protects a file only until someone shares the password or the file. NakodaX checks permission every time the content is opened, so you can revoke access after it has been sent, forwarded or downloaded.

### Can NakodaX read my content?

No. Documents are encrypted before upload, data stays in your environment, and source code stays protected inside your own software.

### Can you revoke a document after sending it?

Yes. When you revoke access in NakodaX Document Protection, every protected copy stops opening, even one that was downloaded or forwarded. You can also set an expiry date or limit the number of opens. Revoking does not erase what someone has already seen.

### How do you share data with a partner without giving them the whole table?

NakodaX Data Protection gives each partner their own view, with only the rows and columns they need. Sensitive columns can be hidden or sealed. You can set an end date, or switch off one partner while the others carry on.

### Can customers run your software without reading the source code?

Yes. With NakodaX Source Protection, the files you choose stay encrypted on the customer's servers. Python, JavaScript, and TypeScript files open in memory only while the software runs. Each customer has their own key, so you can end access for one without affecting the rest. Access stops the next time the software starts or checks in.

### What is NakodaX Governor?

NakodaX Governor checks every request your apps and agents send to AI before the AI answers, and checks the reply. It finds personal data and secrets, applies the regulation packs you choose, and returns a decision: allowed, adjusted, or blocked. Each decision is kept in an audit log.

### Which regulations does NakodaX Governor check?

Governor has packs for GDPR, HIPAA, FINRA communications, and India's DPDP Act, along with personal data, investment suitability, trade confirmation, contract review, and AI assistant safety. If your rules are not covered, Governor can build a custom pack around your policies.

### How is Governor different from AI guardrails and AI governance tools?

AI guardrails typically flag categories such as personal data or toxic content. AI governance platforms typically track models, risks, and paperwork. Governor decides whether each request and reply meets the rule that applies, names the rule, and keeps the evidence.

### Does Governor make my business compliant?

No tool can do that on its own. Governor helps you check content against the rules its packs name and keeps a record of every decision. It is not legal advice.

## Follow our work

This organization is where we share NakodaX projects, product components, and technical work.

Explore our repositories or visit [nakodax.com](https://nakodax.com) to learn more.
