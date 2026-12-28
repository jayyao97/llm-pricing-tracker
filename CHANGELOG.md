# Changelog

## 2026-12-28

- Data correction. LongCat-2.5 bills actual usage only for HTTP 200 responses. Gemini Carbon, Neon and Helium distinguish failed requests, blocked prompts, safety stops and canceled streams when billing input and output.
- Data correction. Muse Wonder, Spark and Ember include cache hits in reported input totals. Hosted tool requests accumulate input usage across model iterations.
- Data correction. Grok 4.7 counts cached input toward the long-context threshold and bills reasoning at the full output rate for the applicable tier.
- Data correction. Gemini Carbon, Neon and Helium bill internal tool instructions and function declarations when grounding is enabled. DeepSeek V4.1 Flash bills tokens from built-in web search and page fetch results without a separate call fee.
- Data correction. GLM-5.4, GLM-5.3-Flash and GLM-5V-Turbo count search results as input and reasoning as output. Documented automatic cache hits and charges for usage incurred before a client disconnects or cancels a request.
- Data correction. MiniMax M4 and M3.1 Flash report new and cached input differently across APIs. Kimi K3.1 Pro shares cached prefixes within an organization and bills prior reasoning sent back on later turns as input.
- Data correction. MiMo V2.6 Pro, MiMo V2.6 Flash and LongCat-2.5 include reasoning in Responses API output usage. Unit prices and the model lineup are unchanged.

## 2026-12-25

- Data correction. Documented reasoning token billing for GPT, Muse, Claude, Qwen, Grok 4.7, DeepSeek and Kimi K3.1 Pro. Claude charges for full thinking, generates the summary for free and counts retained thinking at full length on later turns.
- Data correction. Doubao Seed Evolving, 2.2 Turbo, 2.1 Pro and 2.1 Lite bill the original thinking tokens when returning a summary.
- Data correction. DeepSeek includes safety review tokens in billed output. If the review rejects input with HTTP 400, that input costs the cache hit rate. Unit prices and the model lineup are unchanged.

## 2026-12-24

- Data correction. Gemini Carbon and Neon bill both rendered PDF pages and extracted text when processing options are omitted. Helium defaults to page images only. Documented the approximate image token counts by resolution for all three models.
- Data correction. Cached input counts toward the per-request pricing thresholds for GPT (272,000 tokens), Haiku 5.5 (100,000) and Qwen3.7 Plus (256,000). Haiku includes cache writes as well as reads.
- Data correction. Documented cache lookup limits for GPT, Claude and Qwen, how Qwen bills extensions of cached prefixes and when Qwen4 Max renews a moved breakpoint. Model IDs and unit prices are unchanged.

## 2026-12-23

- Data correction. DeepSeek V4.1 Flash and V4 Pro apply the cache hit rate only when the request matches a complete stored prefix unit. Unmatched input tokens are billed at the cache miss rate.
- Data correction. Disabling explicit cache writes on Doubao Seed still allows reads and leaves existing storage charges in place. Deletion stops charges from the next clock hour. Rebuilding a conversation after deleting an intermediate turn incurs standard input and new storage charges.
- Data correction. Kimi file extraction and storage are temporarily free. Extracted text sent to K3.1 Pro, K2.7 Code or K2.6 counts as input. Non-streaming requests that time out after 900 seconds are still billed for actual usage. No model rates changed.

## 2026-12-22

- Replaced Opus 5.5 and Sonnet 5.5 with Opus 5.6 (`claude-opus-5-6`) and Sonnet 5.6 (`claude-sonnet-5-6`) after their December 21 release. Both retain the 1M-token window and the same standard and cache rates. Opus stays in Non-China-Daily. Sonnet remains outside the presets.

## 2026-12-21

- Data correction. Documented how PDF text and page images count toward input for GPT, Claude and Muse. Gemini Carbon and Neon include embedded text at no extra cost with default PDF processing. Explicitly requesting `page_text` incurs text token charges.
- Data correction. DeepSeek Flash charges 0.225 USD per 1,000 successfully parsed PDF pages at upload, then bills input tokens on each reference. Grok 4.7 attachment searches cost 5 USD per 1,000 tool calls in addition to model tokens. No model rates changed.

## 2026-12-20

- Google now lists Gemini Carbon and Gemini Neon without the “4” in their display names. Their API IDs, comparison groups and rates are unchanged.
- Data correction. The Responses API bills top-level instructions at uncached rates on GPT-6.3 Astra and GPT-6.2 Sol. Across the tracked GPT models, overlapping writes use the longest selected lifetime per token. Upgrading a 30-minute entry costs a full 12-hour write.
- Data correction. Clarified mixed-duration cache billing for Claude and Qwen, and the lifetime set by the first Kimi K3.1 Pro write. Doubao Seed explicit storage defaults to 72 hours, with a seven-day maximum and no extension on hits.
- Data correction. Gemini Helium processes PDF page images by default and charges for extracted text tokens when requested.

## 2026-12-19

- Replaced Gemini 4 Hydrogen with Gemini Helium (`gemini-helium`) in the efficient tier after its December 18 release. Hydrogen remains available. Standard prices per million tokens remain 1.50 USD for input, 0.075 USD for cached input and 7.50 USD for output.
- Data correction. Recorded minimum cache sizes of 1,024 visible prefix tokens for GPT, 512 prompt tokens for Claude and 1,024 tokens for Qwen. Gemini implicit caching requires at least 4,096 input tokens and has no write surcharge or storage fee.
- Data correction. Kimi K3.1 Pro bills partial cache blocks at the regular input rate. Hits refresh the selected cache lifetime without a new write charge.
- Data correction. Distinguished free implicit storage from explicit storage for the five tracked Doubao Seed models. Ark charges 0.017 CNY per million explicitly cached tokens for each clock hour touched, including partial hours.

