HANDOFF
turns: 41
learns by: definition with analogy and contrast (short chunks, one question at a time; ADHD and dyslexia noted by learner)

domain: machine learning | level: 3 | milestone: none | anchor: pre-registration
hybrid model | claim: no | prior: none | end: deployed | "hybrid model has an advantage since it is provided a start from the champion"
Fourier features | claim: yes | prior: none | end: introduced | no quote
generative model | claim: no | prior: none | end: misused | "A generative model can produce synthetic data that is bad/not similar to the wing"
synthetic data | claim: yes | prior: none | end: introduced | no quote
superposition | claim: no | prior: none | end: deployed | "in the additive case, it will count just as fully as the first 10"
other deployed: neural field, multilayer perceptron, tensor, automatic differentiation, epoch, initialization, conditioning, validation set, nested, regularization, warm start, confound, capacity
other open: diagnostic, sweep, optimizer, bias-variance tradeoff

domain: statistical inference | level: 3 | milestone: none | anchor: pre-registration
test set | claim: yes | prior: none | end: deployed | "the held-out wing's events were seen previously for the clock's fit"
pre-registration | claim: no | prior: none | end: deployed | "Win: negative and |difference| exceeds max (1.0019, paired SE)"
other deployed: ablation, attribution, identifiability, model selection, held-out log-likelihood, correlation coefficient, paired difference, resolution floor, falsifiable, margin, degenerate, data leakage
other open: decompose, residual, operationalize, threshold, drift timescale, ensemble, coupling

domain: point processes | level: 3 | milestone: none | anchor: none
superposition | claim: no | prior: none | end: deployed | "in the additive case, it will count just as fully as the first 10"
other deployed: self-exciting process
other open: crowding, saturating

Predictions to carry into 08b (all written before any result):
L1: hybrid minus reference is about -5 nats per hemicycle-year. parametric is deliberately unpredicted.
L6: saturating minus additive is about -2.5.
L7: w48d4 minus reference is about -3, and w96d3 minus reference is about -2.
init: cold minus warm is about +5.0, because the network needs the physics handed to it.
Alignment leak: all_data minus reference is about -3.
Section 8: model median finish gap minus Sun median finish gap is about +2 years.
Rule for all of them: win if the sign is right and |difference| exceeds max(1.0019, paired SE), tie at or below that floor, loss if the sign is wrong and beyond it.
Leash and belt-mask rule: |r| of 0.85 or more on log B inside the belt (champion emission above half its maximum) means rebuild. A signed-log magnitude under 0.3 is a nudge, and the in-between zone is decided by shape.
