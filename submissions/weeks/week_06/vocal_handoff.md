HANDOFF
turns: 57
learns by: example-in-context (default; not stated by learner)
domain: point processes | level: 3 | milestone: 4 not yet | anchor: Cox process
conditional intensity | claim: no | prior: none | end: deployed | "Conditional intensity implies that the sunspot emergence events are not a poisson proccess right"
history | claim: no | prior: none | end: deployed | "A wing's own events before s is history"
self-exciting process | claim: no | prior: none | end: deployed | "degeneracy between shared-cause rate variation and self-exciting triggering"
Hawkes process | claim: no | prior: none | end: deployed | "hawkes proccess generates those pairs because an initial parent event triggers the temporary spike"
Cox process | claim: no | prior: none | end: misused | "time window with the events causing one another"
branching ratio | claim: no | prior: none | end: deployed | "A branching ratio of more than 1 means the sunspot wing will continuously produce more"
triggering kernel | claim: no | prior: none | end: deployed | "since it may cover events taht a triggering kernel is centered on"
time reversibility | claim: no | prior: none | end: deployed | "a parent child event (because it does not have time reverisbility)"
domain: statistical inference | level: 3 | milestone: 3 reached | anchor: none
nested model | claim: no | prior: none | end: deployed | "the champion and history model and the film and history model are not nested models"
data leakage | claim: no | prior: none | end: deployed | "but a wing's own events after s should be leakage"
degeneracy | claim: no | prior: none | end: deployed | "is a direct measurement of the degeneracy between shared cause rate variation"
domain: solar cycle physics | level: 3 | milestone: 3 reached | anchor: none
active nest | claim: no | prior: none | end: deployed | "rather than true physical triggering within an active nest"
solar rotation period | claim: no | prior: none | end: deployed | "may simply reflect the solar rotation period (roughly 27 days)"
domain: machine learning | level: 3 | milestone: 3 reached | anchor: none
feature engineering | claim: no | prior: none | end: deployed | "it kt keeps the choice strictly as feature engineering"
other deployed: latent field B, frozen mesh (quadrature mesh), hyperparameter; from Week 05: epoch budget, validation cycle, stopping leak, learning rate, conditioning, FiLM
other open: quadrature (as a general term), resolution floor

predictions (written before any Week 06 code was run; not yet checked):
1. Forward and backward pair counts are equal: each backward pair is a forward pair with i and j swapped (possible exception: different start/stop boundaries).
2. Four-way table, row 1: history helps the champion, about zero on the neural field, because the neural field (more parameters) already absorbs clustering that repeats across wings.
3. History gain on the champion = +7 nats per hemicycle-year; floor at least 1.0019 (taste, 2 fold cycles); above the floor.
4. The <= leak = +3.8 nats per hemicycle-year. Event sum rises, integral unchanged; finite because the compensator grows linearly in beta and the event sum only logarithmically.

session notes:
- Profile: taste (CPU), folds 18 and 19.
- Tasks 56-67 written by the learner with corrections. 
- Cox process: the learner's sentence said siblings are "causing one another" (likely meant "without"); not confirmed, so recorded as misused.
- Still open: why n_total is the whole integral term in fit_nu; why the arm must be in the cache key.
- Next session: paste the Week 06 results (asymmetry line, four-way reading, leak, tie check), check each prediction and its mechanism (Section 8), then take a second HANDOFF.
