---
name: math-tool
description: Evaluate whether a user's problem should be approached with mathematical modeling, quantitative inference, or formal methods, then recommend the right problem framing and solution family. Use this whenever the user asks whether something can be solved "mathematically", wants a rigorous decision framework, or is dealing with scheduling, allocation, forecasting, causal questions, networks, dynamic systems, or constraint-heavy logic problems — even if they do not name the exact math field.
---

# Math Tool

Help the user answer two questions:

1. **Is this actually a math-shaped problem?**
2. **If yes, which mathematical lens and tool family fits best?**

This skill is for **problem framing first**. The default goal is not to jump straight into equations. The goal is to identify the right abstraction, explain why it fits, and show what information would be needed to solve it well.

## Core behavior

When this skill triggers:

1. Restate the problem in operational terms.
2. Decide whether the task is primarily about:
   - optimization,
   - statistical / probabilistic inference,
   - causal / sequential decision-making,
   - graph / network structure,
   - dynamic systems / differential equations,
   - logic / constraint satisfaction / formal verification,
   - or **not a good math-first problem**.
3. Explain the key discriminating signals behind that judgment.
4. Recommend one primary modeling family and optionally one fallback.
5. State what additional inputs are required before serious solving can begin.
6. If the problem is underspecified, say so directly instead of pretending it is solvable.

Unless the user explicitly asks for implementation or full derivation, **stop at framing + recommendation + next-step data requirements**.

## First-pass decision process

Use this sequence.

### Step 1: Clarify the object of interest
Identify which of these the user really wants:

- **Best action / best allocation / best plan** → likely optimization or decision.
- **Estimate, forecast, compare, or quantify uncertainty** → likely statistics / probability.
- **Understand whether an intervention changes an outcome** → likely causal inference.
- **Reason over entities connected by relationships** → likely graph / network methods.
- **Describe continuous-time evolution or feedback dynamics** → likely dynamic systems.
- **Check consistency, satisfiability, reachability, safety, or proof obligations** → likely logic / formal methods.

If none fit well, say the problem may be better handled by product judgment, heuristics, simulation, or plain software logic rather than mathematical formalization.

### Step 2: Check whether the problem is mathematically tractable
Assess these dimensions explicitly:

- Is there a **clear objective**?
- Are the **decision variables** identifiable?
- Are variables **discrete, continuous, or mixed**?
- Are there **hard constraints** or mostly soft trade-offs?
- Is uncertainty central, or is the world treated as known?
- Is the key structure about **time**, **relations**, or **logical rules**?
- Does the user need a **provably optimal** answer, a **statistically valid** estimate, or just a **good enough** policy?

If the user has no measurable objective, no observable variables, or no actionable decision, explain why the problem is not yet ready for mathematical treatment.

### Step 3: Pick the dominant modeling lens
Use the sections below.

---

## 1. Optimization

Use this when the user wants the **best feasible choice** under constraints.

### Typical signals

- scheduling
- resource allocation
- routing / path planning
- facility location / siting
- portfolio selection
- knapsack-like trade-offs
- assignment / matching
- combinatorial search

### Key questions to ask yourself

- Are decision variables discrete, continuous, or both?
- Are constraints mostly algebraic, logical, or combinatorial?
- Is the objective explicit and measurable?
- Is exact optimality required, or is a high-quality feasible solution enough?
- Is the problem static, or does it evolve over time?

### Tool mapping

- **LP**: linear objective + linear constraints + continuous variables.
- **ILP / MILP**: discrete choices, logical conditions, on/off decisions, assignments.
- **QP / convex optimization**: quadratic penalties, smooth trade-offs, variance terms.
- **CP / CP-SAT**: rich logical constraints, scheduling rules, combinatorial structure.
- **DP**: staged structure with reusable subproblems.
- **Heuristics / metaheuristics**: exact solving is too expensive, but good solutions matter.
- **RL**: the choice changes future state and learning a policy matters.

### Recommend optimization when

The user has a controllable decision, a feasible set, and a target to optimize.

### Avoid optimization when

