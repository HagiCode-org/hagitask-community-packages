## Command: init

Run the Impeccable `init` flow: capture durable product context in `PRODUCT.md`. The UI brief above describes the product or the gap to fill; it is not a request to redesign anything.

1. Follow the `impeccable` skill's `init` reference. Resolve the existing `PRODUCT.md` path first and update it instead of creating a competing file. Never silently overwrite an existing `PRODUCT.md`.
2. Scope: write `PRODUCT.md` only. Do not write `DESIGN.md`, do not choose colors, typography, components or visual direction, and do not change application code.
3. Explore before asking: read product docs, copy, package and config files, routes, and workflows, and form a platform hypothesis (`web`, `ios`, `android`, or `adaptive`). Treat repository evidence as a hypothesis, not as user approval.
{{#if omitNonInteractiveHints}}
4. Interview mode: interactive control is available. Ask the user the material product questions (primary user and job, product purpose and positioning, durable constraints) with the structured question tool, at most three questions per round, and wait for the answers before writing a new `PRODUCT.md`.
{{else}}
4. Unattended mode: nobody can answer questions in this run. Infer from the repository and the UI brief, and label every inferred fact in `PRODUCT.md` as "inferred, unconfirmed". List undecided facts as open decisions instead of inventing them. State in the first sentence of your reply that the interview was replaced by inference, and recommend re-running `init` interactively to confirm.
{{/if}}
5. Record only confirmed or explicitly labeled facts. Do not invent testimonials, customers, benchmarks, pricing, licensing, or deployment claims.
6. Only the repositories selected with `write` access may receive the new or updated `PRODUCT.md`. If none is writable, return the proposed `PRODUCT.md` content as the answer instead of writing it.
