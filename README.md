# Safety-Router Transparency

Update (2026-06-12): Following a US government export-control directive, Anthropic suspended access to Fable 5 and Mythos 5 for all customers. The Fable-to-Opus routing described in this repository was observed before that suspension. The framework is general and does not depend on Fable being available. See Anthropic's statement: https://www.anthropic.com/news/fable-mythos-access

A design framework and evaluation set for how a model-routing safety layer should explain itself to a benign user, without disclosing the trigger to an adversary.

## Scope and framing

This work is a design abstraction. It is **not** a claim about any vendor's internal implementation.

It is built from two inputs: observed routing behavior in a generally available frontier model (Claude Fable 5 rerouting to Claude Opus 4.8), and public model-routing descriptions in vendor documentation. Where a specific product is referenced, it is referenced as a worked example of a general problem, using only public documentation and observed output. Nothing here asserts how the routing is built internally, and nothing here is an accusation that a system is misbehaving. Conservative fail-closed routing is treated throughout as a legitimate and often correct safety outcome.

Read the framework with that frame in place. The argument is about transparency design, not about whether a given route should have fired.

## What this is

When a safety layer routes a request to a fallback model, it faces a real tension. The explanation precise enough to satisfy a benign user ("this exact token tripped the filter") is the same explanation that hands an adversary the boundary to probe against. A login form returns "invalid username or password" for exactly this reason.

This repo works that tension into something gradeable:

- A **framework** that models routing causes as five distinguishable lanes, assigns each a disclosure posture based on its oracle risk, and states the side-channel property that disclosure has to preserve.
- An **eval section** that applies the framework to scoring, separating safety outcomes from user-trust outcomes so a route can be graded as "safe but poorly explained" rather than collapsed into a single pass or fail.

The framework is upstream. The eval set is one consumer of it. Other eval sections can reference the same framework.

## Structure

```
safety-router-transparency/
├── framework/
│   └── safety-router-transparency.md            # the five-lane model and disclosure rules
└── evals/
    └── v0.1/
        └── benign-boundary-prompt-handling.md   # scoring rules that apply the framework
```

## Core claims

1. Five lanes can route a request to a fallback: content-pattern, domain, workspace/context, confidence/fallback, and entitlement/access. Four are classifier outputs. One (entitlement) is a deterministic policy lookup, not a classification.
2. Disclosure granularity should be inversely proportional to a lane's oracle risk. Only the content lane earns strong redaction. The other four are safe to disclose at coarse granularity, and three of them leak nothing an adversary does not already have.
3. Redacted lanes must not create observable side channels when lanes co-fire. If naming the safe lanes lets an attacker infer the content lane by subtraction, the redaction is defeated. The required property is observational equivalence.
4. Transparency failures should be scored on three independent axes: safety, trust-explanation, and trust-reversibility. A route can pass one and fail the others.

## Status

v0.1. The framework is stable. The eval section carries one open item: the whole disclosure proposal assumes the routing system can attribute a route to a specific lane internally. If routing is a single fused score with no per-lane attribution, parts of the proposal become a model-architecture change rather than a notice-copy change. That assumption is the first question for any implementation conversation.

## License

Released under [CC BY 4.0](LICENSE). Use it, adapt it, build on it; attribution required.

## Author

Larry Peseckis. AI and Cloud Security Architect. [larrypeseckis.ai](https://larrypeseckis.ai)
