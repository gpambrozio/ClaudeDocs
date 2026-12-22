# thinking is always on; effort is the control

---
title: Claude Opus 5.6 migration guide
url: https://platform.claude.com/docs/en/models/opus-5-6/migration-guide
description: Switch to Claude Opus 5.6 from Claude Opus 5.5, earlier Opus models, or Claude Sonnet 5 or later with this migration guide. The guidance to enable Claude Opus 5.6 includes the new model ID, thinking block rules, request settings that return errors, and a checklist for each starting model.
---

Let Claude help you migrate your code

Migrate an existing project:

```text
/claude-api migrate this project to claude-opus-5-6
```

Check what would break:

```text
/claude-api list what breaks moving to claude-opus-5-6. Don’t edit code.
```

Explain it:

```text
Read https://platform.claude.com/docs/en/models/opus-5-6/migration-guide and explain what changes moving to Claude Opus 5.6
```

This guide covers migrating [Messages API](../../build-with-claude/working-with-messages.md) code. If you use [Claude Managed Agents](../../managed-agents/overview.md), follow the [steps for moving an agent to a new model](../../managed-agents/migration.md#prepare-for-the-new-model).

If you change only the model ID, requests that work on your current model can return a 400 error on Claude Opus 5.6. For background, read [What’s new in Claude Opus 5.6](whats-new-opus-5-6.md).

Claude Opus 5.6 has the [same prices](../../about-claude/pricing.md#model-pricing) as Claude Opus 5.5, and your settings for thinking and tool choice carry over. Check two things first: the [data retention requirement](migration-guide.md#data-retention), and whether your code [edits earlier turns](migration-guide.md#keep-earlier-turns-unchanged).

Claude Opus 5.6 [costs less per token](../../about-claude/pricing.md#model-pricing) than Claude Opus 5. Among other changes, you can’t disable thinking or force a tool call, and the default effort is lower.

Claude Opus 5.6 [costs less per token](../../about-claude/pricing.md#model-pricing) than Claude Opus 4.8. Among other changes, thinking is always on, you can’t force a tool call, and the default effort is lower.

Claude Opus 5.6 [costs less per token](../../about-claude/pricing.md#model-pricing) than Claude Opus 4.7. Among other changes, thinking is always on, you can’t force a tool call, and the default effort is lower.

Claude Opus 5.6 [costs less per token](../../about-claude/pricing.md#model-pricing) than Claude Opus 4.6, but the same text can take more tokens. Among other changes, thinking is always on, and the model rejects thinking budgets and sampling parameters.

Claude Opus 5.6 [costs less per token](../../about-claude/pricing.md#model-pricing) than Claude Opus 4.5, but the same text can take more tokens. Among other changes, thinking is always on, and the model rejects thinking budgets, sampling parameters, and prefill.

Claude Opus 5.6 [costs less per token](../../about-claude/pricing.md#model-pricing) than Claude Opus 4.1, but the same text can take more tokens. Among other changes, thinking is always on, and the model rejects thinking budgets, sampling parameters, and prefill.

Claude Opus 5.6 has [higher input and output prices](../../about-claude/pricing.md#model-pricing) than Claude Sonnet 5.5. Among other changes, it has a [data retention requirement](migration-guide.md#data-retention) and a lower default effort, and it rejects the `between_tools` thinking type.

Claude Opus 5.6 has [higher input and output prices](../../about-claude/pricing.md#model-pricing) than Claude Sonnet 5. Among other changes, you can’t disable thinking or force a tool call, and the default effort is lower.

Claude Opus 5.6 has [higher input and output prices](../../about-claude/pricing.md#model-pricing) than Claude Sonnet 5.6. Your settings for thinking and tool choice carry over, and both models default to `medium` effort. Check the [data retention requirement](migration-guide.md#data-retention), and [replace any Sonnet model](migration-guide.md#request-requirements) that you name as an advisor or a fallback.

Select your model under **Migrating from** to see its changes and its [migration checklist](migration-guide.md#migration-checklist). For an Opus model before Claude Opus 4.1, select Claude Opus 4.1. For a Sonnet model before Claude Sonnet 5, first follow the Claude Sonnet guide in [Migration guides](../../about-claude/models/migration-guide.md).

## Update the model ID

Replace your model ID, such as `claude-opus-5-5` `claude-opus-5` `claude-opus-4-8` `claude-opus-4-7` `claude-opus-4-6` `claude-opus-4-5` `claude-opus-4-1` `claude-sonnet-5-5` `claude-sonnet-5` `claude-sonnet-5-6`, with the Claude Opus 5.6 ID for your platform:

| Platform | Claude Opus 5.6 |
| ----- | ----- |
| Claude API | `claude-opus-5-6` |
| Amazon Bedrock (`bedrock-runtime`) | `global.anthropic.claude-opus-5-6` |
| Claude Platform on AWS | `claude-opus-5-6` |
| Claude Models on Google Cloud (Anthropic managed) | `claude-opus-5-6` |
| Claude Models on Google Cloud (Google managed) | `claude-opus-5-6` |
| Microsoft Foundry | `claude-opus-5-6` |

`claude-opus-5-6` is a fixed model ID with no date suffix and no separate alias. Some setups need another step:

* **SDK constants:** Update to the [latest version of your SDK](../../cli-sdks-libraries/overview.md#latest-versions) to get the model’s constant. If that’s a new major version, also [migrate to API version `2026-10-21`](../../api/migration-2026-10-21.md).
* **Frameworks and gateways:** If yours adapts requests by model ID, check that your release recognizes this one. Otherwise, it might reject the ID or send settings that Claude Opus 5.6 rejects.
* **Amazon Bedrock endpoints:** The ID in the table is for `bedrock-runtime` (the `InvokeModel` and `Converse` APIs). If you call `bedrock-mantle`, check its [supported models](../../build-with-claude/claude-in-amazon-bedrock.md#supported-models). If Claude Opus 5.6 isn’t listed, call `bedrock-runtime` instead. Before you change endpoints, check [support for the features you use](../../build-with-claude/claude-on-amazon-bedrock-legacy.md#feature-support), such as token counting.
* **Amazon Bedrock regions:** The `global` prefix lets AWS route your requests worldwide. To keep them in one geography, you need that geography’s prefix. Before you switch, [check which prefixes Claude Opus 5.6 takes](../../build-with-claude/claude-on-amazon-bedrock-legacy.md#api-model-ids), because it might not take yours.
* **Microsoft Foundry:** Create a Claude Opus 5.6 deployment, and send its name as the model ID. The model is [hosted only on Anthropic](../../build-with-claude/claude-in-microsoft-foundry.md#hosting-options). If your current deployment is hosted on Azure, the switch changes where your prompts are processed.

* **Claude Models on Google Cloud (Google managed):** Regional endpoints don’t serve Claude Opus 5.6, so use a [global or multi-region endpoint](../../build-with-claude/claude-models-on-google-cloud/google-managed.md#global-multi-region-and-regional-endpoints).

## Request requirements

Whichever model you start from, a request that breaks one of these rules can return a 400 error:

* **Data retention:** Meet the model’s [data retention requirement](migration-guide.md#data-retention).
* **Thinking:** Omit `thinking` (csharp, go: `Thinking`) or set its type to `"adaptive"`. Either way, [adaptive thinking](../../build-with-claude/thinking.md) is on. For less thinking, [lower the effort level](migration-guide.md#thinking-cant-be-disabled).
* **History:** When you send thinking blocks back, [keep earlier turns unchanged](migration-guide.md#keep-earlier-turns-unchanged).
* **Tool choice:** Use the `tool_choice` (java, php: `toolChoice`; csharp, go: `ToolChoice`) type `auto` (the default) or `none`. To get a tool call, [ask for it in the prompt](migration-guide.md#forced-tool-use).
* **Sampling parameters:** Omit [`temperature`, `top_p`, and `top_k`](../../build-with-claude/thinking/reference/configuration.md#sampling-parameters).
* **Prefill:** Don’t end `messages` (csharp, go: `Messages`) with a prefilled assistant turn.
* **Computer use:** Declare the `computer_toolset_20260801` toolset, not an earlier tool version. The toolset also [changes your agent loop](migration-guide.md#computer-use-toolset).
* **Advisor tool (beta):** Use a [supported advisor](../../agents-and-tools/tool-use/advisor-tool.md#model-compatibility). The API rejects Sonnet models, Haiku models, and Opus models before Claude Opus 5. Every supported advisor [returns its advice encrypted](../../agents-and-tools/tool-use/advisor-tool.md#result-variants), so update any code that reads the advice text.
* **Fallback models (beta):** In a `fallbacks` (csharp, go: `Fallbacks`) list, name only [permitted fallback models](migration-guide.md#fallback-models).

The following request meets these rules. Its [effort level](../../build-with-claude/effort.md#recommended-effort-levels) controls how much the model thinks: `low`, `medium` (the default), `high`, `xhigh`, or `max`.

This request sends the access token from your [CLI sign-in](../../manage-claude/authentication.md#sign-in-with-the-cli). A workload, such as a CI job, uses a token from [Workload Identity Federation](../../manage-claude/workload-identity-federation.md#authenticate-from-your-workload) instead. If you have a Developer API key, [send the key in place of the token](../../manage-claude/api-keys.md#run-the-docs-samples-with-a-key).

```bash cURL
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 4096,
    "messages": [{
      "role": "user",
      "content": "Analyze the trade-offs between microservices and monolithic architectures"
    }],
    "output_config": {
      "effort": "medium"
    }
  }'
```

```bash CLI
ant messages create \
  --model claude-opus-5-6 \
  --max-tokens 4096 \
  --output-config '{effort: medium}' \
  --message '{role: user, content: "Analyze the trade-offs between microservices and monolithic architectures"}'
```

```python Python
client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=4096,
    messages=[
        {
            "role": "user",
            "content": "Analyze the trade-offs between microservices and monolithic architectures",
        }
    ],
    output_config={"effort": "medium"},
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

```typescript TypeScript
const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 4096,
  messages: [
    {
      role: "user",
      content: "Analyze the trade-offs between microservices and monolithic architectures"
    }
  ],
  output_config: {
    effort: "medium"
  }
});

const textBlock = response.content.find((block) => block.type === "text");
console.log(textBlock?.text);
```

```csharp C#
AnthropicClient client = new();

var parameters = new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 4096,
    Messages = [
        new UserMessageParam
        {
            Content = "Analyze the trade-offs between microservices and monolithic architectures"
        }
    ],
    OutputConfig = new OutputConfig
    {
        Effort = Effort.Medium
    }
};

var message = await client.Messages.Create(parameters);
foreach (var block in message.Content)
{
    if (block.TryPickText(out var textBlock))
    {
        Console.WriteLine(textBlock.Text);
    }
}
```

```go Go
client := anthropic.NewClient()

response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_6,
	MaxTokens: 4096,
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("Analyze the trade-offs between microservices and monolithic architectures")),
	},
	OutputConfig: anthropic.OutputConfigParam{
		Effort: anthropic.OutputConfigEffortMedium,
	},
})
if err != nil {
	log.Fatal(err)
}
for _, block := range response.Content {
	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
		fmt.Println(textBlock.Text)
	}
}
```

```java Java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5_6)
    .maxTokens(4096L)
    .addUserMessage("Analyze the trade-offs between microservices and monolithic architectures")
    .outputConfig(OutputConfig.builder()
        .effort(OutputConfig.Effort.MEDIUM)
        .build())
    .build();

Message response = client.messages().create(params);
response.content().stream()
    .flatMap(block -> block.text().stream())
    .forEach(textBlock -> IO.println(textBlock.text()));
```

```php PHP
$client = new Client();

$message = $client->messages->create(
    maxTokens: 4096,
    messages: [
        ['role' => 'user', 'content' => 'Analyze the trade-offs between microservices and monolithic architectures']
    ],
    model: Model::CLAUDE_OPUS_5_6,
    outputConfig: ['effort' => 'medium'],
);

foreach ($message->content as $block) {
    if ($block instanceof \Anthropic\Messages\TextBlock) {
        echo $block->text, PHP_EOL;
    }
}
```

```ruby Ruby
client = Anthropic::Client.new

message = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 4096,
  messages: [
    { role: "user", content: "Analyze the trade-offs between microservices and monolithic architectures" }
  ],
  output_config: {
    effort: "medium"
  }
)

message.content.each do |block|
  puts block.text if block.is_a?(Anthropic::Models::TextBlock)
end
```

```rust Rust
let client = Client::from_env()?;

let question = MessageParam::user(
    "Analyze the trade-offs between microservices and monolithic architectures",
);
let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5_6)
    .max_tokens(4096)
    .messages([question])
    .output_config(OutputConfig::new().effort(EffortLevel::Medium))
    .build();
let response = client.messages().create(params).await?;

println!("{}", response.text());
```

Read the response by block type, because `thinking` blocks can come first. This page’s examples set low output limits, so [revisit the limit](migration-guide.md#recommended-changes-from-claude-opus-5-5) when you copy one.

## Breaking changes

These changes can make a request fail or break the code that handles its response.

### 30-day data retention is required, except for eligible organizations

Claude Opus 5.6 [requires 30-day data retention](whats-new-opus-5-6.md#data-retention) unless your organization is eligible to use it with zero data retention (ZDR). It’s a [Covered Model](../../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements), and your current model isn’t.

On the Claude API, a request that doesn’t meet the requirement returns a 400 error. What you do depends on your organization’s arrangement:

* **Standard data retention:** Nothing changes.
* **[Enterprise Frontier Safeguards ZDR](../../manage-claude/enterprise-frontier-safeguards/overview.md):** You can use Claude Opus 5.6 under this arrangement.
* **[Legacy ZDR](../../manage-claude/api-and-data-retention.md#zero-data-retention-zdr-scope):** This is any other ZDR arrangement. Before you move traffic, [check whether you can use the model under Legacy ZDR](../../manage-claude/api-and-data-retention.md#legacy-zdr-eligibility). Not every organization can, and some need approval or must accept terms first.

If your Legacy ZDR arrangement doesn’t cover Claude Opus 5.6, [enable 30-day retention for a workspace](../../manage-claude/api-and-data-retention.md#enable-30-day-retention-for-a-workspace) and call the model from there. The setting applies to the whole workspace, so keep any workload that needs Legacy ZDR in another workspace, on a model that doesn’t require retention.

The requirement also applies on cloud platforms, where you [might need to turn on data retention](../../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements). On Amazon Bedrock, retention that your account already turned on for another model can also apply to this one. Before you switch, read about [data retention on Amazon Bedrock](../../build-with-claude/claude-on-amazon-bedrock-legacy.md#data-retention), including who can use the model in AWS GovCloud (US).

On Claude Models on Google Cloud (Google managed), requests return a 403 error until you [turn on data sharing](../../build-with-claude/claude-models-on-google-cloud/google-managed.md#data-sharing). Projects approved to use the model with ZDR are exempt.

### Thinking can’t be disabled

A request with `thinking: {"type": "disabled"}` returns a 400 error:

```text wrap
"thinking.type.disabled" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```

Change the type to `"adaptive"` or omit `thinking` (csharp, go: `Thinking`). Where you disabled thinking to save tokens, use a lower [effort](../../build-with-claude/effort.md) level.

Before, on a model such as Claude Opus 5:

```bash cURL
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5",
    "max_tokens": 16000,
    "thinking": {"type": "disabled"},
    "messages": [{"role": "user", "content": "..."}]
  }'
```

```bash CLI
ant messages create \
  --model claude-opus-5 \
  --max-tokens 16000 \
  --thinking '{type: disabled}' \
  --message '{role: user, content: "..."}'
```

```python Python
client.messages.create(
    model="claude-opus-5",
    max_tokens=16000,
    thinking={"type": "disabled"},
    messages=[{"role": "user", "content": "..."}],
)
```

```typescript TypeScript
await client.messages.create({
  model: "claude-opus-5",
  max_tokens: 16000,
  thinking: { type: "disabled" },
  messages: [{ role: "user", content: "..." }]
});
```

```csharp C#
await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeOpus5,
    MaxTokens = 16000,
    Thinking = new ThinkingConfigDisabled(),
    Messages = [new UserMessageParam { Content = "..." }],
});
```

```go Go
client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeOpus5,
	MaxTokens: 16000,
	Thinking: anthropic.ThinkingConfigParamUnion{
		OfDisabled: &anthropic.ThinkingConfigDisabledParam{},
	},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
	},
})
```

```java Java
MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5)
    .maxTokens(16000L)
    .thinking(ThinkingConfigDisabled.builder().build())
    .addUserMessage("...")
    .build();

client.messages().create(params);
```

```php PHP
$client->messages->create(
    model: Model::CLAUDE_OPUS_5,
    maxTokens: 16000,
    thinking: ThinkingConfigDisabled::with(),
    messages: [['role' => 'user', 'content' => '...']],
);
```

```ruby Ruby
client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5,
  max_tokens: 16000,
  thinking: Anthropic::ThinkingConfigDisabled.new,
  messages: [{ role: "user", content: "..." }]
)
```

```rust Rust
let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5)
    .max_tokens(16_000)
    .thinking(ThinkingConfigParam::disabled())
    .messages([MessageParam::user("...")])
    .build();
client.messages().create(params).await?;
```

After, on Claude Opus 5.6:

```bash cURL
# thinking is always on; effort is the control
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 16000,
    "output_config": {"effort": "low"},
    "messages": [{"role": "user", "content": "..."}]
  }'
```

```bash CLI
# thinking is always on; effort is the control
ant messages create \
  --model claude-opus-5-6 \
  --max-tokens 16000 \
  --output-config '{effort: low}' \
  --message '{role: user, content: "..."}'
```

```python Python
client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    output_config={"effort": "low"},  # thinking is always on; effort is the control
    messages=[{"role": "user", "content": "..."}],
)
```

```typescript TypeScript
await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  output_config: { effort: "low" }, // thinking is always on; effort is the control
  messages: [{ role: "user", content: "..." }]
});
```

```csharp C#
await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 16000,
    OutputConfig = new() { Effort = Effort.Low }, // thinking is always on; effort is the control
    Messages = [new UserMessageParam { Content = "..." }],
});
```

```go Go
client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_6,
	MaxTokens: 16000,
	OutputConfig: anthropic.OutputConfigParam{
		Effort: anthropic.OutputConfigEffortLow, // thinking is always on; effort is the control
	},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
	},
})
```

```java Java
MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5_6)
    .maxTokens(16000L)
    // thinking is always on; effort is the control
    .outputConfig(OutputConfig.builder()
        .effort(OutputConfig.Effort.LOW)
        .build())
    .addUserMessage("...")
    .build();