## 2026-12-18

- Data correction. Added missing GPT-6.3 Astra audio prices per million billed tokens. Above 272,000 input tokens, audio input costs 16 USD and cached audio input costs 0.80 USD. Audio cache writes for 30 minutes and 12 hours cost 10 and 20 USD in short contexts, or 20 and 40 USD in long contexts. The rates are unchanged.

## 2026-12-17

- Meta's free period for Muse Ember 1.1 ended on December 15 at 11:59 p.m. Pacific time. Standard input now costs 0.07 USD per 1M tokens, cached input costs 0.002 USD and output costs 0.35 USD at all context lengths.

## 2026-12-16

- Doubao Seed Evolving now accepts audio. Standard non-audio input fell from 6 to 3 CNY per 1M tokens, cached input from 1.20 to 0.15, and output from 30 to 15. Audio input costs 45 CNY per 1M tokens, or 2.25 on a cache hit. Cache storage remains 0.017 CNY per 1M tokens per hour.
- Replaced Doubao Seed 2.1 Turbo with 2.2 Turbo (`doubao-seed-2-2-turbo-261215`) in the tracked lineup. The context window grows from 256K to 1M tokens. The new model supports audio and uses the same standard rates as Evolving. Version 2.1 Turbo remains available.

## 2026-12-15

- Removed Gemini 4 Argon as a separate model. Google now routes `gemini-4-argon` requests to `gemini-4-carbon` at Carbon rates. Standard input, cached input and output remain 4.00, 0.20 and 20.00 USD per 1M tokens.

## 2026-12-12

- Replaced GPT-6.2 Astra with GPT-6.3 Astra in the flagship comparison group. Its 1.05M context window, standard text prices and both cache-write tiers carry over. Direct audio input uses 1,200 billed tokens per minute, at short-context rates of 8 USD per million for input and 0.40 USD per million for cached input.

## 2026-12-09

- Replaced Muse Ember 1.0 with Muse Ember 1.1 in the efficient execution tier. Standard input, cached input and output are free through December 15 at 11:59 p.m. Pacific time. Afterward the respective rates are 0.07, 0.002 and 0.35 USD per 1M tokens at all context lengths. Ember 1.0 remains available.
- Data correction. Removed direct PDF input from Kimi K2.6. Its chat request schema accepts text, image and video content. The Files API extracts PDF text for use in messages.

## 2026-12-07

- Data correction. Added direct PDF input for GLM-5V-Turbo. The official chat completions example passes a PDF URL to the model.

## 2026-12-06

- Data correction. Added the three Doubao Seed 2.0 Mini audio input and cache-hit tiers, and recorded temporarily free GLM-5V-Turbo cache storage.
- Data correction. Added Singapore International explicit cache creation, explicit read and implicit hit rates for Qwen3.7 Plus and Qwen3.8 Flash, including both discounted Plus context tiers.
- Data correction. Updated Doubao Evolving and 2.1 Pro context windows and recorded documented audio, visual or PDF inputs for the affected Doubao, GPT, DeepSeek, GLM, Qwen, MiMo and Muse models. Muse Spark 1.3 accepts audio with reduced response quality.

## 2026-12-04

- Replaced MiniMax M3 in the curated flagship slot with MiniMax M4. Standard input, cached-input, and output prices are 0.80, 0.05, and 3.10 USD per 1M tokens. MiniMax M3 remains available as a legacy model.

## 2026-12-03

- Replaced Zhipu GLM-5.3 in the curated flagship slot with GLM-5.4 after its pay-as-you-go API launch. GLM-5.4 adds image, video, and PDF input with a 1M-token context. Input/cache-hit/output rates are 8/2/28 CNY per 1M tokens, with cache storage temporarily free.

## 2026-12-01

- Google Gemini 4 Carbon and Gemini 4 Argon introductory pricing ended on November 30. Standard input, cached-input, and output prices doubled to 4.00, 0.20, and 20.00 USD per 1M tokens, respectively.

## 2026-11-25

- Added Gemini 4 Carbon to Non-China-Big and replaced Gemini 4 Argon with Gemini 4 Neon in Non-China-Daily. All tracked models and prices are carried forward.

## 2026-11-19

- Replaced GPT-6 Astra and GPT-6.1 Sol in the curated flagship/main tier slots with GPT-6.2 Astra and GPT-6.2 Sol. Astra standard short-context input/cached-input/output prices are now 8/0.40/40 USD per 1M tokens; Sol prices are unchanged. Separate cache writes and long-context tiers are preserved.
- Replaced Qwen3.8 Max with generally available Qwen4-Max at International input/output prices of 1.50/4.50 USD per 1M tokens, with multimodal input and explicit cache pricing.
- Added Gemini 4 Neon, generally available since November 18, at standard input/cached-input/output prices of 3.00/0.15/15.00 USD per 1M tokens. Neon supports a unified 1,048,576-token context and implicit caching.
- Rechecked all tracked providers; all other standard prices and models are carried forward unchanged. Superseded models remain offered by their providers.

## 2026-11-13

- Replaced Gemini 3.8 Flash in the curated efficient model slot with the generally available Gemini 4 Hydrogen, released on 2026-11-12 and recommended by Google as the upgrade from Flash. Standard input/cached-input/output prices are 1.50/0.075/7.50 USD per 1M tokens. Gemini 3.8 Flash remains available from Google.
- Hydrogen supports text/image/audio/video/PDF input and text output, with a unified 1,048,576-token input/output context window and implicit caching only; explicit cache storage no longer applies to this slot.
- Rechecked all tracked prices and curated lineups; all other models and prices are carried forward unchanged.

