# HANDOFF — Week 05: Neural fields

## Session setup
- Profile: **taste** (CPU; Colab GPU allowance ran out). 4 north wings (13N, 14N, 18N, 19N), scored folds 18 and 19,
  network width 16. Taste numbers cannot be compared with full-profile numbers (different fingerprint).
- No Week 04 HANDOFF was pasted at the start; this session started without one.

## What was built (Tasks 44–55, all complete)
- 44: likelihood in PyTorch (`nll_from_field`); agrees with numpy to ~1e-12 (float64) / ~1e-5 (float32).
- 45: `BeltNet` (MLP, tanh, outputs log B on a −1…+1 scale; starts flat at B = 1e4), numpy adapters.
- 46: warm start onto the Week 3 belt (MSE on the scaled log B).
- 47–48: `BeltLikelihood` Lightning module and `fit_neural`.
- 49: epoch budget on validation cycle 13; deliberate stopping leak on scored cycle 18.
- 50–51: conditioning (standardized log A + hemisphere), `FiLMBeltNet`, learning-rate choice, per-version budgets.
- 52–53: fold runner with cache; paired leaderboard against the champion.
- 54: synthetic held-out wing by thinning (bound = grid maximum × 1.2).
- 55: ridge, envelope peak time, belt centre at s = 0.

## Results (taste profile)
- Unconditional network in sample: −30.28 vs Week 3 belt −33.09 vs champion −41.38 (lower = better).
- Honest epoch budget: 20 (cycle 13 best at epoch 19, then worse).
- Stopping leak (stop at scored cycle 18's own best epoch, 294, vs honest budget): +3.44 nats/hc-yr
  (a later re-run gave +4.77; run-to-run variation).
- Learning rate: 3e-3 chosen. 3e-4 slower and worse (−8.17 at epoch 89); 3e-2 unstable (+10.73 on cycle 13)
  despite the best training score (−52.07): a better training score with a much worse validation score.
- Budgets: none 15, concat 15, FiLM 5 (FiLM overfits soonest).
- In sample: FiLM −52.87 < concat −51.51 < none −39.10.
- Cycle 13 (validation): concat −10.19, FiLM −8.13, none −5.43 (order reversed between FiLM and concat).
- Held out (folds 18, 19): champion −66.00; FiLM −49.68 (paired +16.32 ± 8.26, 0/2 wings);
  concat −45.20 (+20.80 ± 4.59); Week 3 belt −41.77; none −27.50.
- Seed spread (concat, cycle 18, seeds 42/43/44): −38.56, −25.68, −46.13 → spread 10.34. FiLM vs concat gap
  (4.5) is inside it, so a tie. Champion vs best network gap (16.3) is outside it.
- 18N held out: count obs 1138 / network 1005 / champion 1058; centroid 15.18 / 15.64 / 15.37 deg;
  spread 6.70 / 7.78 / 7.19 deg. Both models predict too few events around s ≈ 0 to +1.5 (the broad top
  of the observed wing).
- Amplitude response curves (concat, FiLM): rise smoothly with A through the observed wings, no wiggles.
- Envelope peak vs log A: Week 3 belt 0.000 (by construction), champion −1.71 (its c1 = −2.64),
  network −1.30 with no shift stage. Fitted from 4 wings only.
- Belt centre at s = 0 (strongest wing): Week 3 belt 14.5, champion 12.8, network 16.2 deg. Open question.

## Predictions, checked
1. Plain network worse in sample than the belt — **correct** (−30.28 vs −33.09). Mechanism (no input to
   tell wings apart) confirmed.
2. Conditioned network beats the champion held out — **wrong on taste** (champion better by ~16 nats on
   both wings, outside the seed spread). Likely reason: 3 training wings per fold are too few for a network
   to learn what the champion has written into its formula. The notebook reports a tie on the full profile.
3. FiLM wins among the networks — **direction matched on the fold mean, but within the seed spread (tie)**;
   cycle 13 showed the opposite order.
4. Stopping leak ≈ +2 nats — **right range** (+3.44 / +4.77); mechanism confirmed (best epochs 19 vs 294);
   the test cycle's curve was fairly flat between them, which limited the size.
- Extra: in-sample order FiLM > concat > none — **correct**.
- Region of largest network–belt difference: predicted the peak (s ≈ −1 to +1.5, mid latitudes), little
  difference far from the band. **Not yet checked against Figure 10 (a)/(b).** Caution noted: the map is in
  ln B, so large colours far from the band may not affect events.

## Machine learning (new domain this week) — stated in own words
- epoch = one optimizer step here, because the integral term needs the whole mesh
- training longer plays the role of extra fitted parameters (overfitting); budget chosen on a validation cycle
- validation cycle (13) vs test cycles; stopping on a test cycle is a leak
- a setting (learning rate) can only be chosen on a model that responds to it
- conditioning: area record allowed (independent observable), event times not (the answer being scored)
- tie rule decided before looking; prefer stable over fast when tied
- FiLM vs concat: same information, different place it acts; FiLM has more weights
- needed help with: the hemisphere-decoupling convention (first answer said it would hurt accuracy; it
  would help by ~0.4 nats — the rule protects the claim that each wing is predicted from its own record)

## Open for Week 06
- Answer: what does a negative envelope-peak slope say about strong vs weak cycles, and is it about the Sun
  or about the clock (s = 0 at the 15° crossing)? (The notebook names the effect after the Figure 10 cell.)
- Check the region prediction against Figure 10 (a)/(b).
- Belt centre at s = 0: three parameterizations disagree (14.5 / 12.8 / 16.2 deg).
- If GPU time returns: re-run on the full profile (18 wings) and compare Predictions 2 and 3.