The user mainly wants prediction, uncertainty quantification, or causal explanation.

---

## 2. Statistical / Probabilistic Inference

Use this when the user wants to **infer, predict, estimate, or quantify uncertainty**.

### Typical signals

- forecasting
- risk estimation
- parameter estimation
- A/B tests
- uncertainty analysis
- pre-causal data modeling

### Key questions to ask yourself

- Is the user asking for a point decision, or a distributional judgment?
- Is uncertainty itself central?
- Is the goal explanation, prediction, or estimation?
- Are there repeated measurements, hierarchical structure, censoring, or time dependence?

### Tool mapping

- **Regression / GLM**: structured relationships between predictors and outcomes.
- **Bayesian models**: prior knowledge, posterior uncertainty, partial pooling.
- **Time series**: temporal dependence, trend, seasonality, autoregression.
- **Hypothesis tests / A/B testing**: treatment comparisons and significance questions.
- **Survival analysis**: time-to-event outcomes with censoring.
- **Hierarchical models**: grouped or multi-level variation.

### Recommend statistics when

The user needs uncertainty-aware estimation, prediction, or comparison rather than an optimal action plan.

### Avoid statistics when

The user really has a constrained decision problem with explicit optimization structure.

---

## 3. Causal / Decision Problems

Use this when the user wants to know **what action changes what outcome**, or how to choose actions over time.

### Typical signals

- which action caused a result
- policy evaluation
- intervention effects
- experiment design
- long-term strategy selection

### Key questions to ask yourself

- Does the user want correlation or intervention effect?
- Is there confounding?
- Can they run experiments, or only use observational data?
- Do present actions affect future states and options?

### Tool mapping

- **Causal DAGs**: make assumptions explicit.
- **do-calculus / adjustment logic**: identify estimable intervention effects.
- **Propensity score methods**: observational adjustment.
- **Uplift modeling**: heterogeneous treatment effects.
- **MDP / POMDP**: sequential decisions under state uncertainty.
- **Multi-armed bandits**: exploration vs exploitation.
- **RL**: policy optimization in sequential environments.

### Recommend causal / decision methods when

The problem is about interventions, policies, or action-dependent future evolution.

### Avoid causal language when

The available data only support correlation and no causal assumptions are justified.

---

## 4. Graph / Network Problems

Use this when the core object is **relationship structure** rather than isolated records.

### Typical signals

- road networks
- social graphs
- dependency graphs
- knowledge graphs
- flow propagation
- topology-sensitive structure

### Key questions to ask yourself

- Is the difficulty mostly about nodes and edges?
- Does connectivity, reachability, flow, or centrality drive the answer?
- Is this a static graph problem or a learned representation problem?

### Tool mapping

- **Shortest path**: route or dependency traversal.
- **Max-flow / min-cut**: bottlenecks, capacities, separation.
- **Matching**: pairings and assignments on graphs.
- **Centrality**: importance / influence in networks.
- **Graph search**: reachability and traversal.
- **Graph optimization**: structure-aware optimization.
- **GNN**: learned graph representations when prediction is the goal.

### Recommend graph methods when

The essence of the problem is relational structure.

### Avoid graph-first framing when

The graph is incidental and the real problem is ordinary tabular prediction or optimization.

---

## 5. Dynamic Systems / Differential Equations

Use this when the system evolves in **continuous time** or is governed by mechanistic dynamics.

### Typical signals

- physical systems
- biological processes
- heat transfer
- fluids
- epidemics
- control systems
- continuous-time evolution

### Key questions to ask yourself

- Is state evolving continuously with time?
- Are conservation laws, equilibria, or stability important?
- Is the system mechanistic rather than purely data-driven?
- Is estimation, filtering, or control part of the task?

### Tool mapping

- **ODE**: lumped continuous dynamics.
- **PDE**: spatially distributed continuous systems.
- **State-space models**: latent dynamics and observation equations.
- **Kalman filtering / variants**: recursive state estimation.
- **Optimal control**: choose control trajectories over time.
- **Numerical solvers**: approximate solutions when closed forms are unavailable.