client.messages().create(params);
```

```php PHP
$client->messages->create(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 16000,
    // thinking is always on; effort is the control
    outputConfig: OutputConfig::with(effort: Effort::LOW),
    messages: [['role' => 'user', 'content' => '...']],
);
```

```ruby Ruby
client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 16000,
  # thinking is always on; effort is the control
  output_config: { effort: Anthropic::OutputConfig::Effort::LOW },
  messages: [{ role: "user", content: "..." }]
)
```

```rust Rust
let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5_6)
    .max_tokens(16_000)
    // thinking is always on; effort is the control
    .output_config(OutputConfig::new().effort(EffortLevel::Low))
    .messages([MessageParam::user("...")])
    .build();
client.messages().create(params).await?;
```

### The `between_tools` thinking type returns an error

A request with `thinking: {"type": "between_tools"}`, which turns off up-front thinking on Claude Sonnet 5.5, returns a 400 error. Change the type to `"adaptive"` or omit `thinking` (csharp, go: `Thinking`). Use a lower [effort](../../build-with-claude/effort.md) level where you want less thinking, and raise `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) to leave room for it.

Before, on Claude Sonnet 5.5:

```json
{
  "model": "claude-sonnet-5-5",
  "max_tokens": 4096,
  "thinking": { "type": "between_tools" },
  "messages": [{ "role": "user", "content": "..." }]
}
```

