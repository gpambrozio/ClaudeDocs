# Resumption Pricing

---
title: Resumable Messages pricing
url: https://platform.claude.com/docs/en/build-with-claude/resumption-pricing
description: See how the API bills the requests of a resumed turn, and how to limit what a turn costs.
featureMetadata:
  status: beta
  betaHeader: resumption-2026-10-08
  supportedModels:
    - claude-fable-5-2
    - claude-mythos-5-2
    - claude-fable-5-1
    - claude-mythos-5-1
    - claude-fable-5
    - claude-mythos-5
    - claude-opus-5-6
    - claude-opus-5-5
    - claude-opus-5
    - claude-sonnet-5-6
    - claude-sonnet-5-5
    - claude-sonnet-5
    - claude-haiku-5-5
    - claude-opus-4-8
  supportedPlatforms:
    Claude API: beta
    Amazon Bedrock:
      availability: beta
      note: Not available in AWS GovCloud.
    Amazon Bedrock (bedrock-runtime):
      availability: beta
      note: Through InvokeModel only (not Converse). Not available in AWS GovCloud.
    Claude Platform on AWS: beta
    Claude Models on Google Cloud (Anthropic managed): beta
    Claude Models on Google Cloud (Google managed): beta
    Microsoft Foundry: beta
---

## Rates

With [Resumable Messages](resumption.md), the API bills each request of the turn that it serves, retries included. [Model pricing](../about-claude/pricing.md#model-pricing) lists the rates of each model. For a cloud platform, see [Cloud platform pricing](../about-claude/pricing.md#cloud-platform-pricing).

Resumable Messages are in beta. This is a beta feature, provided under your agreement with Anthropic, such as the [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), and the Beta Services section of the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms).

## How usage is counted

* **Output:** No output counts toward `output_tokens` twice. If another model [starts refused text again](resumption-refusals.md#fallback-blocks), you pay for the output of both models.
* **Input:** On a resuming request, the earlier output that the model sees is billed as input. The incomplete block counts toward `input_tokens`.
* **Prompt caching:** With [prompt caching](prompt-caching.md), complete blocks up to a cache breakpoint count as cache writes or cache reads. A 5-minute cache can expire during a long response, and the resuming request then writes the prompt to the cache again.
* **A growing prompt:** Earlier output can trigger [long context pricing](../about-claude/pricing.md#long-context-pricing) on some models, or leave the last cache write outside the [lookback window](prompt-caching.md#how-automatic-prefix-checking-works) and cause another write.

## Controlling spend

If you resume every pause, add up `usage` and stop at your own limit for the turn. `max_tokens`, `server_timeout_minutes`, and a server tool’s `max_uses` limit only one request. If the SDK [resumes automatically](resumption.md#resume-automatically), set its limit on resuming requests.

## More on Resumable Messages

**Resumable Messages**

Decide whether to use Resumable Messages, and resume a turn.

**Resumable Messages troubleshooting**

Continue a turn that has no token, or fix a request that fails.

## Reference

**Resumable Messages requests and limits**

Fields that can change, token lifetime and size, and stops with no token.

**Resumable Messages responses and streams**

Response fields, stop reasons, and stream events.

**Resumable Messages with other features**

Rules for the SDK, tools, message threads, and the Message Batches API.

**Refusals and fallback with Resumable Messages**

How another model takes over a refused turn.

---

*Copyright © Anthropic. All rights reserved.*
