# Design Infrastructure

### Your design system tells agents what exists. This tells them how to build with it.

Design Infrastructure is an open-source framework for making your design system machine-readable. Not just tokens and components, but the layout logic, composition rules, hierarchy relationships, and pattern knowledge that lives in your senior designers' heads.

Built for teams shipping with AI tools (Claude Code, Cursor, Figma MCP, Copilot, v0, etc.) who are tired of agents generating technically correct but visually wrong interfaces.

## The Problem

Your design system has a button component. An agent knows it exists. What the agent doesn't know:

- Where the button goes in a form (bottom-right, paired with a secondary action)
- When to use the danger variant vs primary (destructive actions get danger + confirmation dialog)
- How buttons stack on mobile (full-width, primary on top)
- That you never put two primary buttons next to each other

That knowledge lives in your designers' intuition. Design infrastructure makes it explicit and structured so agents can follow the same rules.

## The Structure

```
your-project/
├── tokens/
│   └── tokens-with-context.json    # Your existing tokens + usage & never fields
│
├── patterns/
│   ├── layouts.yaml                # Page-level layout rules
│   ├── compositions.yaml           # How components combine
│   ├── states.yaml                 # Empty, loading, error state patterns
│   └── responsive.yaml             # Breakpoint behaviors
│
├── hierarchy/
│   └── hierarchy-rules.yaml        # Typography relationships & emphasis logic
│
├── guardrails/
│   └── design-guardrails.yaml      # Anti-patterns & things to never do
│
└── README.md
```

## What Goes Where

**"Our primary button is #2563EB with 16px padding"**
That's your existing token system. Keep it.

**"Primary buttons always sit bottom-right in forms, paired with a ghost secondary action"**
That's `compositions.yaml`.

**"Settings pages use a sidebar-detail layout that collapses to top nav on mobile"**
That's `layouts.yaml`.

**"Never use heading-xl inside a card. Never show more than 3 heading levels on one page."**
That's `hierarchy-rules.yaml`.

**"Empty states always include an illustration, heading, description, and CTA. Never show a blank area."**
That's `states.yaml`.

**"Never use a centered spinner on an otherwise empty page."**
That's `design-guardrails.yaml`.

## Quick Start

1. Copy `/templates` into your project
2. Start with `tokens-with-context.json` — add `usage` and `never` fields to your existing tokens
3. Document your 5 most common page layouts in `layouts.yaml`
4. Write composition rules for your 10 most-used component combinations
5. Feed these files alongside your component docs when agents generate UI

## Examples

Two complete examples included:

- **`/examples/saas-product`** — Dashboard, settings, list view, detail view, onboarding patterns for a typical SaaS app
- **`/examples/marketing-site`** — Hero, features, pricing, testimonials, footer patterns for a marketing site

Adapt these to your product. The structure matters more than the specific values.

## How to Use with AI Tools

### Claude Code / Cursor

Place the infrastructure files in your project root or a `/design` directory. Reference them in your system prompt or project instructions:

```
When building UI, always reference the design 
infrastructure files in /design before generating 
any layout or component code. Follow the layout 
patterns, composition rules, and hierarchy 
constraints defined there.
```

### Figma MCP

Your design infrastructure files complement Figma's design system. Figma gives agents the components. Infrastructure files give agents the assembly logic. Use both together.

### v0 / Vercel

Paste relevant infrastructure files (layouts + compositions for the page type you need) into the prompt context. The structured YAML gives v0 enough constraint to produce layouts that match your system.

### Any LLM

Include the relevant files in your prompt. For a settings page, include `layouts.yaml` (the settings pattern), `compositions.yaml` (form patterns), and `tokens-with-context.json`. The agent doesn't need every file for every task.

## Building Your Infrastructure Over Time

Design infrastructure grows from real work. Every time a designer on your team makes a decision that an agent wouldn't have made, that's a rule to capture.

**Week 1:** Add `usage` and `never` to your tokens. Document your top 5 page layouts.

**Week 2:** Write composition rules for your most common component pairings.

**Week 3:** Define your state patterns (empty, loading, error) and hierarchy rules.

**Week 4:** Test it. Give an agent the files and ask it to build a page. Where the output diverges from what your team would build, your rules need more definition.

Then keep going. The file grows with every project.

## Contributing

This is a living framework. PRs welcome. Especially interested in:

- Infrastructure files from different product types (e-commerce, fintech, healthcare, developer tools, mobile apps)
- Patterns that caught agent mistakes you didn't expect
- Integration guides for specific AI tools

## Credits & Inspiration

Inspired by [Emmett Shine](https://x.com/emmettshine) and the dual-native brand systems work at [Little Plains](https://littleplains.co). The idea that every deliverable needs both a human-facing and agent-facing layer is the foundation this builds on.

Made out of curiosity. Sharing it because it's useful. Nothing more.

## Disclaimer

This framework is provided for educational and informational purposes only. Templates and examples are starting points, not production-ready systems. You are responsible for adapting these to your specific product, design system, and team workflow.

AI agents can produce unexpected visual output regardless of how they are configured. Human design review remains essential.

## License

MIT. Use it, fork it, make your AI-generated interfaces less generic.