## 2026-11-11

- Added the generally available Gemini 4 Carbon flagship, released on 2026-11-10, alongside Gemini 4 Argon. Standard input/cached-input/output prices are 2.00/0.10/10.00 USD per 1M tokens through 2026-11-30, increasing to 4.00/0.20/20.00 USD on 2026-12-01.
- Carbon supports text/image/audio/video/PDF input and text output, with a unified 1,048,576-token input/output context window and implicit caching only. Existing comparison presets are unchanged.
- Rechecked all tracked prices and curated lineups; all existing models and prices are carried forward unchanged.

## 2026-11-10

- Replaced Fable 5.1 in the curated flagship slot with Fable 5.2, released on 2026-11-09. Input/output prices are 8/40 USD and 5-minute/1-hour cache-write/cached-input prices are 10/16/0.20 USD per 1M tokens, all 20% lower than the previous generation.
- Added Meta Muse Ember 1.0 as the efficient execution tier, with a 1,048,576-token context window and text/image/video/audio/PDF input. Standard input/cached-input/output prices are 0.10/0.004/0.50 USD per 1M tokens up to 200k input tokens and 0.30/0.012/1.50 USD above 200k, billed for the full request. Existing comparison presets are unchanged.
- Rechecked all other tracked prices and curated lineups; existing values are carried forward unchanged. Kimi K2 models remain available to existing users ahead of planned retirement at the end of December 2026.

## 2026-11-03

- Added Meta Muse Wonder 1.0 alongside Muse Spark 1.3. Standard input/cached-input/output prices are 4.00/0.20/20.00 USD per 1M tokens, with a 1,048,576-token context window and text/image/video/audio/PDF input. Existing comparison presets are unchanged.
- Replaced LongCat-2.0 in the curated flagship slot with the generally available LongCat-2.5, released on 2026-11-02. Limited-time input/cached-input/output prices remain 0.30/0.006/1.20 USD per 1M tokens, with a 1M-token context window and text/image/video input. Updated official source links after following the documentation migration.
- Rechecked the other tracked prices and curated lineups; existing values are carried forward unchanged. Kimi K2.6 and K2.7 Code remain available to existing users ahead of planned retirement at the end of December 2026.

## 2026-10-28

- Added GPT-6.1 Terra, released on 2026-10-26, alongside the existing OpenAI tiers. Standard input/cached-input/output prices are 1.00/0.05/5.00 USD per 1M tokens up to 272k input tokens and 2.00/0.10/7.50 USD above 272k.
- Recorded separate 30-minute/12-hour cache-write prices of 1.25/2.50 USD for short context and 2.50/5.00 USD for long context, with a 1.05M-token context window and text/image input. Existing comparison presets are unchanged.
- Rechecked the other tracked prices and curated lineups; all existing values are carried forward unchanged. LongCat official pricing was unreadable.

## 2026-10-24

- Replaced Kimi K3 in the curated flagship slot with Kimi K3.1 Pro. Input/cached-input/output prices are 2.00/0.20/10.00 USD per 1M tokens, with 5-minute/1-hour cache-write prices of 2.00/4.00 USD and a 1,048,576-token context window.
- Kimi K3 remains offered as the previous generation. Retained K2.6 and K2.7 Code ahead of their announced future retirement.
- Rechecked all tracked provider prices and curated lineups; all other values are unchanged. LongCat official pricing is readable again and confirms existing USD rates.

## 2026-10-21

- Added separate OpenAI 12-hour cache-write prices for GPT-6 Astra (25/50 USD), GPT-6.1 Sol (5/10 USD), and GPT-6 Luna (0.25/0.50 USD) per 1M tokens for short/long context. These are total write prices in the Responses API.
- Marked existing unchanged cache-write prices as the default 30-minute TTL; input, cached-input, and output prices are unchanged.
- Rechecked provider prices and curated lineups; carried LongCat forward because its official page was unreadable.

## 2026-10-20

- Added MiniMax M3.1 Flash, released on 2026-10-19, with flat input/cached-input/output prices of 0.15/0.015/0.60 USD per 1M tokens, a 1M-token context window, and text/image/video input. MiniMax M3 remains available and is retained.
- Rechecked existing provider prices and curated lineups; carried LongCat forward because its official page was unreadable.
- Updated the default USD/CNY rate to 6.69274 from ExchangeRate-API.

## 2026-10-14

- Replaced Gemini 3.1 Pro Preview in the curated Google flagship slot with the generally available Gemini 4 Argon. Standard input, implicit cached-input, and output prices are 2/0.10/10 USD per 1M tokens through 2026-11-30, increasing to 4/0.20/20 on 2026-12-01.
- Argon has a unified 1,048,576-token input/output context window and no explicit cache storage. Gemini 3.1 Pro Preview remains available from Google.
- Rechecked the other provider prices and curated lineups; carried LongCat forward because its official page was unreadable.
- Updated the default USD/CNY rate to 6.70582 from ExchangeRate-API.

## 2026-10-09

- Reduced Claude Sonnet 5.5 cache-read pricing from 0.20 to 0.10 USD per 1M tokens; other token prices are unchanged.
- Replaced Meta Muse Spark 1.1 with Muse Spark 1.3, the latest recommended Standard-tier version; token prices and context window are unchanged. Audio understanding is not fully supported in 1.3.
- Rechecked the other requested provider prices and curated lineups; carried LongCat forward because its official page was unreadable.
- Updated the default USD/CNY rate to 6.712457 from ExchangeRate-API.

## 2026-10-08

- Replaced Claude Haiku 4.5 with Claude Haiku 5.5, the current small model tier. The context window increases from 200k to 1M tokens, with new standard price tiers for prompts up to 100k tokens and over 100k tokens.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other verified changes.
- Updated the default USD/CNY rate to 6.711932 from ExchangeRate-API.

