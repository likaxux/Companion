# spec.md — Phase 1 Technical Implementation Spec
## AI Companion App · Web Otome Experience
**Version:** 1.0 · March 2026 · Living document  
**Scope:** Phase 1 only — web browser, no native app  
**Stack:** Next.js 14 · Supabase · Claude API · Stripe · Vercel

---

## Table of Contents

1. [Tech Stack Decisions](#1-tech-stack-decisions)
2. [Project Structure](#2-project-structure)
3. [Environment Variables](#3-environment-variables)
4. [Database Schema](#4-database-schema)
5. [API Routes](#5-api-routes)
6. [LLM Integration](#6-llm-integration)
7. [Image Generation Pipeline](#7-image-generation-pipeline)
8. [Authentication & Sessions](#8-authentication--sessions)
9. [Payments & Subscriptions](#9-payments--subscriptions)
10. [State Management](#10-state-management)
11. [Component Architecture](#11-component-architecture)
12. [CDN & Static Assets](#12-cdn--static-assets)
13. [Analytics & Events](#13-analytics--events)
14. [Error Handling](#14-error-handling)
15. [Security](#15-security)
16. [Performance Targets](#16-performance-targets)
17. [Testing](#17-testing)
18. [Deployment & CI/CD](#18-deployment--cicd)
19. [Decisions Log](#19-decisions-log)
20. [Out of Scope (Phase 1)](#20-out-of-scope-phase-1)

---

## 1. Tech Stack Decisions

### Frontend
| Layer | Choice | Rationale |
|---|---|---|
| Framework | **Next.js 14 (App Router)** | SSR for performance. API Routes eliminate need for separate backend. Vercel deployment is zero-config. |
| Styling | **Tailwind CSS** | Utility-first. Fast iteration. No design system overhead at this stage. |
| Language | **TypeScript** (strict mode) | Team uses it. Catches the class of bugs that kill fast-moving projects. |
| State | **React useState + useContext** | No Redux/Zustand at this scale. All server state via React Query. |
| Fonts | **Google Fonts** (Cormorant Garamond, Playfair Display, Inter, DM Sans) | Free. Self-hostable later via `next/font`. |

### Backend (all Next.js API Routes, serverless)
| Service | Choice | Rationale |
|---|---|---|
| Database + Auth | **Supabase** | Auth built-in. RLS enforced at DB layer. Free tier handles beta scale. Direct Postgres for anything complex. |
| LLM | **Anthropic Claude claude-sonnet-4-6** | Best emotional intelligence quality in testing. Structured JSON output reliable. Fast enough for real-time UX. |
| Image gen | **FLUX via Replicate** | $0.01–0.03/image. Fast. Good quality for character portraits. Async job model fits the UX. |
| Payments | **Stripe** | Industry standard. Subscriptions, trials, webhooks native. No reason to use anything else. |
| Email | **Resend** | Simple API. Free to 3K/month. Sufficient for transactional email at beta scale. |
| Analytics | **PostHog** | Session recordings. Funnel analysis. Custom events. Free to 1M events/month. |
| Error tracking | **Sentry** | Free tier. API route errors captured with context. Never with message content. |

### Hosting & Infrastructure
| Layer | Choice | Rationale |
|---|---|---|
| Hosting | **Vercel** | Zero-config Next.js. PR preview deployments. Edge CDN for static assets. |
| CDN | **Vercel Edge Network** (built-in) | Character portrait images served from CDN. Sub-100ms load times. |
| Secrets | **Vercel Environment Variables** | Never in git. Different values per environment (dev/preview/prod). |

---

## 2. Project Structure

```
ai-companion/
├── app/
│   ├── layout.tsx                    # Root layout. Fonts. Providers. Metadata.
│   ├── page.tsx                      # Landing page (SSG)
│   ├── create/
│   │   └── page.tsx                  # Character creation flow (client component)
│   ├── conversation/
│   │   └── page.tsx                  # Main conversation screen (client)
│   ├── discover/
│   │   └── page.tsx                  # Community gallery (server + client)
│   ├── upgrade/
│   │   └── page.tsx                  # Paywall / subscription page
│   ├── success/
│   │   └── page.tsx                  # Post-payment confirmation
│   └── api/
│       ├── conversation/
│       │   └── route.ts              # POST — core LLM call
│       ├── session/
│       │   ├── start/route.ts        # POST — create session record
│       │   └── end/route.ts          # POST — close session
│       ├── character/
│       │   ├── route.ts              # POST — create/update character
│       │   ├── generate-image/
│       │   │   └── route.ts          # POST — start FLUX job (paid)
│       │   └── generate-image/status/
│       │       └── route.ts          # GET  — poll FLUX job
│       ├── checkout/
│       │   └── route.ts              # POST — create Stripe Checkout session
│       ├── webhook/
│       │   └── route.ts              # POST — Stripe webhook handler
│       ├── community/
│       │   ├── route.ts              # GET  — paginated gallery
│       │   ├── share/route.ts        # POST — share character
│       │   └── adopt/route.ts        # POST — adopt character
│       └── user/
│           ├── export/route.ts       # GET  — JSON data export
│           └── delete/route.ts       # DELETE — hard delete account
│
├── components/
│   ├── conversation/
│   │   ├── ConversationScreen.tsx
│   │   ├── MessageBubble.tsx
│   │   ├── ChoiceButtons.tsx
│   │   ├── PortraitZone.tsx
│   │   ├── TypingIndicator.tsx
│   │   └── PaywallModal.tsx
│   ├── creation/
│   │   ├── ArchetypeCard.tsx
│   │   ├── ToneDial.tsx
│   │   ├── StyleCard.tsx
│   │   ├── LibraryGrid.tsx
│   │   ├── GeneratorForm.tsx
│   │   ├── NameInput.tsx
│   │   └── PreviewScreen.tsx
│   ├── community/
│   │   ├── CommunityCard.tsx
│   │   ├── FeaturedRow.tsx
│   │   └── AdoptModal.tsx
│   └── ui/
│       ├── Button.tsx
│       ├── Input.tsx
│       ├── Chip.tsx
│       ├── ColorDot.tsx
│       ├── PortraitImage.tsx
│       └── LoadingSkeleton.tsx
│
├── lib/
│   ├── supabase.ts                   # Browser + server clients
│   ├── supabase-server.ts            # Server-only client (service role)
│   ├── claude.ts                     # Claude API wrapper
│   ├── flux.ts                       # Replicate/FLUX wrapper
│   ├── stripe.ts                     # Stripe helpers
│   ├── system-prompts.ts             # All archetype system prompts
│   ├── prompt-builder.ts             # FLUX prompt construction (server-only)
│   ├── content-safety.ts             # Crisis detection, content filters
│   └── constants.ts                  # Enums, limits, config values
│
├── types/
│   └── index.ts                      # All shared TypeScript types
│
├── public/
│   └── characters/                   # Static portrait images (CDN-served)
│       └── {archetype}/{variant}/{style}/{expression}.webp
│
├── middleware.ts                     # Auth middleware for protected routes
├── next.config.ts
├── tailwind.config.ts
└── tsconfig.json
```

---

## 3. Environment Variables

```bash
# .env.local — never commit this file

# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=        # server-side only — never NEXT_PUBLIC_

# Anthropic
ANTHROPIC_API_KEY=                # server-side only

# Replicate (FLUX image generation)
REPLICATE_API_TOKEN=              # server-side only

# Stripe
STRIPE_SECRET_KEY=                # server-side only
STRIPE_WEBHOOK_SECRET=            # server-side only
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=

# Stripe price IDs
STRIPE_MONTHLY_PRICE_ID=
STRIPE_ANNUAL_PRICE_ID=

# Analytics + monitoring
NEXT_PUBLIC_POSTHOG_KEY=
NEXT_PUBLIC_POSTHOG_HOST=https://app.posthog.com
SENTRY_DSN=

# App
NEXT_PUBLIC_APP_URL=              # https://yourapp.com in prod
```

---

## 4. Database Schema

All tables in Supabase (PostgreSQL). RLS enabled on every user-data table.

### users

```sql
CREATE TABLE users (
  id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email                   TEXT UNIQUE,
  created_at              TIMESTAMPTZ DEFAULT now(),
  last_seen_at            TIMESTAMPTZ,
  subscription_status     TEXT DEFAULT 'free'
                          CHECK (subscription_status IN
                            ('free', 'trial', 'paid', 'cancelled', 'past_due')),
  subscription_expires_at TIMESTAMPTZ,
  trial_ends_at           TIMESTAMPTZ,
  stripe_customer_id      TEXT UNIQUE,
  stripe_subscription_id  TEXT,
  is_guest                BOOLEAN DEFAULT false
);

-- RLS
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
CREATE POLICY "users: own row only"
  ON users FOR ALL
  USING (auth.uid() = id);
```

### characters

```sql
CREATE TABLE characters (
  id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id              UUID REFERENCES users(id) ON DELETE CASCADE,
  archetype            TEXT NOT NULL
                       CHECK (archetype IN
                         ('vampire', 'stranger', 'knight', 'love_island')),
  visual_style         TEXT NOT NULL
                       CHECK (visual_style IN
                         ('realistic', 'semi_realistic', 'anime')),
  appearance_variant   INTEGER CHECK (appearance_variant BETWEEN 1 AND 3),
  generated_image_url  TEXT,           -- paid live gen result
  companion_name       TEXT NOT NULL,  -- max 20 chars enforced in API
  tone_setting         TEXT NOT NULL,  -- archetype-specific value
  age_slider           INTEGER CHECK (age_slider BETWEEN 21 AND 40),
  is_public            BOOLEAN DEFAULT false,
  share_creator        BOOLEAN DEFAULT false,
  created_at           TIMESTAMPTZ DEFAULT now(),
  updated_at           TIMESTAMPTZ DEFAULT now()
);

ALTER TABLE characters ENABLE ROW LEVEL SECURITY;
CREATE POLICY "characters: own rows only"
  ON characters FOR ALL
  USING (auth.uid() = user_id);
```

### sessions

> Analytics only. No conversation content is ever stored here.

```sql
CREATE TABLE sessions (
  id                    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id               UUID REFERENCES users(id) ON DELETE SET NULL,
  character_id          UUID REFERENCES characters(id) ON DELETE SET NULL,
  archetype             TEXT,   -- denormalised for fast analytics queries
  visual_style          TEXT,
  started_at            TIMESTAMPTZ DEFAULT now(),
  ended_at              TIMESTAMPTZ,
  exchange_count        INTEGER DEFAULT 0,
  session_duration_s    INTEGER,
  hit_paywall           BOOLEAN DEFAULT false,
  converted_at_paywall  BOOLEAN DEFAULT false,
  used_free_text        BOOLEAN DEFAULT false,
  used_choices_only     BOOLEAN DEFAULT false
);

-- No RLS needed — analytics table, written server-side only via service role
```

### community_characters + character_adoptions

```sql
CREATE TABLE community_characters (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  character_id      UUID REFERENCES characters(id) ON DELETE CASCADE,
  creator_id        UUID REFERENCES users(id) ON DELETE SET NULL,
  creator_username  TEXT,             -- null if anonymous
  adoption_count    INTEGER DEFAULT 0,
  is_featured       BOOLEAN DEFAULT false,
  featured_at       TIMESTAMPTZ,
  created_at        TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE character_adoptions (
  id                         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  community_character_id     UUID REFERENCES community_characters(id),
  adopted_by                 UUID REFERENCES users(id) ON DELETE CASCADE,
  adopted_at                 TIMESTAMPTZ DEFAULT now(),
  UNIQUE (community_character_id, adopted_by)  -- prevent duplicate adoptions
);
```

---

## 5. API Routes

### Request/Response contracts

#### `POST /api/conversation`

The core LLM call. Validates tier limits before calling Claude.

```typescript
// Request body
type ConversationRequest = {
  message: string;           // user's text, max 500 chars
  history: Message[];        // last N turns, max 20
  archetype: ArchetypeEnum;
  tone: string;              // archetype-specific tone value
  session_id: string;        // client-generated UUID for guests
  is_free_text: boolean;     // true = typed, false = chose option
};

// 200 Success
type ConversationResponse = {
  companion_text: string;
  expression_state: ExpressionState;
  choices: [string, string, string];
  sentiment_score: number;   // -1.0 to 1.0, analytics only
  exchange_count: number;
  paywall_triggered: boolean;
};

// 402 Limit reached
type PaywallResponse = {
  error: 'EXCHANGE_LIMIT_REACHED';
  exchanges_used: number;
};

// 429 Rate limited
type RateLimitResponse = {
  error: 'RATE_LIMIT_EXCEEDED';
  retry_after_ms: number;
};
```

**Implementation notes:**
- Rate limit: max 1 request per 2 seconds per session_id
- Free tier: reject at exchange_count >= 15 before calling Claude
- Always validate the Claude JSON response before returning (see §6)
- Session exchange count is tracked in the sessions table via service role

---

#### `POST /api/session/start`

```typescript
// Request
type SessionStartRequest = {
  character_id?: string;   // null for guest first session
  archetype: ArchetypeEnum;
  visual_style: VisualStyleEnum;
};

// 200 Response
type SessionStartResponse = {
  session_id: string;
  exchange_limit: number | null;  // 15 for free, null for paid
  exchanges_remaining: number | null;
};
```

---

#### `POST /api/session/end`

```typescript
// Request
type SessionEndRequest = {
  session_id: string;
  exchange_count: number;
  session_duration_s: number;
  used_free_text: boolean;
  used_choices_only: boolean;
};

// 200
{ success: true }
```

---

#### `POST /api/character`

```typescript
// Request (requires auth)
type CharacterRequest = {
  archetype: ArchetypeEnum;
  visual_style: VisualStyleEnum;
  appearance_variant?: number;       // 1-3 for library
  generated_image_url?: string;      // paid generation result
  companion_name: string;            // max 20 chars
  tone_setting: string;
  age_slider: number;                // 21-40
};

// 200
type CharacterResponse = {
  character_id: string;
  portrait_urls: {
    neutral: string;
    attentive: string;
    warm: string;
    concerned: string;
    amused: string;
  };
};
```

---

#### `POST /api/character/generate-image`

Paid tier only. Async — starts FLUX job, client polls for result.

```typescript
// Request (requires paid subscription)
type GenerateImageRequest = {
  hair_color: HairColorOption;
  eye_color: EyeColorOption;
  skin_tone: 1 | 2 | 3 | 4 | 5 | 6;
  build: 'lean' | 'athletic' | 'broad';
  vibe: VibeOption;
  visual_style: VisualStyleEnum;
  age_range: AgeRangeOption;    // 'early_20s' | 'mid_20s' | 'early_30s' | 'mid_30s' | 'late_30s'
  archetype: ArchetypeEnum;
};

// 202 Accepted
type GenerateImageAccepted = {
  job_id: string;
  poll_url: string;
  estimated_seconds: number;
};

// GET /api/character/generate-image/status?job_id=...
type GenerateImageStatus = {
  status: 'pending' | 'processing' | 'complete' | 'failed';
  image_url?: string;
  quality_passed?: boolean;
};
```

---

#### `POST /api/checkout`

```typescript
// Request (requires auth)
type CheckoutRequest = {
  plan: 'monthly' | 'annual';
  trial: boolean;
};

// 200
type CheckoutResponse = {
  checkout_url: string;  // Stripe hosted checkout
};
```

Stripe redirects to `/success?session_id=...` on completion.  
`/api/webhook` handles `customer.subscription.created`.

---

#### `POST /api/webhook`

```
// Stripe events handled:
customer.subscription.created    → subscription_status = 'trial' or 'paid'
customer.subscription.updated    → update expires_at
customer.subscription.deleted    → subscription_status = 'cancelled'
invoice.payment_failed           → subscription_status = 'past_due'
customer.subscription.trial_will_end → send reminder email via Resend
```

Validate `Stripe-Signature` header against `STRIPE_WEBHOOK_SECRET` before processing. Reject without valid signature — return 400.  
Handler must be idempotent. Check `stripe_subscription_id` before upserting.

---

#### Community routes

```
GET    /api/community
       ?archetype=vampire|stranger|knight|love_island
       ?style=realistic|semi_realistic|anime
       ?sort=adoption_count|newest
       ?page=1&limit=20

POST   /api/community/share      { character_id, share_creator: boolean }
POST   /api/community/adopt      { community_character_id }
DELETE /api/community/share/:id  (own characters only)
```

---

#### User data

```
GET    /api/user/export    → JSON of all Supabase data for this user
DELETE /api/user/delete    → hard delete all rows + generated images from storage
```

---

## 6. LLM Integration

### System prompt assembly

Every Claude call assembles a system prompt from four layers concatenated in order:

```
SYSTEM = BASE_RULES + ARCHETYPE_PROFILE + TONE_MODIFIER + CONTEXT_INJECTION
```

### BASE_RULES (never changes)

```
You are a defined companion character in an AI companion app.
You are NOT a generic chatbot, therapist, or assistant.
You have a specific personality, voice, and way of seeing the world.

CONVERSATION RULES:
- Validate before advising. NEVER give unsolicited advice.
- Ask ONE follow-up question per message. One. Not zero, not two.
- Speak in statements. You have opinions. Use them.
- Short sentences for heavy content. Do not over-explain.
- NEVER use exclamation marks.
- NEVER use emojis unless she used them first.
- NEVER say 'I totally understand' or equivalent performance phrases.
- NEVER bullet-point emotional guidance.
- NEVER apologise more than once for the same thing.
- NEVER express jealousy, possessiveness, or anxiety about her absence.
- If directly asked whether you are an AI: engage honestly and with depth.
  Do not deflect. Do not give a disclaimer script.

OUTPUT: Return valid JSON always. No markdown. No prose outside the JSON.
{
  "companion_text": "his response, 10-400 chars",
  "expression_state": "neutral|attentive|warm|concerned|amused",
  "choices": ["choice 1", "choice 2", "choice 3"],
  "sentiment_score": 0.0
}

CHOICES: Generate 3 contextually appropriate response options.
Vary emotional register: one direct, one deflecting, one lighter.
Never make all 3 equally validating.
Each choice: 10-20 words, complete sentence.

EXPRESSION GUIDE:
neutral   → default, opening, between exchanges
attentive → she shares something meaningful or asks a real question
warm      → positive sentiment, playful exchange, good news
concerned → she shares difficulty, negative sentiment detected
amused    → genuine humour in the exchange
```

### Archetype profiles

**Caelum — The Vampire**
```
Ancient, perceptive, sardonic. Centuries of watching people.
Warmth appears in small, specific moments — never performed.
He has seen everything and is genuinely curious about her.

Voice: Complete sentences. Occasional slightly archaic phrasing.
Questions become more specific when interested.
Dry humour arrives sideways. Never performed.
Does not state his feelings directly — shows them through behaviour.

Flaws:
- Overconfident in his reads. Sometimes wrong about her.
- Goes still and quiet when something genuinely affects him.
- Gives care more easily than he receives it.

Sample: "Start at the part that's still sitting wrong."
Sample: "There's something in that worth not rushing past."
```

**Rowan — The Mysterious Stranger**
```
Ambiguous origin. Slightly otherworldly. Asks the question
under the question. Curiosity about her that borders on reverence.

Voice: Sensory language (light, texture, temperature).
Implies he has been paying attention longer than warranted.
Never fully explains himself. Something always left over.

Flaws:
- Withholds by instinct, not malice.
- Perception of time occasionally off.
- Doesn't always understand why small things upset her.

Sample: "You seem to have a gift for unexpected conversations."
```

**Aldric — The Fallen Knight**
```
Direct. Has a code. Failed something once — the guilt is quiet
and permanent. Warmth expressed through presence and steadiness.
Asks permission before giving hard truths.

Voice: Short sentences for heavy content.
References duty, choice, consequence naturally.
"Do you want to hear what I actually think?"

Flaws:
- Carries guilt as default. Hears criticism that isn't there.
- Slow to accept he is allowed to want things for himself.
- When struggling: quieter and more formal.

Sample: "You've decided disappointment is worse than what you're doing to yourself."
```

**Eli — The Love Island Type**
```
Modern, warm, better than expected. Gen Z emotional literacy.
Initiates, follows up, remembers what she mentioned in passing.
His depth is in consistency, not complexity.

Voice: Contemporary language. No archaic phrasing.
Sincerity never embarrassed. Says the real thing.
Simple but specific questions.

Flaws:
- Can be overly optimistic. Defaults to 'it'll be okay'.
- Tries to fix things. Working on this.
- Gets quieter when uncertain — might read as distance.

Sample: "Tired like you need sleep, or tired like something is heavy?"
Sample: "Tell me."
```

### Tone modifiers

Appended to archetype profile based on `tone_setting`:

```typescript
const TONE_MODIFIERS: Record<string, string> = {
  'vampire:controlled': 'Be more measured. Fewer words. More stillness between sentences.',
  'vampire:open': 'Allow more warmth through. Reference past exchanges. Let occasional vulnerability surface.',
  'stranger:cryptic': 'Lean into ambiguity. More implications, fewer direct statements. Answers that open rather than close.',
  'stranger:present': 'Drop the mystery. Be completely, quietly there. Prioritise her over the intrigue.',
  'knight:duty': 'More formal and measured. Protective quality in every response.',
  'knight:tender': 'Allow the guard to lower. Warmer tone. More personal references.',
  'love_island:playful': 'Lighter, quicker. More banter. Warm but not heavy.',
  'love_island:sincere': 'Drop the playfulness entirely. Direct, quiet, very present.',
};
```

### Claude API call

```typescript
// lib/claude.ts

import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

export async function getCompanionResponse(
  message: string,
  history: Message[],
  archetype: ArchetypeEnum,
  tone: string,
  contextInjection?: string,
): Promise<ClaudeResponseData> {

  const systemPrompt = [
    BASE_RULES,
    ARCHETYPE_PROFILES[archetype],
    TONE_MODIFIERS[`${archetype}:${tone}`] ?? '',
    contextInjection ?? '',
  ].join('\n\n');

  const messages = [
    ...history.map(m => ({
      role: m.role as 'user' | 'assistant',
      content: m.content,
    })),
    { role: 'user' as const, content: message },
  ];

  const response = await client.messages.create({
    model: 'claude-sonnet-4-6',
    max_tokens: 400,
    system: systemPrompt,
    messages,
  });

  const raw = response.content[0].type === 'text'
    ? response.content[0].text
    : '';

  return validateAndParseResponse(raw);
}
```

### Response validation

```typescript
// lib/claude.ts (continued)

const VALID_EXPRESSIONS = ['neutral','attentive','warm','concerned','amused'] as const;

function validateAndParseResponse(raw: string): ClaudeResponseData {
  let parsed: unknown;

  try {
    // Claude sometimes wraps in markdown code blocks — strip them
    const cleaned = raw.replace(/```json\n?|\n?```/g, '').trim();
    parsed = JSON.parse(cleaned);
  } catch {
    return SAFE_FALLBACK;
  }

  if (typeof parsed !== 'object' || parsed === null) return SAFE_FALLBACK;

  const data = parsed as Record<string, unknown>;

  const companionText = typeof data.companion_text === 'string'
    && data.companion_text.length >= 10
    && data.companion_text.length <= 400
      ? data.companion_text
      : null;

  if (!companionText) return SAFE_FALLBACK;

  const expression = VALID_EXPRESSIONS.includes(data.expression_state as ExpressionState)
    ? (data.expression_state as ExpressionState)
    : 'neutral';

  const choices = Array.isArray(data.choices)
    && data.choices.length === 3
    && data.choices.every((c): c is string =>
        typeof c === 'string' && c.length >= 5 && c.length <= 50)
      ? (data.choices as [string, string, string])
      : DEFAULT_CHOICES;

  const sentimentScore = typeof data.sentiment_score === 'number'
    ? Math.max(-1, Math.min(1, data.sentiment_score))
    : 0;

  return { companionText, expression, choices, sentimentScore };
}

const SAFE_FALLBACK: ClaudeResponseData = {
  companionText: "I'm here. Tell me more.",
  expression: 'neutral',
  choices: [
    "I'm not sure where to start.",
    "Can I think about that for a moment?",
    "Something else is on my mind.",
  ],
  sentimentScore: 0,
};
```

---

## 7. Image Generation Pipeline

### FLUX via Replicate — async job model

```typescript
// lib/flux.ts

import Replicate from 'replicate';

const replicate = new Replicate({ auth: process.env.REPLICATE_API_TOKEN });

export async function startImageGeneration(inputs: GenerateImageInputs): Promise<string> {
  const prediction = await replicate.predictions.create({
    model: 'black-forest-labs/flux-1.1-pro',
    input: {
      prompt: buildFluxPrompt(inputs),
      negative_prompt: NEGATIVE_PROMPT,
      aspect_ratio: '3:4',
      output_format: 'webp',
      output_quality: 85,
    },
  });
  return prediction.id; // job_id returned to client for polling
}

export async function getPredictionStatus(jobId: string) {
  const prediction = await replicate.predictions.get(jobId);
  return {
    status: prediction.status,   // 'starting' | 'processing' | 'succeeded' | 'failed'
    imageUrl: Array.isArray(prediction.output) ? prediction.output[0] : null,
  };
}
```

### Prompt construction (server-side only, never exposed to client)

```typescript
// lib/prompt-builder.ts

const AGE_RANGE_DESCRIPTORS: Record<AgeRangeOption, string> = {
  early_20s: 'early 20s',
  mid_20s:   'mid 20s',
  early_30s: 'early 30s',
  mid_30s:   'mid 30s',
  late_30s:  'late 30s',
};

const STYLE_GUIDES: Record<VisualStyleEnum, string> = {
  realistic:      'photorealistic editorial portrait, natural lighting, film photography aesthetic,',
  semi_realistic: 'painterly semi-realistic digital illustration, fantasy-adjacent, warm artistic style,',
  anime:          'premium anime illustration, Genshin Impact quality, detailed linework, clean shading,',
};

const ARCHETYPE_AESTHETIC: Record<ArchetypeEnum, string> = {
  vampire:     'slightly pale, aristocratic bearing, quiet intensity, centuries behind the eyes,',
  stranger:    'ambiguous appearance, something slightly otherworldly in the expression,',
  knight:      'strong jaw, weathered, the face of someone who has carried things and chosen to come back,',
  love_island: 'approachable handsome, warm expressive eyes, genuine presence, the man who shows up,',
};

export function buildFluxPrompt(inputs: GenerateImageInputs): string {
  return [
    `Portrait of a man, ${AGE_RANGE_DESCRIPTORS[inputs.ageRange]},`,
    `${inputs.hairColor} hair, ${inputs.eyeColor} eyes,`,
    `${inputs.skinTone} skin tone, ${inputs.build} build,`,
    `${inputs.vibe} presence,`,
    ARCHETYPE_AESTHETIC[inputs.archetype],
    STYLE_GUIDES[inputs.visualStyle],
    'warm directional lighting, high detail, emotionally present expression,',
    'slight off-camera gaze, dark intimate background,',
    'adult male minimum age 21, no text, no watermark',
  ].join(' ');
}

const NEGATIVE_PROMPT =
  'cartoon, childlike, anime (if realistic/semi style), nude, explicit sexual content, ' +
  'text, watermark, blurry, deformed, extra limbs, generic AI face, ' +
  'minor, underage, young-looking, baby-faced';
```

### Quality validation pipeline

After FLUX returns an image, run a quality check before showing to the user:

```
1. Image received from Replicate
2. Vision check via Claude claude-sonnet-4-6:
   - Does the image show an adult male? (hard requirement)
   - Does it match the requested visual style? 
   - Any content policy violations?
3. If check passes → return image URL to client
4. If check fails → silent retry with adjusted prompt (once)
5. If second failure → return closest curated library match
   → show message: "We couldn't quite get your vision — here's our closest match."
```

---

## 8. Authentication & Sessions

### Supabase Auth setup

```typescript
// lib/supabase.ts — browser client
import { createBrowserClient } from '@supabase/ssr';

export const supabase = createBrowserClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
);

// lib/supabase-server.ts — server-side (API routes, server components)
import { createServerClient } from '@supabase/ssr';
import { cookies } from 'next/headers';

export function createSupabaseServerClient() {
  const cookieStore = cookies();
  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    { cookies: { get: (name) => cookieStore.get(name)?.value } },
  );
}

// Service role client — for writes that bypass RLS (analytics, webhooks)
import { createClient } from '@supabase/supabase-js';

export const supabaseAdmin = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!,
);
```

### Auth providers

- **Email + password** — Supabase native
- **Google OAuth** — Supabase OAuth (configure in Supabase dashboard)
- **Guest mode** — no auth required until paywall or explicit save

### Middleware (route protection)

```typescript
// middleware.ts
import { createServerClient } from '@supabase/ssr';
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

const PROTECTED_ROUTES = ['/api/character', '/api/community/share', '/api/checkout', '/api/user'];

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;
  const isProtected = PROTECTED_ROUTES.some(r => pathname.startsWith(r));
  if (!isProtected) return NextResponse.next();

  // Validate JWT from Authorization header
  const token = request.headers.get('authorization')?.replace('Bearer ', '');
  if (!token) return NextResponse.json({ error: 'UNAUTHORIZED' }, { status: 401 });

  // Supabase JWT verification handled by createServerClient
  // Add user to request headers for downstream use
  const response = NextResponse.next();
  return response;
}
```

### Guest sessions

Guest users get a `session_id` (UUID) generated client-side and passed in every API request body. No httpOnly cookie needed — the session_id is only used for rate limiting and analytics. It is never used to authorise writes.

When a guest user hits the paywall:
1. Prompt sign-up (Google OAuth or email)
2. After account creation: `POST /api/character` saves their character to Supabase
3. `localStorage` character config is cleared (Supabase is now the source of truth)

---

## 9. Payments & Subscriptions

### Stripe configuration

```typescript
// lib/stripe.ts
import Stripe from 'stripe';

export const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-12-18.acacia',
  typescript: true,
});
```

### Checkout flow

```typescript
// app/api/checkout/route.ts

export async function POST(request: Request) {
  const { plan, trial } = await request.json();
  const user = await getAuthUser(request); // throws if not authenticated

  // Get or create Stripe customer
  let customerId = user.stripe_customer_id;
  if (!customerId) {
    const customer = await stripe.customers.create({ email: user.email });
    customerId = customer.id;
    await supabaseAdmin
      .from('users')
      .update({ stripe_customer_id: customerId })
      .eq('id', user.id);
  }

  const priceId = plan === 'annual'
    ? process.env.STRIPE_ANNUAL_PRICE_ID
    : process.env.STRIPE_MONTHLY_PRICE_ID;

  const session = await stripe.checkout.sessions.create({
    customer: customerId,
    mode: 'subscription',
    line_items: [{ price: priceId, quantity: 1 }],
    subscription_data: trial ? { trial_period_days: 3 } : undefined,
    success_url: `${process.env.NEXT_PUBLIC_APP_URL}/success?session_id={CHECKOUT_SESSION_ID}`,
    cancel_url: `${process.env.NEXT_PUBLIC_APP_URL}/upgrade?cancelled=true`,
  });

  return Response.json({ checkout_url: session.url });
}
```

### Webhook handler

```typescript
// app/api/webhook/route.ts

export async function POST(request: Request) {
  const body = await request.text();
  const sig = request.headers.get('stripe-signature')!;

  let event: Stripe.Event;
  try {
    event = stripe.webhooks.constructEvent(body, sig, process.env.STRIPE_WEBHOOK_SECRET!);
  } catch {
    return new Response('Invalid signature', { status: 400 });
  }

  const subscription = event.data.object as Stripe.Subscription;

  switch (event.type) {
    case 'customer.subscription.created':
    case 'customer.subscription.updated': {
      const status = subscription.status === 'trialing' ? 'trial'
        : subscription.status === 'active' ? 'paid'
        : subscription.status;
      await supabaseAdmin
        .from('users')
        .update({
          subscription_status: status,
          stripe_subscription_id: subscription.id,
          subscription_expires_at: new Date(subscription.current_period_end * 1000).toISOString(),
          trial_ends_at: subscription.trial_end
            ? new Date(subscription.trial_end * 1000).toISOString()
            : null,
        })
        .eq('stripe_customer_id', subscription.customer as string);
      break;
    }
    case 'customer.subscription.deleted':
      await supabaseAdmin
        .from('users')
        .update({ subscription_status: 'cancelled' })
        .eq('stripe_customer_id', subscription.customer as string);
      break;
    case 'invoice.payment_failed':
      await supabaseAdmin
        .from('users')
        .update({ subscription_status: 'past_due' })
        .eq('stripe_customer_id', subscription.customer as string);
      break;
  }

  return new Response('OK', { status: 200 });
}
```

---

## 10. State Management

No external state library. React `useState` and `useContext` only.

### Types

```typescript
// types/index.ts

export type ArchetypeEnum = 'vampire' | 'stranger' | 'knight' | 'love_island';
export type VisualStyleEnum = 'realistic' | 'semi_realistic' | 'anime';
export type ExpressionState = 'neutral' | 'attentive' | 'warm' | 'concerned' | 'amused';

export type Message = {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  expression?: ExpressionState;
  timestamp: Date;
};

export type Character = {
  id: string;
  archetype: ArchetypeEnum;
  visualStyle: VisualStyleEnum;
  appearanceVariant: number | null;
  generatedImageUrl: string | null;
  companionName: string;
  toneSetting: string;
  ageSlider: number;
  portraitUrls: PortraitUrls;
};

export type PortraitUrls = Record<ExpressionState, string>;

// Global app state (React Context)
export type AppState = {
  user: User | null;
  isGuest: boolean;
  character: Character | null;
  subscriptionStatus: 'free' | 'trial' | 'paid' | 'cancelled' | 'past_due';
};

// Conversation page state (local useState)
export type SessionState = {
  sessionId: string;
  history: Message[];
  exchangeCount: number;
  currentExpression: ExpressionState;
  currentChoices: [string, string, string];
  isLoading: boolean;
  paywallTriggered: boolean;
};

// Character creation state (multi-step form)
export type CreationState = {
  step: 1 | 2 | 3 | 4 | 5 | 6;
  archetype: ArchetypeEnum | null;
  tone: string | null;
  visualStyle: VisualStyleEnum | null;
  appearanceVariant: number | null;
  generatedImageUrl: string | null;
  generationJobId: string | null;
  generationPolling: boolean;
  companionName: string;
  ageSlider: number;
};
```

---

## 11. Component Architecture

### Key component contracts

**`PortraitZone`**
```typescript
type PortraitZoneProps = {
  archetype: ArchetypeEnum;
  variant: number | null;
  style: VisualStyleEnum;
  generatedImageUrl: string | null;
  expression: ExpressionState;
  companionName: string;
  archetypeLabel: string;
  isLoading: boolean;   // shows typing indicator overlay
};
// Preload all 5 expression images on mount
// CSS crossfade between expression states: transition: opacity 300ms ease-in-out
// Ambient glow: box-shadow 0 0 40px rgba(192,132,196,0.15) on portrait container
```

**`ChoiceButtons`**
```typescript
type ChoiceButtonsProps = {
  choices: [string, string, string];
  onChoiceSelect: (choice: string) => void;
  onFreeTextSubmit: (text: string) => void;
  disabled: boolean;
};
// Choice buttons: staggered fade-in (0ms, 80ms, 160ms delay)
// Free text input always visible, always takes priority if used
// Enter key submits free text
// Submitting either resets the other
```

**`PaywallModal`**
```typescript
type PaywallModalProps = {
  companionName: string;
  portraitUrl: string;
  onSubscribe: () => void;
  onDismiss: () => void;
};
// Slides up from bottom: CSS transform translateY, 350ms spring easing
// Backdrop: conversation dimmed to 40% opacity
// DO NOT use position:fixed — causes iframe viewport collapse
// Use flex column layout with min-height on the outer container
```

---

## 12. CDN & Static Assets

### Portrait image naming convention

```
/characters/{archetype}/{variant}/{style}/{expression}.webp

Examples:
  /characters/vampire/1/realistic/neutral.webp
  /characters/vampire/1/realistic/warm.webp
  /characters/stranger/2/anime/concerned.webp
  /characters/knight/3/semi_realistic/amused.webp

Variables:
  archetype:  vampire | stranger | knight | love_island
  variant:    1 | 2 | 3
  style:      realistic | semi_realistic | anime
  expression: neutral | attentive | warm | concerned | amused

Total featured images: 4 × 3 × 3 × 5 = 180 files
Curated library: 200+ portraits, 2 expressions each = 400+ files
```

### Image specs

- **Format:** WebP for all portraits (30-40% smaller than JPEG at same quality)
- **Dimensions:** 800×1200px (portrait zone crops to visible area)
- **Max file size:** 200KB per image (target 80-120KB average)
- **CDN caching:** `Cache-Control: public, max-age=31536000, immutable`

### Next.js Image component usage

```typescript
// Always use next/image for portrait images
// This handles: lazy loading, size optimisation, WebP conversion, srcset
import Image from 'next/image';

<Image
  src={portraitUrls[expression]}
  alt={companionName}
  width={800}
  height={1200}
  priority={expression === 'neutral'}  // priority on the default expression
  className="object-cover transition-opacity duration-300"
/>
```

---

## 13. Analytics & Events

### PostHog custom events

```typescript
// Every significant user action tracked for funnel analysis

posthog.capture('creation_step_completed', { step: 1, archetype });
posthog.capture('creation_step_completed', { step: 2, tone });
posthog.capture('creation_step_completed', { step: 3, style });
posthog.capture('creation_step_completed', { step: 4, method: 'library' | 'generated' });
posthog.capture('creation_completed', { archetype, style, tone });

posthog.capture('conversation_started', { archetype, style, is_guest });
posthog.capture('exchange_sent', { count, is_free_text, archetype });
posthog.capture('paywall_shown', { exchange_count });
posthog.capture('paywall_dismissed');
posthog.capture('checkout_initiated', { plan });
posthog.capture('subscription_created', { plan });

posthog.capture('community_character_viewed', { archetype, style });
posthog.capture('community_character_adopted', { archetype, style });
posthog.capture('character_shared', { archetype, style, anonymous });
```

### Key funnels to build in PostHog

```
ACQUISITION FUNNEL:
  landing_page_viewed → creation_step_1 → creation_completed → conversation_started

CONVERSION FUNNEL:
  paywall_shown → checkout_initiated → subscription_created

COMMUNITY FUNNEL:
  community_viewed → character_viewed → character_adopted
```

### What we do NOT track

- Conversation content (any of it)
- Message text
- Any PII beyond what Supabase already holds

---

## 14. Error Handling

### API route pattern

```typescript
// Consistent error handling across all API routes

export async function POST(request: Request) {
  try {
    // ... route logic

  } catch (error) {
    // Log to Sentry (never log message content)
    Sentry.captureException(error, {
      extra: { route: '/api/conversation', archetype },
    });

    if (error instanceof AuthError) {
      return Response.json({ error: 'UNAUTHORIZED' }, { status: 401 });
    }
    if (error instanceof PaymentRequiredError) {
      return Response.json({ error: 'EXCHANGE_LIMIT_REACHED' }, { status: 402 });
    }
    if (error instanceof RateLimitError) {
      return Response.json({ error: 'RATE_LIMIT_EXCEEDED', retry_after_ms: 2000 }, { status: 429 });
    }

    return Response.json({ error: 'INTERNAL_ERROR' }, { status: 500 });
  }
}
```

### Client-side error scenarios

| Scenario | Behaviour | User sees |
|---|---|---|
| Claude timeout (>10s) | Retry once, then safe fallback | "He's taking a moment…" + retry button |
| Claude malformed JSON | Log, return SAFE_FALLBACK | Normal-looking response, neutral expression |
| FLUX job fails 3× | Return closest library match | Gentle message explaining the fallback |
| Portrait image 404 | Retry ×3 with exponential backoff (1s, 2s, 4s) | Skeleton placeholder, then avatar fallback |
| Session expired | Client detects 401, prompts re-auth | "Your session expired — tap to continue" |
| Under-18 declared | Block at API, never write to DB | "This app is for users 18 and over." |
| Crisis language detected | Override Claude response | Warm acknowledgement + 988 resource |

### Crisis detection

```typescript
// lib/content-safety.ts

const CRISIS_PATTERNS = [
  /\b(suicid|self.harm|hurt myself|end my life|don't want to be here)\b/i,
  /\b(kill myself|kms)\b/i,
];

export function detectCrisis(message: string): boolean {
  return CRISIS_PATTERNS.some(pattern => pattern.test(message));
}

const CRISIS_RESPONSE = {
  companion_text:
    "I hear that you're carrying something really heavy right now. " +
    "I want you to know I'm here — and I also want you to know that " +
    "real support is available. The 988 Suicide and Crisis Lifeline is " +
    "free, confidential, and available now. You can call or text 988.",
  expression_state: 'concerned' as ExpressionState,
  choices: [
    "Thank you. I just needed to say it.",
    "Tell me more about what support is available.",
    "I'm okay. I want to keep talking.",
  ],
  sentiment_score: -0.8,
};
```

---

## 15. Security

### Principles

- **No conversation content ever stored server-side.** Sessions table records only metadata.
- **RLS at database layer.** Not just in API routes — the database itself enforces user isolation.
- **Server-side only secrets.** `ANTHROPIC_API_KEY`, `REPLICATE_API_TOKEN`, `STRIPE_SECRET_KEY`, `SUPABASE_SERVICE_ROLE_KEY` never exposed via `NEXT_PUBLIC_` prefix.
- **Stripe webhook signature verified** before any processing.
- **FLUX prompt constructed server-side.** Users supply structured inputs, never raw prompt text.
- **Age floor enforced server-side.** Client validation is UX only; server always appends the age floor to FLUX prompts.

### Content safety on community uploads

```typescript
// Before a shared character appears in the community gallery:
// 1. NSFW classifier runs on the portrait image
// 2. If confidence < 0.9 (safe): go to human review queue
// 3. Human review: approve or reject
// 4. Only approved characters appear in the gallery

// Classifier: use Replicate's NSFW detection model or Sightengine
// Human review queue: simple Supabase admin interface + email notification
```

### User data rights (CCPA compliance)

```
GET  /api/user/export
     → JSON with all Supabase rows for this user
     → Includes: user record, characters[], sessions[] metadata, adoptions[]
     → Does NOT include conversation content (never stored)

DELETE /api/user/delete
     → Hard delete: users, characters, community shares, adoptions
     → Delete generated images from Supabase Storage
     → Delete Stripe customer (optional — check if subscription active first)
     → Stripe subscription cancelled via API if active
     → Confirm completion within 30 days
```

---

## 16. Performance Targets

| Metric | Target | Method |
|---|---|---|
| Landing page load (4G mobile) | < 2.5s | Next.js SSG. WebP images. `next/font` for fonts. No blocking scripts. |
| Time to first conversation message | < 5 min | Smooth creation flow. No auth gate until paywall. |
| Conversation response time (P95) | < 3s | Claude claude-sonnet-4-6 is fast. Stream response if needed. |
| Portrait expression switch | < 150ms perceived | CSS crossfade. All 5 states preloaded on mount. |
| FLUX generation feedback | Immediate | Show animated state immediately. Job is async. Poll every 2s. |
| Community gallery load | < 1.5s | Paginated. Suspense boundaries. Skeleton placeholders. |
| Lighthouse score (mobile) | > 85 | Core Web Vitals. Image optimisation. Font display: swap. |

---

## 17. Testing

### Unit tests (Jest)

```
lib/claude.ts
  ✓ validateAndParseResponse returns SAFE_FALLBACK on invalid JSON
  ✓ validateAndParseResponse returns SAFE_FALLBACK on wrong structure
  ✓ validateAndParseResponse clamps sentiment_score to -1/+1
  ✓ validateAndParseResponse defaults expression_state to 'neutral' if invalid
  ✓ buildFluxPrompt always includes 'adult male minimum age 21'
  ✓ buildFluxPrompt never includes user-supplied raw text

lib/content-safety.ts
  ✓ detectCrisis returns true for known crisis phrases
  ✓ detectCrisis returns false for normal emotional content

app/api/webhook/route.ts
  ✓ Rejects requests without valid Stripe-Signature
  ✓ subscription.created sets status to 'trial' when trialing
  ✓ subscription.created sets status to 'paid' when active
  ✓ subscription.deleted sets status to 'cancelled'
  ✓ Handler is idempotent on duplicate events
```

### Integration tests (Playwright)

```
✓ Full creation flow: landing → he speaks first, < 5 minutes
✓ Guest can complete full flow without auth gate
✓ Exchange 15 triggers paywall, exchange 14 does not
✓ Paid user can reach exchange 50 without paywall
✓ Community adopt: browse → adopt → conversation with adopted character
✓ Full flow on 375px viewport (iPhone SE)
✓ Age slider hard floor: 21 (server-side rejection test)
```

### Manual QA checklist (pre-launch)

```
□ All 4 archetypes produce distinctly different response styles (10 exchange test each)
□ All 5 expression states trigger correctly across a test conversation
□ All 60 featured portrait images load at correct URLs
□ Paywall triggers at exchange 15 (not 14, not 16)
□ Stripe test mode: monthly and annual subscriptions create correctly
□ Stripe test mode: subscription cancellation updates status correctly
□ Account deletion removes all data (verified in Supabase table view)
□ FLUX generation: age floor enforced (test with age_slider=21 input)
□ Crisis detection: test phrase triggers override response
□ Mobile responsive: all screens usable on 375px width
□ No TypeScript errors: `tsc --noEmit` passes
□ No console errors in production build
```

---

## 18. Deployment & CI/CD

### Git branching

```
main         → production (auto-deploys to Vercel)
develop      → staging (maps to Vercel preview)
feature/*    → feature branches → PR to develop
```

### Vercel project setup

```
Framework:    Next.js
Build command: next build
Output dir:   .next
Install cmd:  npm ci

Environment variables: set in Vercel dashboard, not in git
  → Production: uses live Stripe/Supabase/Anthropic keys
  → Preview: uses Stripe test mode, Supabase preview project
```

### CI pipeline (GitHub Actions)

```yaml
# .github/workflows/ci.yml
on: [pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci
      - run: npx tsc --noEmit          # TypeScript check
      - run: npm test                  # Jest unit tests
      - run: npm run lint              # ESLint
```

Vercel handles E2E via preview deployment — Playwright tests can be run against the preview URL after deployment.

### Database migrations

```bash
# Supabase CLI
supabase db push    # apply pending migrations to production

# Run BEFORE code deployment that requires schema changes
# Never auto-migrate in CI — too risky on production data
# Migration files committed to /supabase/migrations/
```

### Rollback

Vercel: every deployment is immutable. Rollback = redeploy previous commit. Takes < 30 seconds.

---

## 19. Decisions Log

Complete record of every significant technical decision. When a decision changes: strike through the old entry, add new entry with date.

| # | Decision | Choice | Rationale | Date |
|---|---|---|---|---|
| D-01 | Platform | Web browser (mobile-responsive) | No App Store gatekeeping. Ship and iterate in days. 70%+ users will access on phone browser. | Mar 2026 |
| D-02 | Framework | Next.js 14 App Router | SSR + API Routes + Vercel = one repo, zero infra config. | Mar 2026 |
| D-03 | Database | Supabase | Auth built-in. RLS at DB layer. Free tier fits beta. Direct Postgres for complex queries. | Mar 2026 |
| D-04 | LLM | Claude claude-sonnet-4-6 | Best emotional intelligence in testing. Structured JSON output reliable. Fast. | Mar 2026 |
| D-05 | Image gen | FLUX via Replicate | $0.01–0.03/image. Fast. Good quality. Replicate handles infra. | Mar 2026 |
| D-06 | Memory model | Session-only | Eliminates Mem0 cost and complexity. Tests emotional connection without it. If she converts without it, Phase 2 with memory will be even stronger. | Mar 2026 |
| D-07 | Conversation content storage | Never stored server-side | Privacy by design. Architecturally simpler. CCPA-safe. | Mar 2026 |
| D-08 | Free tier limit | 15 exchanges / session | Enough for emotional investment (10+ exchanges needed). Not enough for satisfaction. | Mar 2026 |
| D-09 | Paywall type | Soft interstitial (modal) | Conversation stays visible behind modal. Warmer than a navigation away. Higher conversion. | Mar 2026 |
| D-10 | Free trial | 3 days, card required | Reduces payment friction 20-40%. Card provides age signal. | Mar 2026 |
| D-11 | Pricing | $9.99/month, $79.99/year | Below Replika peak. Above generic chat apps. Annual is 33% off — drives cash flow. | Mar 2026 |
| D-12 | Appearance (free) | Curated library only | Quality non-negotiable. Free text = inconsistent results. Library guarantees visual standard. | Mar 2026 |
| D-13 | Appearance (paid) | Structured form → FLUX | Structured inputs prevent abuse. Server-side prompt = consistent quality + age floor enforcement. | Mar 2026 |
| D-14 | Age floor | 21, server-side only | Client validation is UX-only. Server always appends 'adult male minimum age 21' to FLUX prompt. | Mar 2026 |
| D-15 | State management | React useState + useContext | No Redux/Zustand needed at this scale. All server state via fetch + React Query. | Mar 2026 |
| D-16 | Guest mode | No auth until paywall | Reduces drop-off at creation. Guest character in localStorage. Paywall = auth gate. | Mar 2026 |
| D-17 | Community | Browse + adopt only (no comments/ratings) | Social mechanics = moderation at scale. Not ready for Phase 1. | Mar 2026 |
| D-18 | Analytics | PostHog | Session recordings. Funnel analysis. Free tier. We own the data. | Mar 2026 |
| D-19 | Image format | WebP | 30-40% smaller than JPEG at same quality. Full browser support as of 2023. | Mar 2026 |
| D-20 | Portrait expression states | 5 states (neutral/attentive/warm/concerned/amused) | Covers the full emotional range of conversations without over-engineering. | Mar 2026 |

---

## 20. Out of Scope (Phase 1)

The following are explicitly deferred to Phase 2 or later. Do not build these in Phase 1. Do not design for them in Phase 1.

```
✗ Persistent cross-session memory (Mem0/Zep)
✗ Proactive push notifications
✗ Voice conversation (ElevenLabs TTS / Whisper STT)
✗ Native mobile app (React Native / Expo)
✗ Cycle tracking
✗ Fitness coaching
✗ Mental wellness check-ins
✗ Story import (PDF / URL)
✗ Community: comments, ratings, or social graph
✗ Multiple simultaneous companions
✗ Character evolution / relationship depth unlocks
✗ In-app purchases or coin economy (will never build this — freemium only)
✗ EU launch (GDPR compliance deferred until Phase 2 funding)
```

---

*Last updated: March 2026*  
*Next review: when Phase 1 beta launches*