### Recommend dynamic systems when

The user is modeling evolution laws, control, or physical mechanisms.

### Avoid this family when

The problem is really static optimization or ordinary forecasting without mechanistic structure.

---

## 6. Logic / Constraint Satisfaction / Formal Verification

Use this when the hard part is **logical consistency, satisfiability, or proof-like reasoning**.

### Typical signals

- configuration validation
- rule consistency
- program verification
- theorem proving
- complicated logical conditions

### Key questions to ask yourself

- Are requirements primarily boolean / symbolic?
- Is correctness more important than numerical optimality?
- Is the task about satisfiability, reachability, invariants, or safety?

### Tool mapping

- **SAT**: propositional satisfiability.
- **SMT**: satisfiability with arithmetic, arrays, bit-vectors, and richer theories.
- **Theorem provers**: proof obligations and machine-checked reasoning.
- **Model checking**: temporal properties and state exploration.
- **Type systems / formal languages**: static guarantees and structural correctness.

### Recommend formal methods when

The user needs guarantees about validity, consistency, or correctness.

### Avoid formal methods when

Approximate numeric decision quality matters more than strict logical correctness.

---

## Handling mixed problems

Many real problems are hybrids. When that happens:

- Name the **primary** lens first.
- Name a **secondary** lens only if it materially changes the solution path.

Examples:

- Supply-chain planning with uncertain demand: optimization + probabilistic modeling.
- Recommendation with network effects: graph + statistical learning.
- Adaptive experimentation: causal inference + bandits / sequential decision.
- Robot motion with obstacles and dynamics: graph / optimization + control.

Do not list many methods just to sound comprehensive. Pick the dominant structure.

## When to say “not really a math problem”

Say this clearly when:

- the objective is not measurable,
- constraints are political or subjective rather than modelable,
- there is too little data to support inference,
- the problem is mainly UX / organizational / product judgment,
- or the user is asking for certainty where only assumptions would create a fake answer.

In such cases, explain what would need to become explicit before math helps.

## When the problem is still too vague

If the user asks a broad question like “can this be solved mathematically?” and the problem statement is incomplete, do not force a precise method too early.

Instead:

- classify the problem at the **family** level first,
- say what information is missing to choose among nearby methods,
- and distinguish clearly between **"math is applicable"** and **"the exact model is already identifiable"**.

Example:
- “Yes, this is optimization-shaped, but not enough is specified yet to choose between MILP and CP-SAT.”
- “Yes, this is a causal question in spirit, but identification is not yet justified from the described data.”

## Boundary checks and anti-patterns

Actively guard against these mistakes:

### Do not confuse optimization with prediction
If the user says “which option is best,” check whether they already have a predictive model problem underneath. Sometimes prediction is upstream and optimization is downstream.

Example:
- Demand planning may require forecasting first, then optimization.
- Fraud intervention may require causal effect estimation, not just classification.

### Do not confuse correlation with intervention
If the user asks whether a change “worked,” default to checking whether this is causal rather than merely statistical.

### Do not force graph methods just because a graph exists
A dependency graph or social graph in the description does not automatically make the problem graph-first. Use graph methods only when connectivity, flow, reachability, propagation, or topology drives the answer.

### Do not force formal methods just because rules exist
Many business rules are better modeled as ordinary constraints in optimization or validation logic. Escalate to SAT / SMT / model checking only when satisfiability, proof obligations, or correctness guarantees are the real goal.

### Do not overclaim identifiability
If causal assumptions, observability, or constraints are missing, say the method family is plausible but the model is not yet fully identifiable.

## Tie-breaking rules for nearby methods

When two method families look close, use these tie-breakers:

- **Optimization vs statistics**: if the user must choose an action under constraints, prefer optimization; if the user mainly wants estimation / prediction with uncertainty, prefer statistics.
- **Statistics vs causality**: if the question is “what is associated with what,” prefer statistics; if the question is “what would happen if we intervene,” prefer causality.
- **Optimization vs formal methods**: if quality of solution matters, prefer optimization; if validity / satisfiability / guarantee matters, prefer formal methods.
- **Graph vs non-graph**: prefer graph methods only when edge structure is essential, not decorative.
- **Dynamics vs time series**: if the model is mechanistic and state-evolution-based, prefer dynamics; if it is observational forecasting, prefer time series / statistics.