## 2026-10-07

- Updated DeepSeek's pricing conditions to reflect that Chinese public holidays are off-peak all day; numeric prices and model lineup are unchanged.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other verified changes.
- Updated the default USD/CNY rate to 6.714466 from ExchangeRate-API.

## 2026-09-30

- Replaced OpenAI GPT-6 Sol with GPT-6.1 Sol. Standard cached-input prices decreased from 0.20/0.40 to 0.10/0.20 USD per 1M tokens for short/long context; input, cache-write, output, and context-window values are unchanged.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other verified changes.
- Updated the default USD/CNY rate to 6.721579 from ExchangeRate-API.

## 2026-09-29

- Replaced legacy Claude Sonnet 5 with the current Claude Sonnet 5.5 tier. Standard input, 5-minute cache-write, 1-hour cache-write, cache-read, and output prices remain 2/2.5/4/0.2/10 USD per 1M tokens.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other verified changes.
- Updated the default USD/CNY rate to 6.719488 from ExchangeRate-API.

## 2026-09-23

- Replaced OpenAI GPT-5.6 Sol, GPT-5.6 Terra, and GPT-5.6 Luna with the current GPT-6 Sol and GPT-6 Luna flagship tiers. GPT-6 Sol standard short-/long-context input, cached-input, cache-write, and output prices are 2/0.2/2.5/10 and 4/0.4/5/15 USD per 1M tokens; GPT-6 Luna prices are 0.1/0.01/0.125/0.5 and 0.2/0.02/0.25/0.75 USD.
- Replaced Anthropic Claude Opus 5 with Claude Opus 5.5. Standard input, 5-minute cache-write, 1-hour cache-write, cache-read, and output prices decreased to 4/5/8/0.2/20 USD per 1M tokens.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other verified changes.
- Updated the default USD/CNY rate to 6.710202 from ExchangeRate-API.

## 2026-09-22

- Replaced xAI Grok 4.6 with Grok 4.7, the current frontier model; its 500k context window and standard short-/long-context prices are unchanged.
- Replaced ByteDance Doubao Seed 2.0 Lite with Doubao Seed 2.1 Lite, which expands the context window to 1M tokens and adds standard audio input/cache-hit pricing alongside its non-audio rates.
- Replaced Xiaomi MiMo V2.5 Pro and MiMo V2.5 with MiMo V2.6 Pro and MiMo V2.6 Flash at unchanged overseas real-time prices; the V2.5 models are scheduled for deprecation on 2026-10-21.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other verified changes.
- Updated the default USD/CNY rate to 6.704712 from ExchangeRate-API.

## 2026-09-20

- Added Kimi K3 cache-write pricing from the current official table: 3 USD per 1M tokens for the 5-minute TTL and 6 USD per 1M tokens for the 1-hour TTL. Existing cached-input, uncached-input, and output prices are unchanged.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other verified changes.
- Updated the default USD/CNY rate to 6.714087 from ExchangeRate-API.

## 2026-09-11

- Replaced retired DeepSeek V4 Flash with V4.1 Flash, which adds image input support. Off-peak/peak cache-miss prices decreased to 0.15/0.30 USD, cache-hit prices to 0.003/0.006 USD, and output prices to 0.60/1.20 USD per 1M tokens. V4 Pro remains available until its announced September 14 retirement.
- Updated DeepSeek's pricing conditions to the current official schedule: peak hours are 01:00-04:00 and 06:00-10:00 UTC, Monday through Friday; all other hours are off-peak.
- Removed Zhipu GLM-5-Turbo, which is no longer offered on the official pricing page. Rechecked all other requested provider prices and curated lineups; no other verified changes. Kimi's official index still lists K3, K2.7 Code, and K2.6, but its fetched per-model pages did not expose pricing rows.
- Updated the default USD/CNY rate to 6.725515 from ExchangeRate-API.

## 2026-09-10

- Updated Zhipu GLM-5.3-Flash after its limited-time 50% discount ended: standard prices are now 0.8 CNY input, 0.23 CNY cache hit, and 2.8 CNY output per 1M tokens; cache storage remains temporarily free.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other verified changes. Kimi's official index still lists K3, K2.7 Code, and K2.6, but its fetched per-model pages did not expose pricing rows. DeepSeek's official page exposed the current V4 aliases but not its pricing rows, so those prices were carried forward unchanged.
- Updated the default USD/CNY rate to 6.72825 from ExchangeRate-API.

## 2026-09-05

- Same-day follow-up: added OpenAI GPT-6 Astra with a 1.05M context window and standard input/cached-input/cache-write/output prices of 10/1/12.5/50 USD per 1M tokens through 272k input tokens and 20/2/25/75 above that threshold, applying to the full request. The fetched model page no longer displays the limited-access rollout notice. GPT-5.6 Sol, Terra, and Luna remain listed and are retained.
- Added Zhipu GLM-5.3-Flash, a generally available 1M-context multimodal model, at its limited-time standard prices of 0.4 CNY input, 0.115 CNY cache hit, free cache storage, and 1.4 CNY output per 1M tokens.
- The morning audit rechecked all other requested provider prices and curated lineups against their official pages; no other verified changes at that time. OpenAI GPT-6 Astra was initially excluded due to its limited-access rollout notice, then added in the same-day follow-up above. Kimi's official index still lists K3, K2.7 Code, and K2.6, but its fetched per-model pages did not expose pricing rows, so those prices were carried forward unchanged.
- Updated the default USD/CNY rate to 6.73552 from ExchangeRate-API.

## 2026-09-03