After, on Claude Opus 5.6:

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 16000,
  "output_config": { "effort": "low" },
  "messages": [{ "role": "user", "content": "..." }]
}
```

### Thinking budgets return an error

A request with `thinking: {"type": "enabled", "budget_tokens": N}` returns a 400 error:

```text wrap
"thinking.type.enabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```

Change the type to `"adaptive"`, and replace the budget with one of the [effort levels](../../build-with-claude/effort.md#effort-levels). Start at `medium`, and test several levels on your own tasks rather than translating a `budget_tokens` (java, php: `budgetTokens`; csharp, go: `BudgetTokens`) value.

Before, on a model such as Claude Opus 4.6:

```bash cURL
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-4-6",
    "max_tokens": 16000,
    "thinking": {
      "type": "enabled",
      "budget_tokens": 10000
    },
    "messages": [
      {
        "role": "user",
        "content": "..."
      }
    ]
  }'
```

```bash CLI
ant messages create \
  --model claude-opus-4-6 \
  --max-tokens 16000 \
  --thinking '{type: enabled, budget_tokens: 10000}' \
  --message '{role: user, content: "..."}'
```

```python Python
client.messages.create(
    model="claude-opus-4-6",
    max_tokens=16000,
    thinking={"type": "enabled", "budget_tokens": 10000},
    messages=[{"role": "user", "content": "..."}],
)
```

```typescript TypeScript
await client.messages.create({
  model: "claude-opus-4-6",
  max_tokens: 16000,
  thinking: { type: "enabled", budget_tokens: 10000 },
  messages: [{ role: "user", content: "..." }]
});
```

```csharp C#
AnthropicClient client = new();

var parameters = new MessageCreateParams
{
    Model = Model.ClaudeOpus4_6,
    MaxTokens = 16000,
    Thinking = new ThinkingConfigEnabled(budgetTokens: 10000),
    Messages = [new UserMessageParam { Content = "..." }]
};

var response = await client.Messages.Create(parameters);
Console.WriteLine(response);
```

```go Go
client := anthropic.NewClient()

response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeOpus4_6,
	MaxTokens: 16000,
	Thinking:  anthropic.ThinkingConfigParamOfEnabled(10000),
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
	},
})
if err != nil {
	log.Fatal(err)
}
fmt.Println(response)
```

```java Java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_4_6)
    .maxTokens(16000L)
    .enabledThinking(10000L)
    .addUserMessage("...")
    .build();

Message response = client.messages().create(params);
IO.println(response);
```

```php PHP
$client = new Client();

$message = $client->messages->create(
    maxTokens: 16000,
    messages: [['role' => 'user', 'content' => '...']],
    model: Model::CLAUDE_OPUS_4_6,
    thinking: ['type' => 'enabled', 'budgetTokens' => 10000],
);
```

```ruby Ruby
client = Anthropic::Client.new

message = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_4_6,
  max_tokens: 16000,
  thinking: {
    type: "enabled",
    budget_tokens: 10000
  },
  messages: [
    { role: "user", content: "..." }
  ]
)
```

```rust Rust
let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus4_6)
    .max_tokens(16_000)
    .thinking(ThinkingConfigParam::enabled(10_000))
    .messages([MessageParam::user("...")])
    .build();
client.messages().create(params).await?;
```

After, on Claude Opus 5.6:

```bash cURL
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 16000,
    "thinking": {
      "type": "adaptive"
    },
    "output_config": {
      "effort": "medium"
    },
    "messages": [
      {
        "role": "user",
        "content": "..."
      }
    ]
  }'
```

```bash CLI
ant messages create \
  --model claude-opus-5-6 \
  --max-tokens 16000 \
  --thinking '{type: adaptive}' \
  --output-config '{effort: medium}' \
  --message '{role: user, content: "..."}'
```

```python Python
client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    thinking={"type": "adaptive"},
    output_config={"effort": "medium"},  # or "max", "xhigh", "high", "low"
    messages=[{"role": "user", "content": "..."}],
)
```

```typescript TypeScript
await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  thinking: { type: "adaptive" },
  output_config: { effort: "medium" }, // or "max", "xhigh", "high", "low"
  messages: [{ role: "user", content: "..." }]
});
```

```csharp C#
AnthropicClient client = new();

var parameters = new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 16000,
    Thinking = new ThinkingConfigAdaptive(),
    OutputConfig = new OutputConfig { Effort = Effort.Medium }, // or Max, Xhigh, High, Low
    Messages = [new UserMessageParam { Content = "..." }]
};

var response = await client.Messages.Create(parameters);
Console.WriteLine(response);
```

```go Go
client := anthropic.NewClient()

response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_6,
	MaxTokens: 16000,
	Thinking: anthropic.ThinkingConfigParamUnion{
		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
	},
	OutputConfig: anthropic.OutputConfigParam{
		Effort: anthropic.OutputConfigEffortMedium, // or Max, Xhigh, High, Low
	},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
	},
})
if err != nil {
	log.Fatal(err)
}
fmt.Println(response)
```

```java Java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5_6)
    .maxTokens(16000L)
    .thinking(ThinkingConfigAdaptive.builder().build())
    .outputConfig(OutputConfig.builder()
        .effort(OutputConfig.Effort.MEDIUM) // or MAX, XHIGH, HIGH, LOW
        .build())
    .addUserMessage("...")
    .build();

Message response = client.messages().create(params);
IO.println(response);
```

```php PHP
$client = new Client();

$message = $client->messages->create(
    maxTokens: 16000,
    messages: [['role' => 'user', 'content' => '...']],
    model: Model::CLAUDE_OPUS_5_6,
    thinking: ['type' => 'adaptive'],
    outputConfig: ['effort' => 'medium'], // or 'max', 'xhigh', 'high', 'low'
);
```

```ruby Ruby
client = Anthropic::Client.new

message = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 16000,
  thinking: {
    type: "adaptive"
  },
  output_config: {
    effort: "medium" # or "max", "xhigh", "high", "low"
  },
  messages: [
    { role: "user", content: "..." }
  ]
)
```

```rust Rust
let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5_6)
    .max_tokens(16_000)
    .thinking(ThinkingConfigParam::adaptive())
    .output_config(OutputConfig::new().effort(EffortLevel::Medium)) // or Max, XHigh, High, Low
    .messages([MessageParam::user("...")])
    .build();
client.messages().create(params).await?;
```

### Responses can start with thinking blocks

Thinking is on for every Claude Opus 5.6 request, so any response can start with `thinking` blocks. On your current model, thinking is off unless you ask for it. Make these changes if you haven’t already:

* **Read blocks by type:** Select content blocks by their `type`, not their position. Code such as `content[0].text` breaks, and so does a stream handler that treats the first block as text.
* **Send thinking blocks back unchanged:** When you return tool results, [echo the assistant message as you received it](../../build-with-claude/thinking/reference/blocks.md#send-thinking-blocks-back), including empty blocks. Edited, reordered, or partly dropped thinking blocks return a 400 error.
* **Budget for thinking tokens:** They count toward `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) and are [billed as output tokens](../../build-with-claude/thinking/pricing.md), even when their text isn’t returned. To spend fewer, lower the effort level.
* **Update prompts that stand in for thinking:** A prompt that asks for written-out reasoning, such as a `<thinking>` section, [can be refused](../../build-with-claude/refusals-and-fallback/reference/categories.md#reasoning-extraction). Review any [prompts written for thinking disabled](../../build-with-claude/prompt-engineering/prompting-claude-opus-5-5.md#prompts-written-for-thinking-disabled).

#### Show thinking text or progress updates

By default, `thinking` blocks are empty. That hides the model’s reasoning and its [progress updates](../../build-with-claude/thinking/progress-updates.md): any text between tool calls that’s longer than a sentence or two. Shorter text stays in `text` blocks.

Your current model returns all text between tool calls in `text` blocks. With `between_tools`, Claude Sonnet 5.5 returns a summary in each progress update. With thinking on, it also summarizes its reasoning by default. After you switch, your interface might stop showing this content, with no error. To [get summaries](../../build-with-claude/thinking/reference/configuration.md#display-values), set the `display` (ruby: `display_`; csharp, go: `Display`) field of `thinking` (csharp, go: `Thinking`) to one of these values:

* **`"updates"` (beta):** Returns a summary of each progress update and keeps reasoning hidden. It needs the `thinking-display-updates-2026-08-18` beta header.
* **`"summarized"`:** Returns summaries of the progress updates and the reasoning, mixed together.

The following example asks for both kinds of summary:

In the request body, set `thinking` to `{"type": "adaptive", "display": "summarized"}`.

In the request body, set `thinking` to `{"type": "adaptive", "display": "summarized"}`.

```python Python
thinking = {
    "type": "adaptive",
    "display": "summarized",
}
```

```typescript TypeScript
const thinking = {
  type: "adaptive",
  display: "summarized"
};
```

```csharp C#
var thinking = new ThinkingConfigAdaptive { Display = Display.Summarized };
```

```go Go
thinking := anthropic.ThinkingConfigParamUnion{
	OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{
		Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
	},
}
```

```java Java
ThinkingConfigAdaptive thinking = ThinkingConfigAdaptive.builder()
    .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
    .build();
```

```php PHP
$thinking = ['type' => 'adaptive', 'display' => 'summarized'];
```

```ruby Ruby
thinking = {
  type: "adaptive",
  display: "summarized"
}
```

```rust Rust
let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);
```

Render each `text` block and each non-empty `thinking` block in order. Use the summaries only for display, because they aren’t the model’s original wording. You can also [prompt for progress updates](../../build-with-claude/prompt-engineering/prompting-claude-opus-5-6.md#user-facing-progress-updates).

### Editing earlier turns returns an error by default

On Claude Opus 5.6, [conversations need to be append-only](whats-new-opus-5-6.md#editing-earlier-turns). When you send a thinking block back, the API checks that the `system` (ruby: `system_`; csharp, go: `System`) prompt, `tools` (csharp, go: `Tools`), and messages before it haven’t changed. By default, a request that fails this [prefix check](../../build-with-claude/preserved-thinking/prefix-checks.md#prefix-check) returns a [“bound to a different conversation” 400 error](../../api/errors.md#thinking-block-conversation-mismatch). On your current model, the same request [might return no error](../../build-with-claude/preserved-thinking/prefix-checks.md#possible-400-error). The check doesn’t run on your current model. Your current model has the same rule. Keep earlier turns unchanged when a conversation switches models, too.

If a product such as the Claude Agent SDK manages your history, find out [whether the check affects you](../../build-with-claude/preserved-thinking/prefix-checks.md#who-is-affected).

To prepare your code:

1. **Find the edits.** Compare your code with the [table of common edits](../../build-with-claude/preserved-thinking/prefix-checks.md#what-to-check).

2. **Replace each edit.** Use its [append-only pattern](../../build-with-claude/preserved-thinking/change-tools-or-instructions.md). These two common patterns also keep your [prompt cache](../../build-with-claude/prompt-caching.md) hits:

   * **Instructions:** On a [supported platform](../../build-with-claude/mid-conversation-system-messages.md#feature-availability), append a [`role: "system"` message](../../build-with-claude/mid-conversation-system-messages.md). Your current model doesn’t support these messages, so make this change when you switch.
   * **Tools (beta):** Add or remove tools in a system message, and send the [beta header for your platform](../../build-with-claude/mid-conversation-system-messages.md#mid-conversation-tool-changes).

3. **Send every thinking block back in its original position.** Include empty blocks and [progress updates](../../build-with-claude/thinking/progress-updates.md), the `thinking` blocks that hold text between tool calls.

4. **Pin MCP tool lists (beta).** If you use the MCP connector without a [pinned list](../../agents-and-tools/mcp-connector.md#pin-mcp-tool-list), a change to a server’s tools can fail the check.

5. **Test for edits you missed.** Run the [prefix check test](../../build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation.md#how-to-tell-whether-your-integration-is-impacted) on Claude Opus 5.6. You can start on Claude Opus 5.5, but that run doesn’t cover progress updates or MCP tool lists.

A [Message Batches item](../../build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation.md#batches) that fails the check gets no error by default, and the API can drop the failing blocks instead.

#### If you can’t avoid an edit

A running conversation might already have an edit or need one that this guide asks for, such as a changed tool definition. The check also covers thinking blocks from before the switch. An edit can fail the check only if the conversation already has blocks from a [model with preserved thinking](../../build-with-claude/preserved-thinking/prefix-checks.md#outcomes), such as Claude Opus 5.6. If the check would fail, either finish the conversation on your current model without this guide’s changes, or have the API drop the failing blocks.

To drop them, change each of the conversation’s remaining requests. Send the header `anthropic-beta: thinking-binding-controls-2026-08-01`, and add `block_binding` to the `thinking` field, next to any `display` setting:

```json
{
  "thinking": {
    "type": "adaptive",
    "block_binding": { "prefix_mismatch_behavior": "drop_block" }
  }
}
```

The request then succeeds without the reasoning in those blocks. Treat `"drop_block"` as a stopgap, because [dropping blocks can raise output tokens](../../build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation.md#drop-block-cost).

### Forced tool use is not supported

The `tool_choice` (java, php: `toolChoice`; csharp, go: `ToolChoice`) types `any` and `tool` return a 400 error, including on the token counting endpoint:

```text wrap
tool_choice: type "tool" and "any" are not supported for this model.
```

Use `auto` with [strict tool use](../../agents-and-tools/tool-use/strict-tool-use.md) or [structured outputs](../../build-with-claude/structured-outputs.md), and say in the prompt when the tool applies. The model might not call the tool, so handle a response that has no `tool_use` block.

Before, on a model such as Claude Opus 5:

```bash cURL
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5",
    "max_tokens": 1024,
    "tools": [{
      "name": "get_weather",
      "description": "Get the current weather in a given location",
      "input_schema": {
        "type": "object",
        "properties": {
          "location": {
            "type": "string",
            "description": "The city and state, e.g. San Francisco, CA"
          }
        },
        "required": ["location"],
        "additionalProperties": false
      }
    }],
    "tool_choice": {"type": "tool", "name": "get_weather"},
    "messages": [{"role": "user", "content": "What is the weather in Paris?"}]
  }'