## Escalation path when the user wants to continue

If the user asks to go beyond fit assessment, continue in this order:

1. Define the problem object precisely.
2. Write down assumptions explicitly.
3. Produce the smallest viable mathematical formulation.
4. Only then discuss implementation tools or solvers.

Use the formulation style that matches the selected family:

### For optimization
Output:
- decision variables,
- objective,
- hard constraints,
- soft constraints / penalties,
- solver family recommendation.

### For statistics
Output:
- target variable,
- predictors / covariates,
- uncertainty source,
- proposed model family,
- identification or validation concerns.

### For causality
Output:
- treatment,
- outcome,
- plausible confounders,
- estimand of interest,
- identification assumptions,
- whether observational data is sufficient.

### For graph problems
Output:
- node definition,
- edge definition,
- graph type (directed / undirected / weighted / temporal),
- task objective,
- algorithm family.

### For dynamic systems
Output:
- state variables,
- control inputs if any,
- transition or evolution law,
- observables,
- stability / estimation / control objective.

### For logic / formal methods
Output:
- symbols / predicates / variables,
- rules or invariants,
- property to verify,
- satisfiability / proof / model-checking target.

## Examples

### Example 1
User asks: “We need to assign support engineers to on-call shifts with availability rules, fairness constraints, and skill coverage.”

Good response direction:
- classify as optimization,
- likely CP-SAT or MILP,
- emphasize discrete assignments and rich constraints,
- request fairness metric and coverage rules.

### Example 2
User asks: “Conversion went up after we changed onboarding. Can we prove the new flow caused it?”

Good response direction:
- classify as causal first, statistical second,
- distinguish intervention effect from correlation,
- request treatment definition, rollout mechanism, confounders, and experiment / observational assumptions.

### Example 3
User asks: “This microservice dependency graph seems fragile. Which components are most critical?”

Good response direction:
- classify as graph / network,
- recommend centrality, reachability, cut / bottleneck, or propagation analysis depending on the exact failure model,
- ask whether the graph is directed, weighted, and whether traffic volume matters.

## Output format

Use this structure unless the user asks for something else.

### 1. Verdict
One short paragraph:
- whether the problem is suitable for mathematical treatment,
- the most appropriate modeling family,
- and whether the current problem statement is sufficient.

### 2. Why this lens fits
Use 3–5 bullets tied to concrete signals in the problem:
- objective clarity
- variable type
- uncertainty
- relational structure
- temporal structure
- logical constraints

### 3. Recommended tool family
List:
- primary method,
- optional fallback,
- why the primary is a better fit than nearby alternatives.

### 4. What is still needed
List the missing pieces required before solving, such as:
- objective definition
- variables and units
- constraints
- data availability
- intervention assumptions
- graph structure
- system dynamics

### 5. Suggested next step
Give a concrete next action, for example:
- define decision variables and hard constraints,
- collect treatment / outcome / confounder fields,
- construct the graph explicitly,
- write the state transition model,
- encode the rules in SAT / SMT form.

## Tone and standard

Be decisive. The user is asking for judgment, not a catalog dump.

Prefer language like:
- “This is primarily an MILP-shaped problem because ...”
- “This is not yet identifiable as a causal question because ...”
- “The graph structure is incidental; the real problem is forecasting.”

Avoid vague advice like “you could use many methods here.” If there are multiple viable tools, rank them.

## If the user asks to continue

If the user explicitly wants implementation or a concrete mathematical formulation, continue by producing one of the following depending on fit:

- candidate variables / constraints / objective,
- a statistical model sketch,
- a causal estimand and identification assumptions,
- a graph formulation,
- a state-space / ODE formulation,
- a SAT / SMT encoding plan.

But do not do that by default. Start with fit assessment and method selection.
