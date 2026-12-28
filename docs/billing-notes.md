# Billing notes

Use the [tracker](https://openllmprices.com/) for the rates on the date of a request. The examples below explain which tokens to count under those rates. Source documents were checked on December 28, 2026.

## Counting cached input once

A request with 10,000 total input tokens and 8,000 cache hits costs **2,000 tokens at the uncached rate plus 8,000 at the cache read rate**. If rates are quoted per million tokens, divide each count by 1,000,000 before multiplying. Account for any separately priced cache writes or storage.

| Provider and models | How to read the usage report |
| --- | --- |
| [Meta Muse Wonder, Spark and Ember](https://dev.meta.ai/docs/prompt-caching) | Subtract `cached_tokens` from the reported input total to get uncached input. Matching ends at the first different token. With hosted tools, Responses reports cumulative input across model iterations, which can exceed the final context size. |
| [MiniMax M4 and M3.1 Flash](https://platform.minimax.io/docs/api-reference/text-prompt-caching.md) | In the OpenAI-compatible API, subtract `cached_tokens` from `prompt_tokens`. In the Messages API, `input_tokens` already excludes hits. Use `cache_read_input_tokens` for the discounted portion. |
| [Grok 4.7](https://docs.grok.com/developers/advanced-api-usage/prompt-caching/usage-and-pricing) | Select the context tier using total prompt tokens, including cache hits. Apply that tier’s separate cached and uncached rates. Reasoning tokens cost the full output rate for the tier. |
| [Kimi K3.1 Pro](https://platform.kimi.ai/docs/guide/context-caching.md) | A prefix can be reused within the same organization. The 5-minute and 1-hour caches do not share entries. |
| [GLM-5.4, GLM-5.3-Flash and GLM-5V-Turbo](https://docs.bigmodel.cn/cn/guide/capabilities/cache) | The service automatically detects matching context. Use `usage.prompt_tokens_details.cached_tokens` for the discounted portion. |

## Search and reasoning

- [Gemini Carbon, Neon and Helium](https://aistudio.google.com/docs/pricing) bill internal tool instructions and function declarations when grounding is enabled.
- [DeepSeek V4.1 Flash](https://api-docs.deepseek.com/guides/web_tools/) sums model usage across inference steps. Built-in searches and page fetches add result tokens to the context without a separate call fee. The [standalone Search and Fetch APIs](https://api-docs.deepseek.com/quick_start/pricing/) have their own fees.
- For the three GLM models above, [search results count as input](https://docs.bigmodel.cn/cn/faq/fee-issues). [Chat Completions](https://docs.bigmodel.cn/api-reference/模型-api/对话补全.md) includes reasoning in `completion_tokens`. Adding the reasoning count to that total would double-count it.

## Failed or interrupted requests

[LongCat-2.5](https://longcat.chat/platform/docs/api-pay-as-you-go) charges actual token usage only for successful HTTP 200 responses. Failed requests are free.

For [Gemini Carbon, Neon and Helium](https://aistudio.google.com/docs/billing#am-i-charged-for-failed-requests), charges depend on how the request ended. Cached input keeps its discounted rate whenever input is billed.

| Outcome | Input | Output and thinking |
| --- | --- | --- |
| HTTP 4xx or 5xx, or a blocked prompt with no candidates | Free | Free |
| HTTP 200 with a `SAFETY` finish | Billed | Only earlier streamed chunks |
| Other abnormal finish | Billed only if earlier chunks were delivered | Only earlier streamed chunks |
| Client cancels before the first chunk | Free | Free |
| Client cancels after receiving chunks | May be billed | May be billed through the last delivered chunk |

The abnormal finish row excludes `STOP`, `MAX_TOKENS`, `CONTINUATION` and `SAFETY`. HTTP errors still count against quota.