- Replaced Google Gemini 3.7 Flash with the generally available Gemini 3.8 Flash, now listed as Google's most intelligent Flash model; the 1M context window and introductory standard pricing through 2026-12-31 are unchanged.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other verified changes. Kimi's official index still lists K3, K2.7 Code, and K2.6, but its fetched per-model pages did not expose pricing rows, so those prices were carried forward unchanged.
- Updated the default USD/CNY rate to 6.736913 from ExchangeRate-API.

## 2026-09-02

- Replaced Anthropic Claude Fable 5 with the active latest Claude Fable 5.1; input, cache-write, and output prices are unchanged, while cache reads decreased from 1.00 USD to 0.25 USD per 1M tokens.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other verified changes. Kimi's official index still lists K3, K2.7 Code, and K2.6, but its fetched per-model pages did not expose pricing rows, so those prices were carried forward unchanged.
- Updated the default USD/CNY rate to 6.736206 from ExchangeRate-API.

## 2026-08-28

- Replaced Alibaba Qwen3.7 Flash with the generally available Qwen3.8 Flash; International standard pricing is 0.15 USD input and 0.47 USD output per 1M tokens for prompts up to 1M tokens.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other verified changes. Kimi's official index still lists K3, K2.7 Code, and K2.6.
- Updated the default USD/CNY rate to 6.737816 from ExchangeRate-API.

## 2026-08-23

- Applied DeepSeek's peak/off-peak schedule change: off-peak rates now apply all day Saturday and Sunday (Beijing Time); weekday peak hours remain 01:00-04:00 and 06:00-10:00 UTC. Numeric rates and the V4 Flash/Pro lineup are unchanged.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other changes. Kimi's fetched per-model pages did not expose pricing rows, so those prices were carried forward unchanged; its official index still lists K3, K2.7 Code, and K2.6.

## 2026-08-22

- Applied OpenAI GPT-5.6 Sol promotional standard pricing, available at least through 2026-11-21: short-context input/cached-input/cache-write/output prices are now 4/0.4/5/20 USD per 1M tokens, and long-context prices are now 8/0.8/10/30.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other changes. DeepSeek's official page exposed its current lineup but not its pricing table, and Kimi's fetched per-model pages did not expose pricing rows, so those prices were carried forward unchanged; Kimi's official index still lists K3, K2.7 Code, and K2.6.
- Updated the default USD/CNY rate to 6.739393 from ExchangeRate-API.

## 2026-08-20

- Replaced Zhipu GLM-5.2 with the newly listed GLM-5.3 flagship; the 1M context window and 8 CNY input, 2 CNY cache-hit, and 28 CNY output prices per 1M tokens are unchanged.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other changes. DeepSeek's official page timed out during both fetch attempts, and Kimi's fetched per-model pages did not expose pricing rows, so those prices were carried forward unchanged; Kimi's official index still lists K3, K2.7 Code, and K2.6.

## 2026-08-17

- Applied DeepSeek V4 Flash and V4 Pro peak/off-peak pricing. Peak hours are 01:00-04:00 and 06:00-10:00 UTC; all other hours use the half-price off-peak rates.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other changes. Kimi's per-model pages omitted pricing rows, and Volcengine redirected to a table-less documentation shell, so those prices were carried forward unchanged.
- Updated the default USD/CNY rate to 6.760612 from ExchangeRate-API.

## 2026-08-14

- Claude Sonnet 5's existing 2 / 2.50 / 4 / 0.20 / 10 USD per 1M token rates are now permanent; removed the obsolete conditions for the canceled 2026-09-01 increase.
- DeepSeek announced peak/off-peak pricing effective 2026-08-16 16:00 UTC; current prices remain unchanged in this snapshot.
- Replaced Google Gemini 3.6 Flash with the generally available Gemini 3.7 Flash. Introductory pricing through 2026-12-31 is 0.75 input, 0.075 cache read, 0.50 cache storage per hour, and 3.75 output USD per 1M tokens; rates double on 2027-01-01.

## 2026-08-13

- Replaced xAI Grok 4.5 with Grok 4.6, the current frontier model; input/output pricing and the 500k context window are unchanged, while cached-input pricing is 0.50 USD per 1M tokens through 200k input tokens and 1.00 USD above 200k.
- Removed the stale historical quarter-price note from DeepSeek V4 Pro; current cache-hit, cache-miss, and output prices are unchanged.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other changes. Kimi's official index still lists K3, K2.7 Code, and K2.6, but its fetched per-model pages did not expose pricing rows, so those prices were carried forward unchanged.
- Updated the default USD/CNY rate to 6.758618 from ExchangeRate-API.

## 2026-08-12

- Removed OpenAI GPT-5.5 Pro (gpt-5.5-pro), which is no longer listed on the official pricing or model catalog pages; the current frontier lineup is GPT-5.6 Sol, Terra, and Luna.
- Rechecked all other requested provider prices and curated lineups against their official pages; no other changes.
- Updated the default USD/CNY rate to 6.755367 from ExchangeRate-API.

## 2026-08-04

- Replaced Alibaba Qwen3.7 Max with the generally available Qwen3.8 Max; International standard input/output pricing is 2/6 USD per 1M tokens.
- Rechecked all other tracked provider prices and curated lineups against their official pages; no other changes. Meta's official documentation was region-blocked, so its values were carried forward unchanged.
- Updated the default USD/CNY rate to 6.759763 from ExchangeRate-API.

## 2026-07-31