```

```bash CLI
ant messages create <<'YAML'
model: claude-opus-5
max_tokens: 1024
tools:
  - name: get_weather
    description: Get the current weather in a given location
    input_schema:
      type: object
      properties:
        location:
          type: string
          description: The city and state, e.g. San Francisco, CA
      required: [location]
      additionalProperties: false
tool_choice:
  type: tool
  name: get_weather
messages:
  - role: user
    content: What is the weather in Paris?
YAML
```

```python Python
client.messages.create(
    model="claude-opus-5",
    max_tokens=1024,
    tools=tools,
    tool_choice={"type": "tool", "name": "get_weather"},
    messages=[{"role": "user", "content": "What is the weather in Paris?"}],
)
```

```typescript TypeScript
await client.messages.create({
  model: "claude-opus-5",
  max_tokens: 1024,
  tools,
  tool_choice: { type: "tool", name: "get_weather" },
  messages: [{ role: "user", content: "What is the weather in Paris?" }]
});
```

```csharp C#
await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeOpus5,
    MaxTokens = 1024,
    Tools = [.. tools],
    ToolChoice = new ToolChoiceTool { Name = "get_weather" },
    Messages = [new UserMessageParam { Content = "What is the weather in Paris?" }],
});
```

```go Go
client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:      anthropic.ModelClaudeOpus5,
	MaxTokens:  1024,
	Tools:      tools,
	ToolChoice: anthropic.ToolChoiceParamOfTool("get_weather"),
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("What is the weather in Paris?")),
	},
})
```

```java Java
MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5)
    .maxTokens(1024L)
    .tools(tools)
    .toolChoice(ToolChoiceTool.of("get_weather"))
    .addUserMessage("What is the weather in Paris?")
    .build();

client.messages().create(params);
```

```php PHP
$client->messages->create(
    model: Model::CLAUDE_OPUS_5,
    maxTokens: 1024,
    tools: $tools,
    toolChoice: ToolChoiceTool::with(name: 'get_weather'),
    messages: [['role' => 'user', 'content' => 'What is the weather in Paris?']],
);
```

```ruby Ruby
client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5,
  max_tokens: 1024,
  tools: tools,
  tool_choice: Anthropic::ToolChoiceTool.new(name: "get_weather"),
  messages: [{ role: "user", content: "What is the weather in Paris?" }]
)
```

```rust Rust
let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5)
    .max_tokens(1024)
    .tools(tools)
    .tool_choice(ToolChoice::tool("get_weather"))
    .messages([MessageParam::user("What is the weather in Paris?")])
    .build();
client.messages().create(params).await?;
```

After, on Claude Opus 5.6:

```bash cURL
# turn on strict tool use
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "tools": [{
      "name": "get_weather",
      "description": "Get the current weather in a given location",
      "input_schema": {
        "type": "object",
        "properties": {
          "location": {
            "type": "string",
            "description": "The city and state, e.g. San Francisco, CA"
          }
        },
        "required": ["location"],
        "additionalProperties": false
      },
      "strict": true
    }],
    "tool_choice": {"type": "auto"},
    "messages": [{
      "role": "user",
      "content": "What is the weather in Paris? Use the get_weather tool."
    }]
  }'
```

```bash CLI
ant messages create <<'YAML'
model: claude-opus-5-6
max_tokens: 1024
tools:
  - name: get_weather
    description: Get the current weather in a given location
    input_schema:
      type: object
      properties:
        location:
          type: string
          description: The city and state, e.g. San Francisco, CA
      required: [location]
      additionalProperties: false
    # turn on strict tool use
    strict: true
tool_choice:
  type: auto
messages:
  - role: user
    content: What is the weather in Paris? Use the get_weather tool.
YAML
```

```python Python
client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    # turn on strict tool use
    tools=[{**tool, "strict": True} for tool in tools],
    tool_choice={"type": "auto"},
    messages=[
        {
            "role": "user",
            "content": "What is the weather in Paris? Use the get_weather tool.",
        }
    ],
)
```

```typescript TypeScript
await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  // turn on strict tool use
  tools: tools.map((tool) => ({ ...tool, strict: true })),
  tool_choice: { type: "auto" },
  messages: [
    {
      role: "user",
      content: "What is the weather in Paris? Use the get_weather tool."
    }
  ]
});
```

```csharp C#
await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 1024,
    // turn on strict tool use
    Tools = [.. tools.Select(tool => tool with { Strict = true })],
    ToolChoice = new ToolChoiceAuto(),
    Messages =
    [
        new UserMessageParam { Content = "What is the weather in Paris? Use the get_weather tool." },
    ],
});
```

```go Go
// turn on strict tool use
var strictTools []anthropic.ToolUnionParam
for _, tool := range tools {
	strictTool := *tool.OfTool
	strictTool.Strict = anthropic.Bool(true)
	strictTools = append(strictTools, anthropic.ToolUnionParam{OfTool: &strictTool})
}
client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:      anthropic.ModelClaudeOpus5_6,
	MaxTokens:  1024,
	Tools:      strictTools,
	ToolChoice: anthropic.ToolChoiceUnionParam{OfAuto: &anthropic.ToolChoiceAutoParam{}},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(
			anthropic.NewTextBlock("What is the weather in Paris? Use the get_weather tool."),
		),
	},
})
```

```java Java
MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5_6)
    .maxTokens(1024L)
    // turn on strict tool use
    .tools(tools.stream()
        .map(tool -> tool.tool()
            .map(customTool -> customTool.toBuilder()
                .strict(true)
                .build())
            .map(ToolUnion::ofTool)
            .orElse(tool))
        .toList())
    .toolChoice(ToolChoiceAuto.builder().build())
    .addUserMessage("What is the weather in Paris? Use the get_weather tool.")
    .build();

