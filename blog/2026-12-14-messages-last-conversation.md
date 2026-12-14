---
title: Last Conversation Messages
date: 2026-12-14
tags: [docs, yaml]
---

Bots and scenarios can now load only the messages of the last conversation, without older history from the same contact.

<!-- truncate -->

## Added

- **`messages:lastConversation`**: returns the messages since the previous resolve. A scenario on "chat resolved" gets the conversation that was just resolved, for example to summarize it or send it to a CRM. [Messages provider](/docs/YAML/Data%20Injection/Providers#messageslastconversation)
