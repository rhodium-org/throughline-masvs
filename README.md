# throughline-masvs

The **OWASP Mobile Application Security Verification Standard (MASVS)** expressed as a
[throughline](https://pypi.org/project/throughline/) **source** — a standalone,
grounded requirements graph that a consuming project composes with
`tl` from [throughline](https://pypi.org/project/throughline/) 3.11.0 or later.

This repository holds no code. It is a directory of small YAML items with permanent
UIDs, validated by `tl check`. Consumers import it under a namespace and reference
its controls as `masvs:SR-0001`.

## Before you rely on this

**This source is deliberately not ratified.** It is a transcription of a published
standard, not expert advice. Nobody here has judged whether a clause is right for your work.

You can borrow it as it stands while you explore. Before you rely on it in production,
make your own copy, have someone qualified check and ratify the items you use, and point
your project at a tag of that copy. `tl check --deep-strict` (throughline 6.4.0 or later)
names the items that still need ratifying.
[Adopting a published source](https://github.com/rhodium-org/throughline/blob/main/ADOPTING_SOURCES.md)
gives the steps.

- **Checking a control:** find its identifier (`attrs.source_ref`, such as
  `MASVS-STORAGE-1`) in [OWASP MASVS 2.1.0](https://github.com/OWASP/masvs).
- **Sharing your copy:** the control text is under CC BY-SA 4.0. If you share a changed
  version, it must be under the same licence. See [NOTICE](NOTICE).

## Status

This is the **complete MASVS v2.1.0 edition** —
<!-- tl:count type == 'user_requirement' -->
8
<!-- tl:end --> categories and
<!-- tl:count type == 'system_requirement' -->
24
<!-- tl:end --> high-level controls, generated from OWASP's official
machine-readable export and published to [`docs/spec.md`](docs/spec.md):

- `INT-0001` — the root intent (why MASVS exists), `normative: false`.
- Categories `MASVS-STORAGE`…`MASVS-PRIVACY` as `user_requirement`s that `derives_from`
  the intent.
- Every control as a `system_requirement` that `implements` its category, carrying its
  MASVS id in `attrs.source_ref` and the control's rationale in `rationale`.

The counts above are rendered from the live graph by the `tl:count` directive, so
they cannot drift. Re-run [`tools/generate_from_masvs.py`](tools/generate_from_masvs.py)
against a newer OWASP export to extend the graph; it preserves every existing
UID↔id mapping and only allocates UIDs for ids that have none yet.

## Why there are no levels

MASVS **v2** deliberately removed the old L1/L2/R verification levels and moved the
detailed, testable procedures out to the **MASTG** (Mobile Application Security Testing
Guide). MASVS is now the control layer only — 8 categories, 24 high-level controls — so,
unlike `throughline-asvs`, there is **no `attrs.level`**. A consumer that needs concrete
tests composes the MASTG separately.

## Editions

MASVS v1 is retired; this source carries **v2 only** on `main`. A minor revision
(v2.0.0 → v2.1.0) is additive and stays on one graph. Were OWASP to publish a full
restructure, it would become a release branch + tag, the way
[`throughline-asvs`](https://github.com/rhodium-org/throughline-asvs) handles v4 → v5.

## Modelling conventions

- **throughline UIDs are this source's own** (`SR-0001`…), immutable and never the
  MASVS id. The published id lives in `attrs.source_ref` (`"MASVS-STORAGE-1"`).
- **One root intent.** Every category serves the same purpose — a mobile app's security
  can be verified against a consistent baseline — so MASVS is modelled single-root, like
  ASVS (contrast WCAG/AISVS, which carry several genuinely-distinct "why"s and so get
  several roots).

## Composing it

In a consuming throughline project's `throughline.toml`:

```toml
[[sources]]
namespace = "masvs"
url = "https://github.com/rhodium-org/throughline-masvs"
ref = "v2.1.0"
```

(For local side-by-side development you can use `path = "vendor/throughline-masvs"`
instead of `url`/`ref`.)

Then reference a control from your own items:

```yaml
links:
- target: masvs:SR-0001          # MASVS-STORAGE-1, the app securely stores sensitive data
  type: satisfies
```

`tl check` in the consuming project composes this source and resolves the reference.
A `tl` older than 3.11.0 reports it as `namespace-unresolved`.

## Local checks

```sh
pip install throughline
tl check --strict     # the graph must stay sound
tl docs --check       # docs/spec.md must match the graph
```

## Provenance

MASVS is © the OWASP Foundation, licensed CC BY-SA 4.0. This repository's structure,
tooling and configuration are Apache-2.0 (see `LICENSE`); the MASVS control text
reproduced here stays under **CC BY-SA 4.0**, with attribution to the OWASP Foundation, and
has been restructured as a throughline graph. See [NOTICE](NOTICE). Authoritative source:
https://github.com/OWASP/masvs.