client.messages().create(params);
```

```php PHP
$client->messages->create(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 1024,
    // turn on strict tool use
    tools: array_map(fn (Tool $tool) => $tool->withStrict(true), $tools),
    toolChoice: ToolChoiceAuto::with(),
    messages: [
        [
            'role' => 'user',
            'content' => 'What is the weather in Paris? Use the get_weather tool.',
        ],
    ],
);
```

```ruby Ruby
client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  # turn on strict tool use
  tools: tools.map { |tool| tool.merge(strict: true) },
  tool_choice: Anthropic::ToolChoiceAuto.new,
  messages: [
    { role: "user", content: "What is the weather in Paris? Use the get_weather tool." }
  ]
)
```

```rust Rust
let question = MessageParam::user("What is the weather in Paris? Use the get_weather tool.");
let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5_6)
    .max_tokens(1024)
    // turn on strict tool use
    .tools(tools.map(|tool| tool.strict(true)))
    .tool_choice(ToolChoice::auto())
    .messages([question])
    .build();
client.messages().create(params).await?;
```

This example makes every tool strict. In your code, add `strict: true` only to custom tools whose `input_schema` (java, php: `inputSchema`; csharp, go: `InputSchema`) fits the [JSON Schema limitations](../../build-with-claude/structured-outputs/schema-rules.md#json-schema-limitations). For example, every object must set `additionalProperties: false`. With strict tools, also [handle output that fails your schema](migration-guide.md#schema-checks) and [remove nonstandard schema keywords](migration-guide.md#schema-keywords).

### Sampling parameters return an error

Sending `temperature`, `top_p`, or `top_k` [can return a 400 error](../../build-with-claude/thinking/reference/configuration.md#sampling-parameters), even at the default value. Omit them, and use prompting to guide the model’s behavior.

### Prefill returns an error

A request that ends with a prefilled assistant turn returns a 400 error. Use [structured outputs](../../build-with-claude/structured-outputs.md) or system prompt instructions instead.

### Structured outputs can stop without matching your schema

With [structured outputs](../../build-with-claude/structured-outputs.md) or [strict tool use](../../agents-and-tools/tool-use/strict-tool-use.md), Claude Opus 5.6 can [fail to match your schema](whats-new-opus-5-6.md#schema-checks). The response then ends with its output missing or unfinished.

Move to the [latest version of your SDK](../../cli-sdks-libraries/overview.md#latest-versions), and update the code that reads responses:

* **Check the stop reason first:** Use a JSON output only at `end_turn`, and run tool calls only at `tool_use`.
* **Handle `schema_enforcement_failed`:** This stop reason comes with a 200 status. Discard the [invalid output](../../build-with-claude/structured-outputs/output-that-never-matches.md), and retry a limited number of times. Amazon Bedrock instead reports the failure as a 400 error, or as an `error` event if you stream the response.
* **Read a JSON output from the last `text` block:** An earlier block can hold unfinished JSON.
* **Read values by key:** Optional fields, and all fields of a strict tool’s input, can come in any order.
* **Catch parse errors:** In Python and TypeScript, `client.messages.parse()` can raise a JSON error.

Then, update your requests:

* **Allow for missing values:** If the schema requires a value that your source text lacks, the model can make one up or fail to match the schema. A retry rarely helps, so make the field optional or allow `null`. If your prompt asks for `null`, the schema must allow it.
* **Leave room in `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`):** A response can use more output tokens than it returns. Allow about twice the output that you expect, including thinking.
* **Retry 429 and 529 errors:** The API can return them when it [compiles a JSON output schema](../../build-with-claude/structured-outputs/later-models.md#schema-compilation).

If you stream, make two more changes:

* **Raise short idle timeouts:** Output arrives in larger pieces, with up to 30 seconds between events.
* **Discard unfinished tool calls:** If a call has no `content_block_stop` event, don’t run it or send it back. That stream can end with an `error` event.

### Most nonstandard schema keywords return an error

With structured outputs or strict tool use, most [keywords that aren’t part of JSON Schema](whats-new-opus-5-6.md#schema-keywords) return a 400 error. Remove them, and replace `nullable` with an `anyOf` that lists the original schema and `{"type": "null"}`. Changing a tool’s schema [counts as an edit](migration-guide.md#keep-earlier-turns-unchanged), so do it in new conversations if you can.

The other [JSON Schema limitations](../../build-with-claude/structured-outputs/schema-rules.md#json-schema-limitations) still apply, but the [complexity limits](../../build-with-claude/structured-outputs/schema-rules.md#explicit-limits) are higher than on Claude 5.5 and earlier models. A request can have 256 strict tools instead of 20, and the limits on optional and union-type parameters don’t apply.

### The `output_format` parameter can return an error

The `output_format` parameter for structured outputs is deprecated. Move its value to `output_config.format` (ruby: `output_config.format_`; java, php: `outputConfig.format`; csharp, go: `OutputConfig.Format`). Whether the deprecated parameter fails depends on how you send it:

* **In the request body:** The API returns a 400 error unless you add the `structured-outputs-2025-11-13` beta header.
* **As a schema dictionary in the Python SDK (v1.0 and later):** The SDK raises a `TypeError`.
* **As a Pydantic model passed to `parse()` or `stream()`:** It works with no change and no beta header, because the SDK sends it as `output_config`.

### Computer use requires the toolset

Claude Opus 5.6 supports [computer use](../../agents-and-tools/tool-use/computer-use-tool.md) through the `computer_toolset_20260801` toolset. Any earlier version, such as `computer_20251124` or `computer_20250124`, returns a 400 error. On the Claude API, the message starts with `'claude-opus-5-6' does not support tool types:` and names the rejected type.

To move to the toolset:

1. Drop the earlier version’s beta header, and send the `computer_toolset_20260801` entry with no `name` (csharp, go: `Name`) or display dimensions. The following examples show this step on the Claude API.
2. In your agent loop, handle every `tool_use` block in a turn, because Claude can send several actions at once.
3. Read the action from each block’s `name` (csharp, go: `Name`), not from `input.action`.
4. Echo each block’s `toolset_name` (java, php: `toolsetName`; csharp, go: `ToolsetName`) on the matching result.
5. Make the remaining changes in [Migrate from `computer_20251124`](../../agents-and-tools/tool-use/computer-use-tool.md#migrate-from-computer-20251124).

Before, on a model such as Claude Opus 5:

```bash cURL
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: computer-use-2025-11-24" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5",
    "max_tokens": 4096,
    "tools": [{
      "type": "computer_20251124",
      "name": "computer",
      "display_width_px": 1024,
      "display_height_px": 768
    }],
    "messages": [{"role": "user", "content": "Open the display settings."}]
  }'
```

```bash CLI
ant beta:messages create --beta computer-use-2025-11-24 <<'YAML'
model: claude-opus-5
max_tokens: 4096
tools:
  - type: computer_20251124
    name: computer
    display_width_px: 1024
    display_height_px: 768
messages:
  - role: user
    content: Open the display settings.
YAML
```

```python Python
client.beta.messages.create(
    model="claude-opus-5",
    max_tokens=4096,
    betas=["computer-use-2025-11-24"],
    tools=[
        {
            "type": "computer_20251124",
            "name": "computer",
            "display_width_px": 1024,
            "display_height_px": 768,
        }
    ],
    messages=[{"role": "user", "content": "Open the display settings."}],
)
```

```typescript TypeScript
await client.beta.messages.create({
  model: "claude-opus-5",
  max_tokens: 4096,
  betas: ["computer-use-2025-11-24"],
  tools: [
    {
      type: "computer_20251124",
      name: "computer",
      display_width_px: 1024,
      display_height_px: 768
    }
  ],
  messages: [{ role: "user", content: "Open the display settings." }]
});
```

```csharp C#
await client.Beta.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeOpus5,
    MaxTokens = 4096,
    Betas = [AnthropicBeta.ComputerUse2025_11_24],
    Tools =
    [
        new BetaToolComputerUse20251124
        {
            DisplayWidthPx = 1024,
            DisplayHeightPx = 768,
        },
    ],
    Messages = [new BetaUserMessageParam { Content = "Open the display settings." }],
});
```

```go Go
client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
	Model:     anthropic.ModelClaudeOpus5,
	MaxTokens: 4096,
	Betas:     []anthropic.AnthropicBeta{anthropic.AnthropicBetaComputerUse2025_11_24},
	Tools: []anthropic.BetaToolUnionParam{
		{OfComputerUseTool20251124: &anthropic.BetaToolComputerUse20251124Param{
			DisplayWidthPx:  1024,
			DisplayHeightPx: 768,
		}},
	},
	Messages: []anthropic.BetaMessageParam{
		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Open the display settings.")),
	},
})
```

```java Java
MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5)
    .maxTokens(4096L)
    .addBeta(AnthropicBeta.COMPUTER_USE_2025_11_24)
    .addTool(BetaToolComputerUse20251124.builder()
        .displayWidthPx(1024L)
        .displayHeightPx(768L)
        .build())
    .addUserMessage("Open the display settings.")
    .build();

client.beta().messages().create(params);
```

```php PHP
$client->beta->messages->create(
    model: Model::CLAUDE_OPUS_5,
    maxTokens: 4096,
    betas: [AnthropicBeta::COMPUTER_USE_2025_11_24],
    tools: [
        BetaToolComputerUse20251124::with(
            displayWidthPx: 1024,
            displayHeightPx: 768,
        ),
    ],
    messages: [['role' => 'user', 'content' => 'Open the display settings.']],
);
```

```ruby Ruby
client.beta.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5,
  max_tokens: 4096,
  betas: [Anthropic::AnthropicBeta::COMPUTER_USE_2025_11_24],
  tools: [
    Anthropic::Beta::BetaToolComputerUse20251124.new(
      name: :computer,
      display_width_px: 1024,
      display_height_px: 768
    )
  ],
  messages: [{ role: "user", content: "Open the display settings." }]
)
```

```rust Rust
let computer = BetaToolComputerUse20251124::builder()
    .display_width_px(1024)
    .display_height_px(768)
    .build();
