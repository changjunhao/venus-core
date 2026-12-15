# venus-core

**AI Photography Evaluation Engine** — A multi-agent adversarial evaluation system for professional photography scoring.

[English](./README.md) | [中文](./README.zh-CN.md)

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](./LICENSE)
[![npm](https://img.shields.io/npm/v/@theogony/venus-core)](https://www.npmjs.com/package/@theogony/venus-core)
[![npm downloads](https://img.shields.io/npm/dm/@theogony/venus-core)](https://www.npmjs.com/package/@theogony/venus-core)
[![JSR](https://jsr.io/badges/@theogony/venus-core)](https://jsr.io/@theogony/venus-core)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.x-3178C6.svg)](https://www.typescriptlang.org/)

---

## Overview

Venus Core implements a **four-round adversarial evaluation pipeline** for professional photography assessment:

```mermaid
graph LR
    A[Genre Detection] --> B[Proposer]
    B --> C[Critic]
    C -->|severity=HIGH| D[Revision]
    C -->|severity≠HIGH| E[Arbiter]
    D --> E
    E --> F[Evaluation Result]
```

| Round | Agent                        | Role                                                                           |
| ----: | ---------------------------- | ------------------------------------------------------------------------------ |
|     0 | Genre Detector               | Auto-detects the photography genre via VLM (optional)                          |
|     1 | **Proposer**                 | Analyzes the image and produces an initial score with per-dimension breakdowns |
|     2 | **Critic**                   | Challenges the proposal, identifying scoring biases and errors                 |
|     3 | **Revision** _(conditional)_ | If the critique severity is `HIGH`, the proposer revises its assessment        |
|     4 | **Arbiter**                  | Makes the final ruling, synthesizing all preceding evidence                    |

The engine supports **8 photography genres**, each with genre-specific scoring dimensions, scene subtypes, and professional evaluation standards. The same pipeline also powers **group evaluation** over 2 to 10 images at once.

## Features

- **Multi-Agent Adversarial Pipeline** — Proposer → Critic → Revision → Arbiter ensures robust, bias-mitigated scoring
- **8 Photography Genres** — Portrait, Landscape, Documentary, Fine Art, Commercial, Architecture, Nature, Sports
- **Multi-Model Routing** — Per-agent model selection and per-agent custom LLM providers
- **Multi-Provider Reasoning** — Auto-adapts reasoning params to Qwen (DashScope), Kimi (Moonshot), Xiaomi MIMO, StepFun, MiniMax, Doubao (Volcano Ark), Baidu Qianfan (ERNIE), Zhipu (BigModel), Grok (xAI), Gemini, DeepSeek, and OpenRouter
- **OpenAI Responses API** — First-class `/v1/responses` provider for reasoning models (o-series, GPT-5) with strict JSON Schema structured output; auto-adapts to Doubao (Volcano Ark), Xiaomi MiMo, and DeepSeek Responses endpoints (including the `deepseek-v4-flash-vision-exp` vision model, with per-endpoint structured-output degradation)
- **Native Anthropic & Gemini Providers** — Claude Messages API with extended thinking and Google Gemini Interactions API, both with strict JSON Schema structured output; the Anthropic provider also drives DashScope and Zhipu Anthropic-compatible endpoints out of the box
- **Structured Output Modes** — Both modes validate output locally with Zod: `json_schema` requests strict output in a single agent attempt; `json_object` adds automatic repair attempts
- **Dual Evaluation API** — `evaluate()` returns a Promise with the complete result; `evaluateStream()` provides SSE-ready streaming
- **End-to-End Cancellation** — Per-request `AbortSignal` support across single-image/group evaluation, agents, and all built-in providers; adapters propagate client disconnects and streams support early termination
- **Group Evaluation** — Score 2 to 10 images in one run with `evaluateGroup()` / `evaluateGroupStream()`: `joint` mode judges them as a single series, `compare` mode ranks them against each other, and `includePerImage` toggles per-image details at the schema level to save tokens
- **Streaming Granularity** — Two streaming modes: `values` (milestone events only) and `updates` (real-time reasoning + JSON partials)
- **Context Extension** — Rich `EvaluationContext` with EXIF metadata, user notes, and custom data with genre-aware injection depth
- **Event System** — `onEvent` callback for real-time observability into each pipeline stage
- **Web Framework Adapters** — First-class Hono, Express, and Nitro (h3) integration with shared Zod validation and lifecycle hooks
- **Chain-of-Thought** — Per-agent reasoning effort and token budget with cross-provider auto-adaptation
- **Dynamic Zod Schemas** — Per-genre schema generation with caching for input and output validation
- **Structured Errors** — Fine-grained error hierarchy with provider-level error codes
- **Full TypeScript** — Complete type definitions for all public APIs

## Quick Start

```bash
npm install @theogony/venus-core
# or
bun add @theogony/venus-core
# or (Deno)
deno add jsr:@theogony/venus-core
```

```ts
import { createVenusEngine, createOpenAIChatProvider } from '@theogony/venus-core';

const engine = createVenusEngine({
  provider: createOpenAIChatProvider({
    baseURL: 'https://dashscope.aliyuncs.com/compatible-mode/v1',
    apiKey: process.env.API_KEY!,
  }),
  defaultModel: '<your-model>',
});

const result = await engine.evaluate('https://example.com/photo.jpg');
console.log(result.totalScore); // 8.2
console.log(result.genre); // 'landscape'
console.log(result.dimensions); // { composition_depth: 8.5, ... }
console.log(result.critique); // Detailed textual critique
console.log(result.suggestions); // ['Improve ...', 'Consider ...']
console.log(result.arbitrationNotes.sceneTypeRuling); // Scene-type ruling
console.log(result.arbitrationNotes.decisions); // Structured arbitration decisions
console.log(result.arbitrationNotes.finalRationale); // Final rationale
```

You can also stream evaluation progress for real-time updates:

```ts
for await (const event of engine.evaluateStream('https://example.com/photo.jpg')) {
  switch (event.type) {
    case 'genre_detected':
      console.log('Detected:', event.data.genre);
      break;
    case 'evaluation_complete':
      console.log('Score:', event.data.totalScore); // 8.2
      break;
  }
}
```

To evaluate a set of 2 to 10 images, use `evaluateGroup()` with either group mode. The result is a discriminated union narrowed by `mode`:

```ts
const images = [
  'https://example.com/photo-1.jpg',
  'https://example.com/photo-2.jpg',
  'https://example.com/photo-3.jpg',
];

// 'joint' — judge the images as one series
const joint = await engine.evaluateGroup(images, 'joint');
if (joint.mode === 'joint') {
  console.log(joint.totalScore); // 8.4
  console.log(joint.groupAnalysis); // Narrative and consistency across the set
}

// 'compare' — rank the images against each other
const compare = await engine.evaluateGroup(images, 'compare', { includePerImage: true });
if (compare.mode === 'compare') {
  console.log(compare.ranking); // [{ index: 2, rank: 1, score: 8.8, rationale: '...' }, ...]
  console.log(compare.perImage); // Per-image details, only present with includePerImage
}
```

Both group modes expose `suggestions` as `string[]` and `arbitrationNotes` as the same structured object shown in the single-image example.

`index` always refers to the 0-based position in the input array, so results map back to the original order.

### Cancelling an Evaluation

Pass cancellation options as the fourth argument to `evaluate()`; the other three evaluation methods accept `signal` in their existing options object:

```ts
import { isAbortError } from '@theogony/venus-core';

const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), 30_000);

try {
  const result = await engine.evaluate('https://example.com/photo.jpg', undefined, undefined, {
    signal: controller.signal,
  });
  console.log(result.totalScore);
} catch (error) {
  if (!isAbortError(error)) throw error;
} finally {
  clearTimeout(timer);
}
```

Call `controller.abort()` to stop an active request. In streaming evaluations, signal cancellation rejects iteration with `AbortError`; it does not emit an `error` or completion event. Breaking out of `for await` also cancels unfinished work. Custom providers and hooks must forward the signal to their I/O. See the [cancellation guide](./docs/en/usage-guide.md#end-to-end-cancellation) for streaming, group, and HTTP examples.

---

## Documentation

| Document                                    | Description                                                                           |
| ------------------------------------------- | ------------------------------------------------------------------------------------- |
| [API Reference](./docs/en/api-reference.md) | Complete type signatures for engine, providers, schemas, and errors                   |
| [Usage Guide](./docs/en/usage-guide.md)     | Streaming, group evaluation, cancellation, web frameworks, hooks, context, and events |
| [Configuration](./docs/en/configuration.md) | Engine/model setup, reasoning, provider timeouts, and retry behavior                  |

---

## Photography Genres

| Genre        | Key            | Dimensions                                               | Subtypes                           |
| ------------ | -------------- | -------------------------------------------------------- | ---------------------------------- |
| Portrait     | `portrait`     | Expression, Pose, Lighting, Color, Composition           | Studio, Environmental, Wedding     |
| Landscape    | `landscape`    | Composition, Light, Color, Sharpness, Emotion            | Natural, Urban, Seascape, Astro    |
| Documentary  | `documentary`  | Storytelling, Moment, Composition, Authenticity, Emotion | News, Street, Social               |
| Fine Art     | `fine_art`     | Concept, Visual Language, Craft, Originality, Aesthetics | Conceptual, Abstract, Experimental |
| Commercial   | `commercial`   | Subject, Lighting, Styling, Color, Market Appeal         | Product, Fashion                   |
| Architecture | `architecture` | Perspective, Space, Light/Material, Context, Narrative   | Interior, Exterior                 |
| Nature       | `nature`       | Capture, Focus, Habitat, Technical, Natural Wonder       | Wildlife, Flora, Macro             |
| Sports       | `sports`       | Peak Action, Timing, Framing, Technical, Drama           | Action, Extreme                    |

---

## Installation

```bash
npm install @theogony/venus-core
# or
bun add @theogony/venus-core
# or (Deno)
deno add jsr:@theogony/venus-core
```

Core dependencies (`openai`, `@anthropic-ai/sdk`, `@google/genai`, `zod`, `vectorjson`) are included automatically.

### Optional Peer Dependencies

| Package          | Required | Notes                                                |
| ---------------- | -------- | ---------------------------------------------------- |
| `hono` ^5.0.3    | Optional | For Hono adapter (`@theogony/venus-core/hono`)       |
| `express` ^5.3.0 | Optional | For Express adapter (`@theogony/venus-core/express`) |
| `h3` ^1.15.11    | Optional | For Nitro adapter (`@theogony/venus-core/nitro`)     |

### Runtime Support

- **Node.js** >= 22.12.0
- **Bun** (recommended for development/testing)
- **Deno**, **Cloudflare Workers** (Hono adapter)
- **Nitro / Nuxt** server routes (Nitro adapter)

---

## License

[Apache-2.0](./LICENSE)

Copyright 2026 Venus Contributors
