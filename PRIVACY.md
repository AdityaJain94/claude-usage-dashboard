# Privacy Policy

## Claude Usage Dashboard

Published by ToolForge Labs

**Effective date:** July 5, 2026

Claude Usage Dashboard is a Chrome extension that helps you monitor your
Claude usage — your 5-hour session, weekly limits, and an estimate of the
size of your current conversation — directly on claude.ai. It is designed
to be private by default: all information is processed locally on your
own device, and the extension operates without any servers, accounts, or
tracking of any kind.

---

## How the Extension Works

The extension reads usage information that is already available within
your authenticated Claude session — the same information Claude's own
interface uses to show your limits — including information contained in
responses the Claude web application receives on your device. From this,
it displays your session and weekly usage, reset times, subscription
tier, and current model.

To show the size of your current conversation, the extension reads the
conversation text visible in your open claude.ai tab and calculates an
approximate token count. This calculation happens in memory on your
device; the text itself is immediately discarded and is never stored or
transmitted.

## Network Communication

- The extension communicates **only with claude.ai**, within your own
  authenticated session.
- It has **no backend** and **no external servers**.
- It uses **no analytics** and **no telemetry**.
- All processing occurs **locally in your browser**.

The only other action the extension can take is opening the developer's
Ko-fi support page in a new browser tab — and only when you click the
support button yourself. No data accompanies that action.

## Information Stored on Your Device

The extension stores a small amount of information locally in your
browser (Chrome's extension storage). This information never leaves your
device. It includes:

- Your preferences (theme, fallback plan, display options)
- Dashboard layout state
- Local usage history (daily estimated activity)
- Estimated token statistics for your conversations
- Conversation titles (never message content)
- Your detected subscription tier
- Detected Claude models you have used

## Information We Do Not Collect

We do not collect, store, or transmit:

- Prompts you write
- Claude's responses
- Uploaded files or their contents
- Passwords or authentication credentials
- Payment or billing information
- Personal identifiers
- Analytics data
- Advertising identifiers
- Telemetry of any kind

## Your Control

You are in full control of the extension's local data at all times. You
can:

- **Export** your local data from the dashboard (JSON or CSV)
- **Clear** cached data from the extension's settings
- **Reset** all extension data, including preferences
- **Remove** all stored data completely by uninstalling the extension

## Remote Code

Every script ships inside the extension package. The extension does not
download or execute any remotely hosted JavaScript, and it contains no
dynamic code execution.

## Data Sharing

We do not sell, rent, transfer, or share user data — because user data
never leaves your device, except for requests made directly to claude.ai
as part of your own authenticated session. We do not use user data for
any purpose unrelated to the extension's single purpose of displaying
your Claude usage, and we do not use or transfer user data to determine
creditworthiness or for lending purposes.

## Affiliation

Claude Usage Dashboard is an independent product of ToolForge Labs. It is
not affiliated with, endorsed by, or sponsored by Anthropic. Usage
figures reflect information Claude itself makes available in your
session; conversation token counts are clearly labeled local estimates.

## Changes to This Policy

If this policy changes in any material way, the updated version will be
published at this address and noted in the extension's changelog.

## Contact

ToolForge Labs

Support is available through the Chrome Web Store support page.
