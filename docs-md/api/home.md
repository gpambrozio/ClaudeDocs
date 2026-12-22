# Start building with Claude

---
title: Start building with Claude
url: https://platform.claude.com/docs/en/home
description: Build with Claude models through the Messages API or Claude Managed Agents.
---

# Start building with Claude

Claude Platform gives you programmatic access to the same Claude models used in claude.ai and Claude Code.

Quickstart

Get API key

## Explore Claude models

If you’re unsure which model to use, start with [Claude Opus 5.6](models/opus-5-6/overview.md) for most workloads. Use [Claude Fable 5.2](models/fable-5-2/overview.md) for demanding reasoning and long-horizon agentic work, or when your evals on Claude Opus 5.6 at higher effort still fall short. All current models support text and image input, text output, multilingual capabilities, and tool use. If your organization uses zero data retention, check the [data retention requirements](manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements) before you choose Claude Opus 5.6 or Claude Fable 5.2.

* [Claude Fable 5.2](models/fable-5-2/overview.md) (`claude-fable-5-2`) — Most capable — *For demanding reasoning and long-horizon agentic work* — $8 / input MTok, $40 / output MTok
* [Claude Opus 5.6](models/opus-5-6/overview.md) (`claude-opus-5-6`) — Complex projects — *For long-running agentic coding and knowledge work* — $4 / input MTok, $20 / output MTok
* [Claude Sonnet 5.6](models/sonnet-5-6/overview.md) (`claude-sonnet-5-6`) — Everyday tasks — *The best combination of speed and intelligence* — $2 / input MTok, $10 / output MTok
* [Claude Haiku 5.5](models/haiku-5-5/overview.md) (`claude-haiku-5-5`) — Fastest — *For high-volume, latency-sensitive tasks* — From $0.10 / input MTok, From $0.50 / output MTok

[Compare models](models/overview.md)

## Choose how you build

Run your own agent loop on the [Messages API](build-with-claude/working-with-messages.md), or let [Claude Managed Agents](managed-agents/overview.md) run the loop, tools, and sandbox for you.

|  | Messages API | Claude Managed Agents |
| ----- | ----- | ----- |
| What it is | Direct access to Claude models | A prebuilt agent harness that runs on managed infrastructure |
| Best for | Single-turn responses and low-level control | Complex, long-running agents |
| Agent loop | You write the tool loop | Anthropic runs the tool loop and multiagent orchestration |
| State | You manage the conversation history | Sessions keep history and files for you |
| Sandbox | Bring your own | Linux container [hosted by Anthropic](managed-agents/environments.md), or a [self-hosted sandbox](managed-agents/self-hosted-sandboxes.md) |

[Messages API quickstart](get-started.md), [Managed Agents quickstart](managed-agents/quickstart.md)

## Install an SDK

Anthropic offers [client SDKs](cli-sdks-libraries/overview.md) in many popular languages, with built-in streaming, retries, and error handling.

### Python