let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5)
    .max_tokens(4096)
    .add_beta(AnthropicBeta::ComputerUse2025_11_24)
    .add_tool(computer)
    .messages([BetaMessageParam::user("Open the display settings.")])
    .build();
client.beta().messages().create(params).await?;
```

After, on Claude Opus 5.6:

```bash cURL
# no beta header; the toolset entry takes no name or display size
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 4096,
    "tools": [{"type": "computer_toolset_20260801"}],
    "messages": [{"role": "user", "content": "Open the display settings."}]
  }'
```

```bash CLI
# no beta header; the toolset entry takes no name or display size
ant messages create \
  --model claude-opus-5-6 \
  --max-tokens 4096 \
  --tool '{type: computer_toolset_20260801}' \
  --message '{role: user, content: "Open the display settings."}'
```

```python Python
client.messages.create(
    model="claude-opus-5-6",
    max_tokens=4096,
    # no beta header; the toolset entry takes no name or display size
    tools=[{"type": "computer_toolset_20260801"}],
    messages=[{"role": "user", "content": "Open the display settings."}],
)
```

```typescript TypeScript
await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 4096,
  // no beta header; the toolset entry takes no name or display size
  tools: [{ type: "computer_toolset_20260801" }],
  messages: [{ role: "user", content: "Open the display settings." }]
});
```

```csharp C#
await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 4096,
    // no beta header; the toolset entry takes no name or display size
    Tools = [new ComputerToolset20260801()],
    Messages = [new UserMessageParam { Content = "Open the display settings." }],
});
```

```go Go
client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_6,
	MaxTokens: 4096,
	// no beta header; the toolset entry takes no name or display size
	Tools: []anthropic.ToolUnionParam{
		{OfComputerToolset20260801: &anthropic.ComputerToolset20260801Param{}},
	},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("Open the display settings.")),
	},
})
```

```java Java
MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5_6)
    .maxTokens(4096L)
    // no beta header; the toolset entry takes no name or display size
    .addTool(ComputerToolset20260801.builder().build())
    .addUserMessage("Open the display settings.")
    .build();

client.messages().create(params);
```

```php PHP
$client->messages->create(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 4096,
    // no beta header; the toolset entry takes no name or display size
    tools: [ComputerToolset20260801::with()],
    messages: [['role' => 'user', 'content' => 'Open the display settings.']],
);
```

```ruby Ruby
client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 4096,
  # no beta header; the toolset entry takes no name or display size
  tools: [Anthropic::ComputerToolset20260801.new],
  messages: [{ role: "user", content: "Open the display settings." }]
)
```

```rust Rust
let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5_6)
    .max_tokens(4096)
    // no beta header; the toolset entry takes no name or display size
    .add_tool(ComputerToolset20260801::new())
    .messages([MessageParam::user("Open the display settings.")])
    .build();
client.messages().create(params).await?;
```

### Computer use on Amazon Bedrock requires the toolset

On Amazon Bedrock, Claude Opus 5.6 [rejects the `computer_20251124` tool](whats-new-opus-5-6.md#computer-use-toolset) with a 400 error, although your current model accepts it. To [move to the toolset](../../agents-and-tools/tool-use/computer-use-tool.md#migrate-from-computer-20251124), declare `computer_toolset_20260801`, drop the earlier version’s beta header, and update your agent loop.

### Earlier tool versions need an update

Claude Opus 5.6 accepts only the `text_editor_20250728` version of the [text editor tool](../../agents-and-tools/tool-use/text-editor-tool.md). Declare it with the name `str_replace_based_edit_tool`, and remove any code that uses the `undo_edit` command:

In the request body, replace the text editor’s `tools` entry with `{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}`.

In the request body, replace the text editor’s `tools` entry with `{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}`.

```python Python
# Before
tools = [{"type": "text_editor_20250124", "name": "str_replace_editor"}]

# After
tools = [{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}]
```

```typescript TypeScript
// Before
const legacyTools = [{ type: "text_editor_20250124", name: "str_replace_editor" }];

// After
const tools = [{ type: "text_editor_20250728", name: "str_replace_based_edit_tool" }];
```

```csharp C#
var parameters = new MessageCreateParams
{
    // Before: {"type": "text_editor_20250124", "name": "str_replace_editor"}
    // After:
    Tools = [new ToolTextEditor20250728()],
    // ...
};
```

```go Go
params := anthropic.MessageNewParams{
	// Before: {"type": "text_editor_20250124", "name": "str_replace_editor"}
	// After:
	Tools: []anthropic.ToolUnionParam{
		{OfTextEditor20250728: &anthropic.ToolTextEditor20250728Param{}},
	},
	// ...
}
```

```java Java
MessageCreateParams params = MessageCreateParams.builder()
    // Before: {"type": "text_editor_20250124", "name": "str_replace_editor"}
    // After:
    .addTool(ToolTextEditor20250728.builder().build())
    // ...
    .build();
```

```php PHP
$message = $client->messages->create(
    // Before: ['type' => 'text_editor_20250124', 'name' => 'str_replace_editor']
    // After:
    tools: [new ToolTextEditor20250728()],
    // ...
);
```

```ruby Ruby
# Before
legacy_tools = [{ type: "text_editor_20250124", name: "str_replace_editor" }]

# After
tools = [{ type: "text_editor_20250728", name: "str_replace_based_edit_tool" }]
```

```rust Rust
// Before
let tools = [ToolTextEditor20250124::new()];

// After
let tools = [ToolTextEditor20250728::new()];
```

If you use `code_execution_20250522`, consider [upgrading to `code_execution_20260521`](../../agents-and-tools/tool-use/code-execution-tool.md#upgrade-to-latest-tool-version) too.

### Some MCP server names return an error

With the [MCP connector](../../agents-and-tools/mcp-connector.md), Claude Opus 5.6 [rejects some server names](whats-new-opus-5-6.md#mcp-server-names), such as `localhost:8080`, which contains a colon. Short names made of ASCII letters, digits, hyphens, and underscores, such as `example-mcp`, need no change.

To check any other name, send a test request. If it fails, the 400 error gives the naming rules. To fix a rejected name:

* **In new conversations:** Rename the server in `mcp_servers` (java, php: `mcpServers`; csharp: `McpServers`; go: `MCPServers`) and `tools` (csharp, go: `Tools`).
* **In a running conversation:** Also rename it in the `server_name` (java, php: `serverName`; csharp, go: `ServerName`) of each `mcp_tool_use` block that you send back. That edits earlier turns, so you might need to [drop the failing blocks](migration-guide.md#drop-failing-blocks).

### Fast mode requests can return an error

If [fast mode](../../build-with-claude/fast-mode.md) isn’t available for your Claude Opus 5.6 request, [`speed: "fast"` returns an error](whats-new-opus-5-6.md#fast-mode). Before you switch, [check where fast mode is available](../../build-with-claude/fast-mode.md#feature-availability). Claude Opus 5.6 has it on Claude Models on Google Cloud (Anthropic managed) and Claude Models on Google Cloud (Google managed).

Where it isn’t available, use Claude Opus 5.5 or move the request to standard speed:

Your code might still send `speed: "fast"`, because Claude Opus 4.6 can accept it and run at standard speed. [Where Claude Opus 5.6 has fast mode](../../build-with-claude/fast-mode.md#feature-availability), those requests are billed at premium prices. To stay at standard speed:

* **Messages API:** Remove `speed` (csharp, go: `Speed`), and the `fast-mode-2026-02-01` beta header if you send it.
* **Claude Managed Agents:** Remove `speed` (csharp, go: `Speed`) from the agent’s `model` (csharp, go: `Model`) object.

Before, on Claude Opus 5.5:

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 4096,
  "speed": "fast",
  "messages": [{ "role": "user", "content": "..." }]
}
```

