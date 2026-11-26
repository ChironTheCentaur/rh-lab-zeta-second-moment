# The mean square of ζ on the critical line (Hardy–Littlewood 1918), in Lean 4

Author: Sky ([@ChironTheCentaur](https://github.com/ChironTheCentaur)). Standalone package, 2026-11-26.

> **AI disclosure.** The Lean proofs and this package were written with AI assistance (Claude, by Anthropic), under
> the author's direction. The result is listed only because the Lean kernel checks it here and `#print axioms`
> shows nothing beyond Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

## The theorem

Hardy and Littlewood (1918): (1/T) ∫₀ᵀ |ζ(1/2 + it)|² dt ∼ log T.

```lean
-- moment k T = 1/T * ∫ t in (0 : ℝ)..(T), ‖riemannZeta (1/2 + I * t)‖ ^ (2 * k)
theorem RiemannZetaMoments.moment_isEquiv₁ : moment 1 ~[atTop] fun T ↦ T.log
```

The definition `moment` and the statement are, token for token, those of google-deepmind/formal-conjectures
(`FormalConjectures/Paper/RiemannZetaMoments.lean`, commit `ea8e3e19`, where the proof is `sorry`).
formal-conjectures is on another Lean toolchain, so the definition is copied (Apache-2.0, see `NOTICE`).
No hypothesis: no RH, no GRH.

It follows from `LeanClassics.ZetaSecondMoment.integral_norm_sq_zeta_half_isEquivalent`,
∫₀ᵀ |ζ(1/2 + it)|² dt ∼ T log T, which comes from |∫₀ˣ |ζ(1/2+it)|² dt − X log X| ≤ C X √(log X) for X ≥ 3
(an Euler–Maclaurin approximation of ζ on Re s = 1/2 and the Montgomery–Vaughan mean value theorem).
The sharper classical error term of Ingham (O(T^{1/2} log T) after the second main term) is **not** proved here.

The mathematics is Hardy and Littlewood's; the formal proof is ours.

## Other Lean proofs we know of (searched 2026-11-26)

| where | what it has |
|---|---|
| google-deepmind/formal-conjectures `RiemannZetaMoments.lean` | the statement, proof `sorry`, no `formal_proof` link |
| this package | formal-conjectures' exact statement, proved |

Searched by GitHub code search (default branches only). "None found" is a search result with those limits, not
proof that nothing exists.

## What is in the package

The import closure of the result, 29 modules (9552 lines of Lean) under their original module names.
`Zeta23/` is a subset of Anthropic's zeta-23-lean (Apache-2.0, `LICENSE.zeta23`, `NOTICE.zeta23`), ported to Lean
v4.35.0. Only Mathlib (pinned at `56a005855ea17e0b0958f73ec801ae140b0a1679`) is fetched at build time. Source commit: `eb3416c5d6de51712ecd7d230d68ad2101710430`.

## Verify it

```
python3 check.py
```

It runs `lake exe cache get` and `lake build` (every module), then:

* `AxiomAudit.lean`: 3 `#print axioms` lines. PASS needs every one to report only standard axioms, and the
  set of reported names to equal the set listed.
* `PlantedSorry.lean`: a planted `sorry` that the audit must report as `sorryAx`, so the audit is shown able to fail.
* `controls/ZetaMomentsFCPlant.lean`: false variants of the statement that must fail at exactly the expected lines,
  beside the true statement, which must be accepted.
* `MANIFEST.sha256`: every checked file hashes to the shipped bytes.

It writes `CHECK_RESULT.json` and exits 0 only on PASS.

On Windows, clone with `git clone -c core.autocrlf=false ...` when checking a pinned older commit; `main` carries a .gitattributes that keeps exact bytes.

Statement fidelity against formal-conjectures itself (needs a clone of it):

```
git clone https://github.com/google-deepmind/formal-conjectures FC
git -C FC checkout ea8e3e198ded6fc73efb7f5653b74b28ac4ae1a8
python3 -I controls/zeta_moments_fc_fidelity.py FC --self-test
```