* [Python SDK docs](cli-sdks-libraries/sdks/python.md)
* [PyPI](https://pypi.org/project/anthropic/)

```bash
pip install anthropic
```

```python Python
import anthropic

client = anthropic.Anthropic()
message = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude"}],
)
print(message.content)
```

### TypeScript

* [TypeScript SDK docs](cli-sdks-libraries/sdks/typescript.md)
* [npm](https://www.npmjs.com/package/@anthropic-ai/sdk)

```bash
npm install @anthropic-ai/sdk
```

```typescript TypeScript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();
const message = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }]
});
console.log(message.content);
```

### C\#

* [C# SDK docs](cli-sdks-libraries/sdks/csharp.md)
* [NuGet](https://www.nuget.org/packages/Anthropic)

```bash
dotnet add package Anthropic
```

```csharp C#
using Anthropic;
using Anthropic.Models.Messages;

var client = new AnthropicClient();
var message = await client.Messages.Create(new()
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 1024,
    Messages = [new UserMessageParam { Content = "Hello, Claude" }]
});
Console.WriteLine(message);
```

### Go

* [Go SDK docs](cli-sdks-libraries/sdks/go.md)
* [pkg.go.dev](https://pkg.go.dev/github.com/anthropics/anthropic-sdk-go/v2)

```bash
go get github.com/anthropics/anthropic-sdk-go/v2
```

```go Go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/anthropics/anthropic-sdk-go/v2"
)

func main() {
	client := anthropic.NewClient()
	hello := anthropic.NewTextBlock("Hello, Claude")
	params := anthropic.MessageNewParams{
		Model:     anthropic.ModelClaudeOpus5_6,
		MaxTokens: 1024,
		Messages:  []anthropic.MessageParam{anthropic.NewUserMessage(hello)},
	}
	message, err := client.Messages.New(context.TODO(), params)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(message.Content)
}
```

### Java

* [Java SDK docs](cli-sdks-libraries/sdks/java.md)
* [Maven Central](https://central.sonatype.com/artifact/com.anthropic/anthropic-java)

```kotlin
implementation("com.anthropic:anthropic-java:3.26.0")
```

```java Java
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.Model;

static void main() {
    var client = AnthropicOkHttpClient.fromEnv();
    var message = client.messages().create(MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_6)
        .maxTokens(1024)
        .addUserMessage("Hello, Claude")
        .build());
    IO.println(message.content());
}
```

### PHP

* [PHP SDK docs](cli-sdks-libraries/sdks/php.md)
* [Packagist](https://packagist.org/packages/anthropic-ai/sdk)

```bash
composer require "anthropic-ai/sdk" "guzzlehttp/guzzle:^7"
```

```php PHP
<?php

require 'vendor/autoload.php';

use Anthropic\Client;
use Anthropic\Messages\Model;

$client = new Client();
$message = $client->messages->create(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 1024,
    messages: [['role' => 'user', 'content' => 'Hello, Claude']],
);
print_r($message->content);
```

### Ruby

* [Ruby SDK docs](cli-sdks-libraries/sdks/ruby.md)
* [RubyGems](https://rubygems.org/gems/anthropic)

```bash
bundle add anthropic
```

```ruby Ruby
require "anthropic"

client = Anthropic::Client.new
message = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }]
)
puts(message.content)
```

### Rust (beta)

* [Rust SDK docs](cli-sdks-libraries/sdks/rust.md)
* [crates.io](https://crates.io/crates/anthropic)

```bash
cargo add anthropic
cargo add tokio --features macros,rt-multi-thread
```

```rust Rust
use anthropic::{
    Client,
    types::messages::{MessageCreateParams, MessageParam, Model},
};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;
    let params = MessageCreateParams::builder()
        .model(Model::ClaudeOpus5_6)
        .max_tokens(1024)
        .messages([MessageParam::user("Hello, Claude")])
        .build();
    let message = client.messages().create(params).await?;
    println!("{}", message.text());
    Ok(())
}
```

### CLI

* [CLI docs](cli-sdks-libraries/cli/quickstart.md)
* [Releases](https://github.com/anthropics/anthropic-cli/releases)

```bash
curl -fsSL https://platform.claude.com/install/ant.sh | sh
```

```bash CLI
ant messages create \
  --model claude-opus-5-6 \
  --max-tokens 1024 \
  --message '{role: user, content: "Hello, Claude"}'
```

### cURL

* [API reference](api/overview.md)

```bash cURL
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Hello, Claude"}]
  }'
```

## Explore features

Connect Claude to your tools and data, and control how it responds. See the [features overview](build-with-claude/overview.md) for the full list.

Claude asks to call them; your code runs them and returns the result.

Makes Claude’s response follow a JSON schema that you give.

Controls how many tokens Claude spends on a response, trading thoroughness for token efficiency.

Claude can read and analyze images that you send to it.

Connect Claude to remote MCP servers so it can call their tools, without running your own MCP client.

## Use Claude on your cloud

Keep the account and billing you already have.

* [Amazon Bedrock](build-with-claude/claude-in-amazon-bedrock.md): Operated by AWS, inside the AWS security boundary.
* [Claude Platform on AWS](build-with-claude/claude-platform-on-aws.md): Operated by Anthropic and billed through AWS Marketplace.
* [Claude Models on Google Cloud](build-with-claude/claude-models-on-google-cloud/overview.md): Operated by Anthropic or Google and billed through Google Cloud.
* [Microsoft Foundry](build-with-claude/claude-in-microsoft-foundry.md): Azure-native endpoints, billed through the Azure Marketplace.

## Get started

1. **Make your first API call:** Set up your environment, install an SDK, and send your first message to Claude. [Go to the quickstart](get-started.md)
2. **Choose how to authenticate:** Pick a credential by where your code runs. On your own machine, sign in with the CLI. In CI or on a server with an identity provider, use Workload Identity Federation. Use a Developer API key where neither works, such as with a tool that needs a key. [Read the authentication guide](manage-claude/authentication.md)
3. **Understand the Messages API:** Learn the core request and response structure, including multi-turn conversations, system prompts, and stop reasons. [Read the Messages API guide](build-with-claude/working-with-messages.md)
4. **Choose the right model:** Compare Claude models by capability and cost to pick the best fit for your use case. [See the models overview](models/overview.md)
5. **Explore features and tools:** Discover what Claude can do: thinking, web search, file handling, structured outputs, and more. [Browse the features overview](build-with-claude/overview.md)

## What’s new

* December 21, 2026: [Claude Opus 5.6](release-notes/overview.md#claude-opus-5-6) — We’ve launched Claude Opus 5.6 (claude-opus-5-6), built for long-running agentic coding and knowledge work.
* December 21, 2026: [Claude Sonnet 5.6](release-notes/overview.md#claude-sonnet-5-6) — We’ve launched Claude Sonnet 5.6 (claude-sonnet-5-6), built for well-scoped coding, agent, and enterprise workloads.
* December 21, 2026: [Structured outputs on models later than Claude 5.5](release-notes/overview.md#structured-outputs-later-models) — On models later than Claude 5.5, a response with structured outputs or strict tool calls can stop with the new stop reason schema\_enforcement\_failed.
* December 21, 2026: [Claude Academy enrollments in the Admin API](release-notes/overview.md#academy-enrollments) — Claude Enterprise organizations can now use the Admin API to read which members took which Claude Academy courses and who completed them.
* December 21, 2026: [Fast mode for Claude Opus 5.6 on Claude Models on Google Cloud (Anthropic managed)](release-notes/overview.md#fast-mode-claude-opus-5-6-google-cloud-anthropic-managed) — On Claude Models on Google Cloud (Anthropic managed), we’ve launched fast mode for Claude Opus 5.6.

[Release notes](release-notes/overview.md)

## Additional resources

* [Claude Cookbook](https://platform.claude.com/cookbook): Code samples and patterns
* [Starter apps](https://github.com/anthropics/claude-quickstarts): Deployable projects to build on
* [Courses](https://academy.claude.com/courses): Interactive courses to master Claude
* [Claude Code](https://code.claude.com/docs): An agentic coding assistant

## Next steps

* [Quickstart](get-started.md): Make your first API call to Claude.
* [Features overview](build-with-claude/overview.md): Explore Claude’s advanced features and capabilities.
* [API reference](api/overview.md): Look up endpoints, headers, and rate limits.
* [Pricing](about-claude/pricing.md): See prices for models and features.

---

*Copyright © Anthropic. All rights reserved.*