- Reduced OpenAI GPT-5.6 Terra standard input/cached-input/cache-write/output pricing from 2.5/0.25/3.125/15 to 2/0.2/2.5/12 USD per 1M tokens through 272k input tokens and from 5/0.5/6.25/22.5 to 4/0.4/5/18 above 272k.
- Reduced OpenAI GPT-5.6 Luna standard input/cached-input/cache-write/output pricing from 1/0.1/1.25/6 to 0.2/0.02/0.25/1.2 USD per 1M tokens through 272k input tokens and from 2/0.2/2.5/9 to 0.4/0.04/0.5/1.8 above 272k.
- Rechecked all other tracked provider prices and curated lineups against their official pages; no other changes. Meta's official documentation was unreadable, so its values were carried forward unchanged.
- Updated the default USD/CNY rate to 6.773647 from ExchangeRate-API.

## 2026-07-26

- Replaced Alibaba Qwen3.6 Flash with the generally available Qwen3.7 Flash; International standard input/output pricing is 0.03/0.13 USD per 1M tokens through 32k, 0.10/0.40 above 32k through 256k, and 0.20/0.80 above 256k through 1M.
- Rechecked all other requested providers against their official pricing pages; no other tracked price or curated lineup changes. Kimi's pricing index still lists Kimi K3, K2.7 Code, and K2.6, but its fetched per-model pages did not expose pricing table rows, so those prices were carried forward unchanged.
- Updated the default USD/CNY rate to 6.781903 from ExchangeRate-API.

## 2026-07-25

- Replaced Anthropic Claude Opus 4.8 with the generally available Claude Opus 5, its official successor; the 1M context window and standard input, cache-write, cache-read, and output prices are unchanged.
- Rechecked all other requested providers against their official pricing pages; no other tracked price or curated lineup changes.
- Updated the default USD/CNY rate to 6.783033 from ExchangeRate-API.

## 2026-07-22

- Replaced Google Gemini 3.5 Flash with the generally available Gemini 3.6 Flash; input, cache-read, and cache-storage prices are unchanged, while output pricing decreased from 9.00 to 7.50 USD per 1M tokens.
- Rechecked all other requested providers against their official pricing pages; no other tracked price or curated lineup changes.
- Updated the default USD/CNY rate to 6.778084 from ExchangeRate-API.

## 2026-07-19

- Reduced xAI Grok 4.5 cached-input pricing from 0.50 to 0.30 USD per 1M tokens through 200k input tokens and from 1.00 to 0.60 USD above 200k tokens; input and output prices are unchanged.
- Rechecked all other requested providers against their official pricing pages; no other tracked price or curated lineup changes. Kimi's pricing index still lists Kimi K3, K2.7 Code, and K2.6, but its fetched per-model pages did not expose pricing table rows, so those prices were carried forward unchanged.
- Updated the default USD/CNY rate to 6.784582 from ExchangeRate-API.

## 2026-07-17

- Added Kimi K3 (kimi-k3), Kimi's new flagship model for long-horizon coding and knowledge work: 1,048,576-token context, text/image/video input, input cache miss 3, cache hit 0.30, and output 15 USD per 1M tokens.
- Kept Kimi K2.6 and K2.7 Code; both remain available on the official pricing index with unchanged prices.
- Rechecked all other tracked providers against their official pricing pages; no other tracked price or lineup changes. Meta's Model API documentation was region-blocked, so its values were carried forward unchanged.
- Updated the default USD/CNY rate to 6.778295 from ExchangeRate-API.

## 2026-07-16

- Applied Alibaba Qwen3.7 Max's official limited-time 50% discount: input 1.25 and output 3.75 USD per 1M tokens (list prices: 2.5 / 7.5).
- Applied Alibaba Qwen3.7 Plus's official limited-time 20% discount: input/output 0.32/1.28 USD through 256k tokens and 0.96/3.84 USD above 256k through 1M tokens (list prices: 0.4/1.6 and 1.2/4.8).
- Rechecked all other tracked provider prices and lineups against their official pages; no other changes.
- Updated the default USD/CNY rate to 6.782028 from ExchangeRate-API.

## 2026-07-15

- Added xAI Grok 4.5 higher-context pricing for requests above 200k tokens: input 4, cache hit 1, and output 12 USD per 1M tokens. The existing input 2, cache hit 0.50, and output 6 USD rates now apply through 200k tokens.
- Rechecked OpenAI, Anthropic, Google, DeepSeek, Zhipu, Alibaba, ByteDance, Kimi, MiniMax, and Xiaomi against their official pricing pages; no tracked price or lineup changes.

## 2026-07-10

- Replaced OpenAI GPT-5.5 with the GPT-5.6 standard family now listed on the official OpenAI pricing and models pages. All three GPT-5.6 standard models have a 1.05M context window:
  - GPT-5.6 Sol (gpt-5.6-sol): short-context input 5, cache hit 0.50, cache write 6.25, output 30 USD per 1M tokens; long-context input 10, cache hit 1, cache write 12.50, output 45 USD per 1M tokens.
  - GPT-5.6 Terra (gpt-5.6-terra): short-context input 2.5, cache hit 0.25, cache write 3.125, output 15 USD per 1M tokens; long-context input 5, cache hit 0.50, cache write 6.25, output 22.5 USD per 1M tokens.
  - GPT-5.6 Luna (gpt-5.6-luna): short-context input 1, cache hit 0.10, cache write 1.25, output 6 USD per 1M tokens; long-context input 2, cache hit 0.20, cache write 2.5, output 9 USD per 1M tokens.
- Added Meta Muse Spark 1.1 (muse-spark-1.1), now available in public preview on Meta Model API with a 1,048,576-token context window: input 1.25, cached input 0.15, and output 4.25 USD per 1M tokens.
- Rechecked Anthropic, Google, DeepSeek, xAI, Zhipu, Alibaba, ByteDance, Kimi, MiniMax, Xiaomi, and LongCat against their official pricing pages; no other tracked price or lineup changes.
- Updated the default USD/CNY rate to 6.810223 from ExchangeRate-API.