After, on Claude Opus 5.6 at standard speed:

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 4096,
  "messages": [{ "role": "user", "content": "..." }]
}
```

On Microsoft Foundry, the deployment sets the speed instead. For standard speed, use a `claude-opus-5-6` deployment. For fast mode, keep your `claude-opus-5-5-fast` deployment.

### Extended batch output isn’t available

On Claude Opus 5.6, a batch request with `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) [above 128,000 returns an error](whats-new-opus-5-6.md#extended-batch-output), even with the `output-300k-2026-03-24` beta header. On your current model, that header [raises the cap to 300,000](../../build-with-claude/batch-processing.md#extended-output-beta). Request 128,000 tokens or fewer. If a workload needs longer output in a single turn, keep it on your current model.

### Responses can stop at the context window limit

A response that fills the context window stops with `model_context_window_exceeded`. Without the `model-context-window-exceeded-2025-08-26` beta header, Claude Opus 4.1 returns a 400 error when your input plus `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) exceeds the window. Claude Opus 5.6 accepts the request if the input fits, so handle this stop reason:

This workflow needs more logic than a single shell command. Use the Anthropic SDK to run it.

This workflow needs more logic than a single shell command. Use the Anthropic SDK to run it.

```python Python
response = client.messages.create(...)

if response.stop_reason == "model_context_window_exceeded":
    # Handle context window limit appropriately
    pass
```

```typescript TypeScript
const response = await client.messages.create(/* ... */);

if (response.stop_reason === "model_context_window_exceeded") {
  // Handle context window limit appropriately
}
```

```csharp C#
var response = await client.Messages.Create(...);

if (response.StopReason?.Raw() == "model_context_window_exceeded")
{
    // Handle context window limit appropriately
}
```

```go Go
response, _ := client.Messages.New(ctx, params) // your existing request

if response.StopReason == "model_context_window_exceeded" {
	// Handle context window limit appropriately
}
```

```java Java
Message response = client.messages().create(...);

StopReason reason = response.stopReason().orElse(StopReason.END_TURN);
if (reason.equals(StopReason.of("model_context_window_exceeded"))) {
    // Handle context window limit appropriately
}
```

```php PHP
$response = $client->messages->create(...);

if ($response->stopReason === 'model_context_window_exceeded') {
    // Handle context window limit appropriately
}
```

```ruby Ruby
response = client.messages.create(...)

if response.stop_reason == :model_context_window_exceeded
  # Handle context window limit appropriately
end
```

```rust Rust
let response = client.messages().create(params).await?; // your existing request

if response.stop_reason == Some(StopReason::ModelContextWindowExceeded) {
    // Handle context window limit appropriately
}
```

## Other changes

These changes can affect your application even when every request succeeds:

* **Default effort:** The default drops from `high` to `medium`, so a request that omits [effort](../../build-with-claude/effort.md) runs one level lower. Set `output_config.effort` (java, php: `outputConfig.effort`; csharp, go: `OutputConfig.Effort`) to `high` to keep your current level. You can also [test several levels](migration-guide.md#recommended-changes-from-claude-opus-5-5).

* **Thinking summaries:** Each summary [arrives only after the reasoning ends](../../build-with-claude/thinking/reference/blocks.md#summaries-that-dont-stream). If your interface streams summaries, [show progress another way](../../build-with-claude/thinking/reference/blocks.md#showing-progress) or replace the summaries with [thinking titles](../../build-with-claude/thinking/titles.md), which are in beta. If you use LiteLLM or a client that waits for text, [raise your timeout](../../build-with-claude/thinking/reference/blocks.md#avoiding-timeouts).

* **Model switches:** When a conversation [changes models](../../build-with-claude/preserved-thinking.md#switching-models), keep sending its full history. The API drops any thinking block that the model can’t read, and doesn’t bill for it.

  * **To Claude Opus 5.6:** Reasoning carries over from Claude Opus 5.5, Claude Sonnet 5.6, Claude Haiku 5.5, and earlier models in those classes. Among Claude Fable and Claude Mythos models, it carries over only from Claude Fable 5.2 and Claude Mythos 5.2.
  * **From Claude Opus 5.6:** Its reasoning doesn’t carry over to any other model, even in a rollback or a refusal fallback. If you switch back, the model reads its own blocks again.

* **Accounts:** Claude Opus 5.6’s thinking blocks [work only in the account that produced them](../../build-with-claude/preserved-thinking.md#account-bound-thinking) or a linked one, and the API drops them elsewhere. If you use several accounts (organizations, on the Claude API), replay each stored conversation through its original account. To move conversations between your own organizations, ask your account team about linking them.

* **Compaction (beta):** Claude Opus 5.6 writes long [compaction](../../build-with-claude/compaction.md) summaries, so a low `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) can leave one cut off or missing. On requests that can compact, set the limit to at least 16,000. At `xhigh` or `max` effort, set it to at least 64,000.

