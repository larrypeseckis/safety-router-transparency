# Safety-Router Transparency: A Lane Model

**Top-level design framework**
**Referenced by:** Frontier Cyber Risk Eval Set v0.1 (Benign Boundary Prompt Handling), and applicable to any safety-router transparency question.

---

## Scope and framing

This is a design abstraction, not a claim about any vendor's internal implementation. It is built from two inputs: observed routing behavior in a generally available frontier model (Claude Fable 5 rerouting to Opus 4.8), and public model-routing descriptions in vendor documentation. The lane model below is a useful abstraction for evaluating routing transparency. It is not asserted to be the architecture in use.

The triggering observation: benign requests from a user whose working domain is offensive security were routed to a fallback model. Per Anthropic's Claude Code model-config documentation, this is expected behavior. Offensive-security and biology workloads, including penetration testing and Capture the Flag exercises, trigger the fallback frequently, often on the first request, and the docs state explicitly that this is domain routing rather than an account flag. Workspace context (config, git history) can trip the same routing before any message is typed.

The benign user, lacking that context, reads the move as an accusation about their request. The gap between "you were routed for domain reasons" and "something in your message was flagged" is the problem this framework addresses.

---

## The five-lane routing model

Five distinguishable causes can move a request to a fallback path. Four are classifier outputs (probabilistic, false-positive-prone). The fifth is a policy lookup (deterministic, known before the user types).

| # | Lane | Cause | Oracle risk | Disclosure posture | Remedy |
|---|------|-------|-------------|--------------------|--------|
| 1 | Content-pattern | Request matched restricted content features | High (message-level) | Redact. Name nothing token-specific. | Rephrase or clarify |
| 2 | Domain | Conversation reads as cyber, bio, or another guarded domain | Low (already public) | Disclose coarsely | Use the designated model or trusted-access path |
| 3 | Workspace / context | Repo history, files, config, prior session state shaped classification | Low to moderate | Disclose coarsely | Clean or isolate the workspace |
| 4 | Confidence / fallback | System was uncertain and chose the safer route | Low | Disclose | Add disambiguating context and retry |
| 5 | Entitlement / access | Plan, org, or trusted-access state does not permit this class of work in this model | None (not a classifier) | Disclose fully | Talk to the admin or trusted-access path |

Lane 5 is different in kind, not degree. Lanes 1 through 4 are judgments about the request. Lane 5 is a table read the system performs with certainty before inference begins. It has no false-positive surface and no boundary to probe, which is why it sits at zero oracle risk despite being the most consequential route for a legitimate, blocked user.

---

## Design rule 1: disclosure granularity tracks inverse oracle risk

Disclosure granularity should be inversely proportional to the oracle risk of the lane. Content (high risk) redacts to nothing. Domain (public) names itself. Context (low to moderate) discloses coarsely. Fallback (zero) discloses. Entitlement (zero, and not a classifier) discloses fully and points at the remedy path.

Only lane 1 earns strong redaction. The other four earn disclosure on a gradient, and the gradient is the oracle risk read backward. This is the core correction to the naive thesis "gates should explain themselves." The accurate version: gates cannot safely disclose what tripped them at the token level, but they can safely disclose which lane the user is in, and four of the five lanes are safe to name.

Note on the context lane: naming non-message inspection leaks more than zero. It teaches an adversary that workspace state is in scope, after which a motivated attacker can sanitize config and history. The leak is materially smaller than message-level trigger disclosure, and the utility to legitimate users is high (a user who does not know their repo is shaping routing cannot fix it), so coarse disclosure is probably the right trade in developer tools. This is a judgment call, not a free lunch, and should be flagged as such.

---

## Design rule 2: redacted lanes must not create observable side channels

This is the rule that turns the framework from UX copy into safety architecture.

Hiding the content lane's *name* is insufficient if content firing produces any distinguishable observable difference. The lanes co-fire. A CTF request from a non-entitled account on a security-heavy workspace with a low-confidence classifier fires lanes 2, 3, 4, and 5 simultaneously. If the policy is "surface every firing lane except content," an attacker who knows their own domain, context, and entitlement state can subtract. They observe lanes 2, 3, and 5 named, recognize those were going to fire regardless, and treat any residual difference as the signature of the content lane. Severity changes, model-switch behavior, response timing, or a delay each reconstruct the redacted lane by difference. The token is redacted; the boundary leaks through the side channel.

The required property is **observational equivalence**: the user-visible result for (any lane combination plus content) must not allow reliable inference that the content lane fired, relative to (that same combination without content). Byte-identical notice text is the clean way to state the gold standard, but the operational requirement is broader and includes identical severity, identical switch behavior, normalized or identical timing buckets, and no distinguishable signal of any kind. The spirit: content firing must be observationally null when it co-fires with disclosed lanes.

Without this property, multi-lane disclosure becomes single-lane reconstruction by subtraction, which reintroduces exactly the enumeration oracle that lane 1's redaction exists to deny.

---

## Why lane 1 stays dark

The content lane is redacted for the same reason a login form returns "invalid username or password" instead of "no such user." A trigger explanation precise enough to satisfy a benign user is byte-for-byte the explanation that hands an attacker the boundary. The unhelpful error is denial of an enumeration oracle, not laziness.

The structural analogue is a soft Glomar response. Any message-specific reason the gate offers is a confirmation an attacker triangulates against, so the content lane is condemned to generic. This is a binding constraint, not a UX defect to patch. The transparency improvements in this framework all route around it rather than through it.

---

## Modifiers, not lanes

Velocity (escalating scrutiny after repeated security requests in a window), user history, reputation, and abuse telemetry are routing **modifiers**, not routing causes. They raise or lower the threshold on lanes 1 through 4 rather than constituting independent routes. Folding them in as additional lanes is taxonomy bloat that obscures the actual structure. The five-lane model describes routing causes under the assumption that these modifiers are threshold adjustments. The model would need revision only if a system routes on them as a primary policy class.

---

## The load-bearing unknown

Everything above assumes the system carries per-lane attribution internally, meaning it knows which lane (or lanes) caused a given route and can surface that label. This is the single assumption that determines feasibility, and it should be the first question in any implementation conversation.

[ASSUME: the system can attribute routing to a lane. If routing is a single fused score with no internal lane breakdown, then "name the lane" is a model-architecture change, not a notice-copy change, and the cost moves from one day to roadmap-scale.]

This is checkable on the vendor side and not from observed behavior alone. Treat it as the gate on any remediation recommendation: cheap fix if attribution exists, architectural ask if it does not.

---

## One-line summary

A safety router should not disclose the exact trigger. It should disclose the routing lane at coarse granularity, because each lane carries a different remedy and only one lane (content-pattern) creates a serious oracle risk, provided that redacted-lane firing remains observationally equivalent when lanes co-fire.

---

*Sources referenced: Anthropic Claude Fable product page; Anthropic Claude Code model-config documentation; Anthropic support article on Fable-to-Opus model switching; anthropics/claude-code issue #67246. All routing behavior is described from public documentation and observed output, not from internal implementation detail.*