## 2026-07-09

- Replaced xAI Grok 4.3 with Grok 4.5 (grok-4.5), now listed on the official xAI pricing page as the newest Grok flagship: 500k context, input 2, cache hit 0.50, output 6 USD per 1M tokens.
- Rechecked OpenAI, Anthropic, Google, DeepSeek, Zhipu, Alibaba, ByteDance, Kimi, MiniMax, Xiaomi, and LongCat against their official pricing pages; no other tracked price or lineup changes.
- Updated the default USD/CNY rate to 6.801883 from ExchangeRate-API.

## 2026-07-07

- Added Zhipu GLM-5V-Turbo (glm-5v-turbo), a new multimodal GLM-5 Turbo variant listed on the official BigModel pricing page: text/image/video input, 200k context, input 5/7 CNY, cache hit 1.2/1.8 CNY, and output 22/26 CNY per 1M tokens for input <32k / >=32k.
- Rechecked OpenAI, Anthropic, Google, DeepSeek, xAI, Alibaba, ByteDance, Kimi, MiniMax, Xiaomi, and LongCat against their official pricing pages; no other tracked price or lineup changes.
- Updated the default USD/CNY rate to 6.785482 from ExchangeRate-API.

## 2026-07-02

- Added Zhipu GLM-5-Turbo cache-hit pricing from the official BigModel pay-as-you-go table: 1.2 CNY per 1M tokens for input <32k and 1.8 CNY per 1M tokens for input >=32k. Input and output prices are unchanged.
- Rechecked OpenAI, Anthropic, Google, DeepSeek, xAI, Alibaba, ByteDance, Kimi, MiniMax, Xiaomi, and LongCat against their official pricing pages; no tracked price or lineup changes.
- Updated the default USD/CNY rate to 6.796501 from ExchangeRate-API.

## 2026-07-01

- Replaced Claude Sonnet 4.6 with Claude Sonnet 5 (claude-sonnet-5), now generally available on the official pricing page. Current promotional pricing through 2026-08-31: input 2, 5m cache write 2.5, 1h cache write 4, cache hit 0.20, output 10 USD per 1M tokens; the official table lists 2026-09-01 prices as 3 / 3.75 / 6 / 0.30 / 15.
- Rechecked OpenAI, Google, DeepSeek, xAI, Zhipu, Alibaba, ByteDance, Kimi, MiniMax, Xiaomi, and LongCat against their official pricing pages; no other tracked price or lineup changes.
- Updated the default USD/CNY rate timestamp from ExchangeRate-API; the rate remains 6.804421.

## 2026-06-30

- Added Meituan LongCat-2.0 (longcat-2.0), currently the only LongCat API pay-as-you-go model listed on the official LongCat pricing page: input cache miss 0.30, cache hit 0.006, output 1.20 USD per 1M tokens at the limited-time discounted rate (official list prices: 0.75 / 0.015 / 2.95), with a 1M context window.
- Added ByteDance's Doubao Seed Evolving (doubao-seed-evolving), a generally available Seed 2.1 Evolving model ID that calls the strongest version and currently maps to Seed 2.1 Pro. Standard Volcengine Ark pay-as-you-go pricing: input 6, cache hit 1.2, cache storage 0.017 CNY/1M/hour, output 30 CNY per 1M tokens.
- Left Doubao Seed 2.1 Pro, Seed 2.1 Turbo, Seed 2.0 Lite, and Seed 2.0 Mini in place; their standard pay-as-you-go prices are unchanged.
- Rechecked OpenAI, Anthropic, Google, DeepSeek, xAI, Zhipu, Alibaba, Kimi, MiniMax, and Xiaomi against their official pricing pages; no other tracked price or lineup changes.
- Updated the default USD/CNY rate to 6.804421 from ExchangeRate-API.

## 2026-06-23

- ByteDance launched the new-generation Doubao Seed 2.1 series on the Volcengine Ark standard pay-as-you-go (标准按量付费) table. Added two models (256k context window, text/image/video understanding, no audio):
  - Doubao Seed 2.1 Pro (doubao-seed-2.1-pro): new flagship Coding & Agent model. Single 0-256k tier: input 6, cache hit 1.2, cache storage 0.017 CNY/1M/hour, output 30 CNY per 1M tokens.
  - Doubao Seed 2.1 Turbo (doubao-seed-2.1-turbo): scaled-production tier. Input 3, cache hit 0.6, cache storage 0.017 CNY/1M/hour, output 15 CNY per 1M tokens.
- Removed Doubao Seed 2.0 Pro (doubao-seed-2.0-pro), superseded by Seed 2.1 Pro as the flagship (Seed 2.0 is now the previous generation). Kept Doubao Seed 2.0 Lite and Mini (still GA on the page, prices unchanged, no Seed 2.1 lite/mini equivalent yet).
- Rechecked OpenAI, Anthropic, Google, DeepSeek, xAI, Zhipu, Alibaba, Kimi, MiniMax, and Xiaomi against their official pricing pages; no other tracked price or lineup changes (no GPT-5.6/6; Claude Mythos 5 still limited-availability; no Gemini 3.6/4.x; no Qwen3.8/Qwen3.7 Flash).
- Updated the default USD/CNY rate to 6.786919 from ExchangeRate-API.

## 2026-06-17

