# Examples

---
title: Refusals and fallback examples
url: https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/examples
description: See refusal handling and fallback in use, with a sample and its result.
---

**Retrying a refused request on another model**

Detect a refusal in your own code, send the request to a second model, and keep the conversation there.

**Streaming a response with server-side fallback**

Show text as it streams, mark the point where another model takes over, and find the model that answered.

**Recovering from a rejected fallback credit retry**

Step down through simpler retries when the API rejects a credit token, without running server tools twice.

**Retrying refused batch requests**

Find the refused requests in a batch’s results and send them to another model in a second batch.

**Classifier fallback and billing for Claude Fable 5**

Detect a refused request and fall back to another model, on the server or in the SDK.

---

*Copyright © Anthropic. All rights reserved.*