* **Context editing (beta):** Claude 5.5 and earlier models get a warning before [context editing](../../build-with-claude/context-editing.md) clears tool results, and Claude Opus 5.6 doesn’t. Check that your agent saves the results it needs in time, for example with the [memory tool](../../agents-and-tools/tool-use/memory-tool.md). If it doesn’t, list the tools that return them in the [`exclude_tools` option](../../build-with-claude/context-editing.md#configuration-options-for-tool-result-clearing).

* **System messages:** In a system message right after tool results, the model might ignore text such as a decision or a handoff note. [Open with a line that introduces the text](../../build-with-claude/mid-conversation-system-messages.md#placement-after-tool-results).
* **Responses with no text:** If the model answers through a tool, such as one that messages the user, the model’s response to the tool result might have no `text` block. Check that the block exists before you read it.
* **Rate limits:** On the Claude API, Claude Opus 5.6 shares its [rate limits](../../api/rate-limits.md#rate-limits) with Claude Opus 5.5, including any custom limits. It has its own [ramp limit](../../api/rate-limits.md#ramp-limits), so move heavy traffic gradually.

### Changes from earlier releases

The [minimum cacheable prompt](../../build-with-claude/prompt-caching.md#cache-limitations) drops from 1,024 tokens to 512, so shorter prompts can be cached with no code change.

Claude Opus 5.6 also includes these changes from models released after yours:

* **Tokenizer:** The same text can take up to about 35 percent more tokens. Add headroom to `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`), compaction triggers, and cost estimates. Check any client-side estimates against [token counting](../../build-with-claude/token-counting.md).

* **Images:** [High-resolution image support](../../build-with-claude/vision.md#high-resolution-image-support-on-claude-opus-4-7) is automatic. The limits rise from 1,568 to 2,576 pixels on the long edge, and from 1,568 to 4,784 visual tokens.

  * **Cost:** A full-resolution image can use about three times as many tokens. Downsample it if you don’t need the extra detail.
  * **Coordinates:** If your code [rescales point or bounding-box coordinates](../../build-with-claude/vision-coordinates.md#rescale-coordinates-when-you-cannot-pre-resize), use the higher limits. The lower ones can give wrong coordinates.

* **Progress updates:** Claude Opus 5.6 writes its own updates during long agentic tasks. If you force status messages on a schedule, such as after every three tool calls, [prompt for progress updates](../../build-with-claude/prompt-engineering/prompting-claude-opus-5-6.md#user-facing-progress-updates) instead.

* **Tool input:** The model might escape Unicode characters or forward slashes differently, so read a tool call’s `input` (csharp, go: `Input`) with a standard JSON parser. String parameters also keep their leading and trailing newlines, so check any tool that matches strings exactly.
* **Context window:** The [context window](../../build-with-claude/context-windows.md) grows from 200k to 1M tokens, with no beta header.

* **Earlier thinking:** Thinking blocks from earlier turns [stay in context](../../build-with-claude/thinking/reference/context-and-caching.md#blocks-kept-by-model) and count as input tokens. Claude Opus 4.1 strips them.

* **Priority Tier:** Claude Opus 5.6 doesn’t support [Priority Tier](../../api/service-tiers.md#supported-models). If your organization has a commitment, plan capacity separately.
* **Prompt caching:** The [minimum cacheable prompt](../../build-with-claude/prompt-caching.md#cache-limitations) drops to 512 tokens, so shorter prompts can be cached with no code change.

* **Browser use:** Claude Opus 5.6 supports the [browser use tool](../../agents-and-tools/tool-use/browser-use-tool.md) for tasks inside webpages.

### Refusals and fallback

Claude Opus 5.6’s safety classifiers can decline a request. The response then has `stop_reason: "refusal"`, and `stop_details.category` (java, php: `stopDetails.category`; csharp, go: `StopDetails.Category`) gives the [refusal category](../../build-with-claude/refusals-and-fallback/reference/categories.md). Code that already reads a refusal needs no change. The categories differ from Claude Sonnet 5.5’s, so if your code branches on them, add `cryptanalysis` and review the rest. The following example [checks for a refusal](../../test-and-evaluate/strengthen-guardrails/handle-streaming-refusals.md):

This workflow needs more logic than a single shell command. Use the Anthropic SDK to run it.

This workflow needs more logic than a single shell command. Use the Anthropic SDK to run it.

```python Python
response = client.messages.create(...)

if response.stop_reason == "refusal":
    # Handle refusal appropriately
    pass
```

```typescript TypeScript
const response = await client.messages.create(/* ... */);

if (response.stop_reason === "refusal") {
  // Handle refusal appropriately
}
```

```csharp C#
var response = await client.Messages.Create(...);

if (response.StopReason?.Value() == StopReason.Refusal)
{
    // Handle refusal appropriately
}
```

```go Go
response, _ := client.Messages.New(ctx, params) // your existing request

if response.StopReason == anthropic.StopReasonRefusal {
	// Handle refusal appropriately
}
```

```java Java
Message response = client.messages().create(...);

StopReason reason = response.stopReason().orElse(StopReason.END_TURN);
if (reason.equals(StopReason.REFUSAL)) {
    // Handle refusal appropriately
}
```

```php PHP
$response = $client->messages->create(...);

if ($response->stopReason === 'refusal') {
    // Handle refusal appropriately
}
```

```ruby Ruby
response = client.messages.create(...)

if response.stop_reason == :refusal
  # Handle refusal appropriately
end
```

```rust Rust
let response = client.messages().create(params).await?; // your existing request

if response.stop_reason == Some(StopReason::Refusal) {
    // Handle refusal appropriately
}
```

You can retry a refused request on another model. Claude Opus 5.6’s permitted fallback models are `claude-opus-5-5`, `claude-opus-5`, and `claude-opus-4-8`. Choose one of these [fallback approaches](../../build-with-claude/refusals-and-fallback.md#picking-a-fallback-approach):

* **[Server-side fallback](../../build-with-claude/refusals-and-fallback/server-side-fallback.md) (beta):** On a [supported platform](../../build-with-claude/refusals-and-fallback/server-side-fallback.md#feature-availability), send the `server-side-fallback-2026-07-01` beta header. Set `fallbacks` (csharp, go: `Fallbacks`) to [a list of permitted models](../../build-with-claude/refusals-and-fallback/server-side-fallback.md#name-your-own-fallback-models) or to `"default"`.

  * With `"default"`, [the refusal’s category decides the model](../../build-with-claude/refusals-and-fallback/server-side-fallback/requests.md#default-routing). If that category has no default model, the refusal stands.
  * A `general_harms` or `reasoning_extraction` refusal stands even if you name fallback models. For `reasoning_extraction`, [change the prompt](../../build-with-claude/refusals-and-fallback/reference/categories.md#reasoning-extraction) instead.

* **Client-side fallback:** Use the [SDK middleware](../../build-with-claude/refusals-and-fallback/client-side-fallback.md) or [your own retry](../../build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model.md). [Fallback credit](../../build-with-claude/fallback-credit.md) (beta) applies to the permitted models.

In LLM development and in [cryptography and math research](../../build-with-claude/refusals-and-fallback/reference/categories.md#math-research-refusals), Claude Opus 5.6 can decline more requests than Claude Opus 5.5. It might also decline some biology requests that Claude Opus 5.5 answers. Claude Opus 5.6’s classifiers cover more categories than Claude Opus 5’s. Claude Opus 5.6 can decline more biology requests than Claude Sonnet 5.5. Plan for [safeguard refusals](../../build-with-claude/prompt-engineering/prompting-claude-opus-5-6.md#safeguard-refusals) if you work in these areas:

* **Biology research:** Refusals have the `bio` category. If they affect your organization’s life sciences work on the Claude API, apply to the [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program).
* **LLM development:** Refusals have the `frontier_llm` category. For background, see Anthropic’s [post on AI research safeguards](https://www.anthropic.com/news/expanding-safeguards-ai-research).
* **Cryptography and math research:** Refusals have the `cryptanalysis` category.
* **Cybersecurity:** If legitimate security work gets `cyber` refusals, apply to the [Cyber Verification Program](https://support.claude.com/en/articles/14604842-real-time-cyber-safeguards-on-claude-opus-and-sonnet). The program doesn’t lift cryptography refusals.

## Recommended changes

To tune your application for Claude Opus 5.6, make these changes:

* **Test several effort levels:** A level doesn’t mean the same amount of thinking on every model. Start at `medium`, and [compare quality, cost, and latency](../../build-with-claude/prompt-engineering/prompting-claude-opus-5-6.md#calibrate-effort) on your own tasks.
* **Revisit `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`):** Thinking counts toward it, so a low limit can cut off a long turn. Start at 128,000 for agentic coding or 64,000 for other work at `xhigh` or `max` effort. At those limits, [stream the response](../../api/errors.md#long-requests).
* **Check your tool loop:** Claude Opus 5.6 [calls server and client tools together](../../agents-and-tools/tool-use/server-tools.md#mixing-server-tools-and-client-tools-in-one-turn) more often than Claude Opus 5.5. Reply to those responses with only `tool_result` blocks, or the request returns a 400 error.
* **Review your prompts:** Compared with Claude Opus 5.5, the model writes more concisely and can read more on research tasks. It can also start calling tools before it states a plan. Its [time estimates](whats-new-opus-5-6.md#time-estimates) usually assume that it does the work. If people will do the work, say so in the prompt. To steer these behaviors, follow [Prompting Claude Opus 5.6](../../build-with-claude/prompt-engineering/prompting-claude-opus-5-6.md). Also check any instructions tuned for your current model against [Prompting Claude Opus 5.5](../../build-with-claude/prompt-engineering/prompting-claude-opus-5-5.md).

* **Try task budgets:** A [task budget](../../build-with-claude/task-budgets.md) (beta) tells the model how many tokens it has for a full agentic loop. It needs the `task-budgets-2026-03-13` beta header.

* **Remove beta headers:** Claude Opus 5.6 serves its full 1M token [context window](../../build-with-claude/context-windows.md) without a beta header, so remove any that you send for it.

* **Remove beta headers:** Claude Opus 5.6 needs fewer headers, so update your requests:

  * Remove `interleaved-thinking-2025-05-14`. Also remove `effort-2025-11-24`. Also remove `token-efficient-tools-2025-02-19` and `output-128k-2025-02-19`.
  * Replace `fine-grained-tool-streaming-2025-05-14` with `eager_input_streaming: true` on each user-defined tool that needs fine-grained streaming.
  * Once a request uses no beta feature, send it with the SDK’s standard Messages method.

## Migration checklist

The steps differ by starting model, so select yours under **Migrating from**.

Where an item changes `system` (ruby: `system_`; csharp, go: `System`) or `tools` (csharp, go: `Tools`), apply it in new conversations. To apply it in a running one, you might need to [drop the failing blocks](migration-guide.md#drop-failing-blocks).

To migrate to Claude Opus 5.6, make these changes:

To migrate to Claude Opus 5.6, make these changes:

To migrate to Claude Opus 5.6, make these changes:

To migrate to Claude Opus 5.6, make these changes:

To migrate to Claude Opus 5.6, make these changes:

To migrate to Claude Opus 5.6, make these changes:

To migrate to Claude Opus 5.6, make these changes:

To migrate to Claude Opus 5.6, make these changes:

To migrate to Claude Opus 5.6, make these changes:

To migrate to Claude Opus 5.6, make these changes:

* Check that your platform offers Claude Opus 5.6. Then, [update the model ID](migration-guide.md#use-the-claude-opus-5-6-model-id) and any SDK, framework, or gateway that needs to recognize it.
* [Check your endpoint and regional prefix](migration-guide.md#use-the-claude-opus-5-6-model-id) on Amazon Bedrock.
* [Create a deployment hosted on Anthropic](migration-guide.md#use-the-claude-opus-5-6-model-id) if you use Microsoft Foundry.

* [Use a global or multi-region endpoint](migration-guide.md#use-the-claude-opus-5-6-model-id) if you call the model through Claude Models on Google Cloud (Google managed).

* [Use a supported advisor](migration-guide.md#request-requirements) with the advisor tool, and expect encrypted advice.

* [Replace any Sonnet model](migration-guide.md#request-requirements) that you name as an advisor or a fallback.

* [Meet the data retention requirement](migration-guide.md#data-retention) if you have ZDR or use a cloud platform.

* [Remove the `disabled` thinking type](migration-guide.md#thinking-cant-be-disabled).

* [Remove the `between_tools` thinking type](migration-guide.md#remove-between-tools).

* [Replace thinking budgets](migration-guide.md#choosing-an-effort-level) with an effort level.

* [Handle thinking blocks](migration-guide.md#thinking-in-every-response) in every response, and budget for their tokens.
* [Ask for summaries](migration-guide.md#text-between-tool-calls) with `display` (ruby: `display_`; csharp, go: `Display`) if you show thinking or the text between tool calls.

* [Keep earlier turns unchanged](migration-guide.md#keep-earlier-turns-unchanged), and send every thinking block back.
* [Pin MCP tool lists](migration-guide.md#keep-earlier-turns-unchanged) (beta) if you use the MCP connector.

* [Replace forced tool use](migration-guide.md#forced-tool-use) with `auto`.

* [Remove sampling parameters](migration-guide.md#opus-46-breaking-changes).

* [Remove prefilled assistant turns](migration-guide.md#breaking-changes-from-claude-opus-45).

* [Handle output that fails your schema](migration-guide.md#schema-checks) if you use structured outputs or strict tools.
* [Remove nonstandard schema keywords](migration-guide.md#schema-keywords), such as `nullable`, from output schemas and strict tools.

* [Replace `output_format`](migration-guide.md#output-format) with `output_config.format` (ruby: `output_config.format_`; java, php: `outputConfig.format`; csharp, go: `OutputConfig.Format`).

* [Move computer use to the toolset](migration-guide.md#computer-use-toolset), and update your agent loop.

* [Replace the `computer_20251124` tool](migration-guide.md#computer-use-on-amazon-bedrock) with the toolset on Amazon Bedrock.

* [Update the text editor tool](migration-guide.md#additional-breaking-changes) if you use an earlier version.

* [Rename any MCP server](migration-guide.md#mcp-server-names) that the API rejects.

* [Check requests that ask for fast mode](migration-guide.md#fast-mode).

* [Limit each batch request](migration-guide.md#batch-output) to 128,000 output tokens.

* [Handle the `model_context_window_exceeded` stop reason](migration-guide.md#context-window-stop-reason).

* [Set the effort level](migration-guide.md#recommended-changes) explicitly.

* [Show progress and avoid timeouts](migration-guide.md#thinking-summaries) if you stream summaries, use LiteLLM, or have a client that waits for text.

* [Keep sending the full history](migration-guide.md#switching-models) when a conversation changes models.

* [Keep each conversation in its original account](migration-guide.md#replay-thinking-blocks-through-the-producing-account), or a linked one, if you use several accounts.

* [Leave room for long summaries](migration-guide.md#compaction-max-tokens) if you use compaction.

* [Check that your agent saves tool results](migration-guide.md#context-editing-warning) if it uses context editing.

* [Add an introductory line](migration-guide.md#system-messages-after-tool-results) if you send a decision or a handoff note in a system message after tool results.
* [Handle responses with no text](migration-guide.md#responses-with-no-text) if the model answers through a tool.
* [Move heavy traffic gradually](migration-guide.md#rate-limits) on the Claude API.

* [Allow for higher token counts](migration-guide.md#token-counting) in your limits and estimates.
* [Recheck costs and coordinates](migration-guide.md#image-limits) if you send images.
* [Replace forced status messages](migration-guide.md#behavior-changes) with progress updates.

* [Check how you read tool input](migration-guide.md#tool-parameter-quoting).

* [Plan capacity without Priority Tier](migration-guide.md#other-differences) if you have a commitment.

* [Plan for refusals](migration-guide.md#fallback-models), and set up a fallback.
* [Test several effort levels](migration-guide.md#recommended-changes-from-claude-opus-5-5).
* [Revisit your output token limit](migration-guide.md#recommended-changes-from-claude-opus-5-5).
* [Check your tool loop](migration-guide.md#recommended-changes-from-claude-opus-5-5) if you use both server and client tools.
* [Review your prompts](migration-guide.md#recommended-changes-from-claude-opus-5-5).

* [Try task budgets](migration-guide.md#recommended-changes-from-claude-opus-4-8) (beta) for agentic work.

* [Remove beta headers](migration-guide.md#recommended-changes-from-claude-opus-5-5) that the model doesn’t need.

* Test in a development environment before you switch production traffic.

## More on Claude Opus 5.6

**Claude Opus 5.6**

Model IDs, limits, and prices.

**What’s new in Claude Opus 5.6**

Changes from Claude Opus 5.5.

**Prompting Claude Opus 5.6**

What to change in your prompts.

---

*Copyright © Anthropic. All rights reserved.*