- Added Zhipu's GLM-5.2 (glm-5.2), its new long-task flagship, now listed on the official BigModel pay-as-you-go pricing page (previously subscription-only). Text model, 1M context window: input 8, output 28, cache hit 2 CNY per 1M tokens (single 0-1M tier; cache storage limited-time free).
- Left GLM-5.1 and GLM-5-Turbo in place; both are still offered on the pay-as-you-go page with unchanged prices.
- Rechecked OpenAI, Anthropic, Google, DeepSeek, xAI, Alibaba, ByteDance, Kimi, MiniMax, and Xiaomi against their official pricing pages; no other tracked price or lineup changes (Anthropic's Claude Mythos 5 is still limited-availability; no Qwen3.8/Qwen3.7 Flash; no Gemini 3.6/4.x).
- Updated the default USD/CNY rate to 6.769763 from ExchangeRate-API.

## 2026-06-15

- Refreshed Alibaba's Qwen flagship lineup to its current generation; prior snapshots had fallen behind and missed the 3.6/3.7 releases. All three now have a 1M context window (USD International pay-as-you-go pricing from the official Model Studio table):
  - Qwen3 Max -> Qwen3.7 Max (qwen3.7-max, = qwen3.7-max-2026-05-20): input 2.5, output 7.5 per 1M tokens (single 0-1M tier), text-only.
  - Qwen3.5 Plus -> Qwen3.7 Plus (qwen3.7-plus, = qwen3.7-plus-2026-05-26): input 0.4 / output 1.6 (<=256K), input 1.2 / output 4.8 (256K-1M), text/image/video.
  - Qwen3.5 Flash -> Qwen3.6 Flash (qwen3.6-flash, = qwen3.6-flash-2026-04-16): input 0.25 / output 1.5 (<=256K), input 1 / output 4 (256K-1M), text/image/video. No Qwen3.7 Flash exists yet.
- Did not add Anthropic's Claude Mythos 5 (still limited-availability, not generally available) or Zhipu's GLM-5.2 (still not on the pay-as-you-go page).
- Rechecked OpenAI, Anthropic, Google, DeepSeek, xAI, Zhipu, ByteDance, Kimi, MiniMax, and Xiaomi against their official pricing pages; no other tracked price or lineup changes.
- Updated the default USD/CNY rate to 6.769141 from ExchangeRate-API.

## 2026-06-12

- Added Kimi K2.7 Code (kimi-k2.7-code), the newest model in Kimi's K2 line, generally available on the Kimi platform: input cache miss 0.95, input cache hit 0.19, output 4 USD per 1M tokens, 262k context, text/image/video input.
- Left Kimi K2.6 in place; it is still offered on the official pricing docs.
- Rechecked OpenAI, Anthropic, Google, DeepSeek, xAI, Zhipu, Alibaba, ByteDance, MiniMax, and Xiaomi against their official pricing pages; no other tracked price or lineup changes.
- Updated the default USD/CNY rate to 6.787632 from ExchangeRate-API.

## 2026-06-10

- Added Claude Fable 5 (claude-fable-5), Anthropic's new most-capable widely released model, generally available on the Claude API from 2026-06-09: input 10, 5m cache write 12.5, 1h cache write 20, cache hit 1, output 50 USD per 1M tokens, 1M context, text+image input.
- Did not track Claude Mythos 5, which Anthropic announced the same day but offers only as invitation-only (Project Glasswing, not generally available).
- Rechecked OpenAI, Google, DeepSeek, xAI, Zhipu, Alibaba, ByteDance, Kimi, MiniMax, and Xiaomi against their official pricing pages; no other tracked price or lineup changes.
- Updated the default USD/CNY rate to 6.785295 from ExchangeRate-API.

## 2026-06-09

- Corrected MiMo V2.5 input modalities to text, image, audio, and video; Xiaomi's official documentation describes V2.5 as natively multimodal (the successor to MiMo-V2-Omni).
- Left MiMo V2.5 Pro unchanged as text-only, matching its role as the long-range reasoning model.
- No price changes; this is a metadata correction only.

## 2026-06-08

- Updated MiniMax M3 pricing for input above 512k tokens: input 1.2 to 0.6, output 4.8 to 2.4, and prompt-cache read 0.24 to 0.12 USD per 1M tokens, as the official page now applies the permanent 50% discount to this tier.
- Left the MiniMax M3 input-at-or-below-512k tier unchanged (0.3/1.2/0.06); its discount is now noted as permanent.
- Rechecked OpenAI, Anthropic, Google, DeepSeek, xAI, Zhipu, Alibaba, ByteDance, Kimi, and Xiaomi against their official pricing pages; no other tracked price changes were applied.
- Updated the default USD/CNY rate to 6.793402 from ExchangeRate-API.

## 2026-06-01

- Added a new pricing snapshot for MiniMax M3 with 1M context support.
- Replaced MiniMax M2.7 and M2.7 Highspeed in the latest snapshot.
- Added MiniMax M3 pricing tiers for input at or below 512k tokens and input above 512k tokens.
- Updated DeepSeek V4 Pro notes from promotion pricing to official post-promotion pricing; token prices are unchanged.
- Expanded Doubao Seed 2.0 Pro, Lite, and Mini into official input-length pricing tiers.
- Updated the default USD/CNY rate to 6.772555 from ExchangeRate-API.

## 2026-05-29

- Added a new pricing snapshot for Claude Opus 4.8 and kept the 2026-05-28 snapshot with Claude Opus 4.7.
- Rechecked tracked standard token pricing sources; no other tracked price changes were applied.
- Updated the default USD/CNY rate to 6.791862 from ExchangeRate-API.

## 2026-05-28

- Refreshed the active pricing snapshot date and source access dates.
- Updated the default USD/CNY rate to 6.793906 from ExchangeRate-API.
- Filled the missing GPT-5.5 Pro long-context pricing rows from the OpenAI pricing page.

## 2026-05-27

- Initial dataset with date-versioned pricing records.
- Added structured pricing items for input, output, cache read, cache write, context tiers, and provider-specific currencies.
- Added official source URLs for each model price record.
