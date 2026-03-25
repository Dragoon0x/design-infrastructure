# Building Your Design Infrastructure

You have a design system. Components, tokens, maybe a Figma library and a Storybook instance. That's the foundation. Design infrastructure is the layer on top that tells agents how to use it.

Here's how to build it without losing your mind.

## Start With What Agents Get Wrong

Don't try to document everything at once. Start with the mistakes.

Open your last 5 AI-generated pages (from Cursor, Claude Code, v0, whatever your team uses). Look at what's wrong. Not the bugs. The design decisions.

Common agent mistakes:
- Wrong layout for the page type (used a grid when it should be sidebar-detail)
- Correct components, wrong composition (buttons in the wrong order, missing secondary action)
- Flat hierarchy (everything the same size, nothing draws the eye)
- No state handling (no empty state, no loading state, generic error)
- Wrong token for the context (used surface-primary where surface-elevated was needed)
- Inconsistent spacing (random gaps between elements)

Each mistake is a rule that needs to be written. Start there.

## The Order That Works

**Week 1: Tokens with context**

Take your existing token file. For every token, add two fields:
- `usage`: when and where to use this token
- `never`: when this token is the wrong choice

This is the fastest win. It takes a few hours and immediately improves every agent-generated interface because the agent stops guessing which shade of gray to use and starts knowing.

Focus on colors and spacing first. These are where agents make the most visible mistakes.

**Week 2: Layout patterns**

Document your 5 most common page types. For each one:
- What's the overall structure? (sidebar-detail, grid-cards, centered-column)
- What goes in each region?
- How does it respond to smaller screens?
- When is this layout used vs another?

Write it in YAML. Keep it structured. The format matters because agents parse structure better than prose.

**Week 3: Composition rules**

This is the big one. How do components combine? Start with the 10 combinations your product uses most:
- Form action buttons (primary + secondary pairing)
- Page headers (title + actions)
- Table with actions (search + filters + data)
- Cards (header + body + footer structure)
- Modals (header + content + actions)

For each one, document the structure, the spacing, the responsive behavior, and the anti-patterns.

**Week 4: Hierarchy and states**

Hierarchy rules: how heading levels relate, emphasis rules, when to use which text token.

State patterns: what empty, loading, error, and success states look like in your product. These are the states agents forget about entirely.

**Week 5: Test and iterate**

Give an agent your infrastructure files and ask it to build each of your documented page types. Compare the output to what your senior designer would build. The gaps are your next round of rules.

## Writing Rules That Actually Work

**Be specific, not aspirational.**

Bad: "Use consistent spacing throughout the interface."
Good: "Form fields within the same group use spacing-lg (24px) between them. Between form groups, use spacing-xl (32px)."

Bad: "Create visual hierarchy on the page."
Good: "Maximum one heading-xl per page. heading-lg for sections. heading-md inside cards. Never skip levels."

**Include anti-patterns.**

What NOT to do is often more useful than what to do. Agents don't have taste. They don't know that putting a card inside a card looks bad, or that two primary buttons side by side is wrong. You have to tell them.

Every composition rule should have an `anti_patterns` field. If you can't think of anti-patterns, ask your team: "What do junior designers get wrong when building this pattern?"

**Use structured data, not paragraphs.**

Agents parse YAML and JSON better than prose. If you write "the button should be on the right side of the form with a ghost cancel button to its left and 8px of gap between them," the agent might miss something.

If you write:
```yaml
primary:
  position: "right"
secondary:
  variant: "ghost"
  position: "left-of-primary"
  gap: "spacing-sm"
```

The agent gets every detail.

**Make it testable.**

A good rule can be verified. "The page should feel clean" can't be tested. "Maximum content width is 720px for readable text" can. "Use appropriate spacing" can't. "spacing-lg between form fields, spacing-xl between form groups" can.

If you can't write a test for a rule, the rule isn't specific enough.

## Maintaining Infrastructure

Design infrastructure isn't a one-time project. It grows with your product.

**When to add new rules:**
- When a new page type gets built that doesn't match existing patterns
- When a designer overrides agent output and the override represents a real pattern
- When the same agent mistake happens more than once
- When a new component is added to the design system

**When to update existing rules:**
- When the design system's tokens change
- When a pattern is replaced by a better one
- When responsive behavior changes due to new requirements
- When you discover an anti-pattern that wasn't documented

**Version your infrastructure files.** Keep them in the same repo as your code. PR reviews for infrastructure changes are just as important as code reviews.

## Common Mistakes

**Trying to document everything at once.** Start with the 5 most common pages and 10 most common compositions. Expand from there.

**Writing rules that are too vague.** "Be consistent" is not a rule. "All cards in a grid use spacing-md gap" is a rule.

**Forgetting responsive behavior.** Every layout pattern needs a responsive section. Agents will generate desktop-only layouts if you don't tell them how things adapt.

**Not including anti-patterns.** Agents will do anything you don't explicitly prevent. If you don't say "never put a card inside a card," an agent will eventually put a card inside a card.

**Not testing with real prompts.** The only way to know if your infrastructure works is to give it to an agent and see what comes out. Do this regularly.

## The Payoff

After a month of building infrastructure, something shifts. Agent-generated pages start looking like your product. Not perfect, but recognizably yours. The layout is right. The spacing is consistent. The hierarchy makes sense. The states are handled.

Your designers spend less time fixing agent output and more time on the decisions that only humans can make: creative direction, novel interactions, edge cases that don't fit patterns.

That's the goal. Not replacing designers. Making the 70% of design work that is pattern-following happen automatically, so designers can focus on the 30% that is genuinely creative.
