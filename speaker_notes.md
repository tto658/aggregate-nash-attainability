# Speaker Notes & Index Cards (~22–25 Minute Talk)

**Paper:** *Aggregate Nash Attainability and Boundary Equilibria under Behavioral Heterogeneity* (Külpmann, Müller, & Wagner, 2026)  
**Target Duration:** ~22–25 minutes (or ~20 min if you keep the visualization and math-primer slides brisk; if assigned a 15-min slot, you can skip the math-primer and extra demo slides).
**Note:** These are index-card bullet reminders, not a word-for-word script. Pause briefly after every slide—especially after equations and payoff matrices—to let the audience absorb them.

---

## Memorized Opening (Slides 1–2 | ~1.5 min)
> "Hi everyone. Today we are presenting a paper by Philipp Külpmann, Wieland Müller, and Alexander Wagner on *Aggregate Nash Attainability and Boundary Equilibria under Behavioral Heterogeneity*. In experimental and behavioral economics, we often ask whether Nash equilibrium predicts how people play—even when many individuals are not fully rational. This paper gives an exact, surprisingly simple condition for when optimizing agents can compensate for behavioral types in aggregate, and what happens when they can't."

- **Slide 2 (Overview):** Briefly point to the 4 sections (Motivation → Model → Results & Examples → Discussion). Keep it under 20 seconds.

---

## Section 1: Introduction & Motivation (~3 min)

### Slide 3 — Motivation & Research Question (~1.5 min)
- **Two interpretations of mixed NE:**
  - Individual randomization vs. Nash's *mass-action* interpretation (aggregate frequencies in a population).
- **Heterogeneity in the lab/field:**
  - Level-$k$, cognitive hierarchy, uniform randomizers, focal points.
- **Key insight:** Individual deviations don't automatically break aggregate Nash play—optimizers can adjust in the opposite direction.
- **Research question:** When does aggregate play still match a benchmark Nash equilibrium, and what new equilibria can heterogeneity create?

### Slide 4 — Main Findings & Contribution (~1.5 min)
*(Give the punchline early—not a mystery novel!)*
- **Result 1 (Prop. 1):** Benchmark NE survives iff behavioral probability mass $\alpha_i b_i(a_i) \le \sigma_i(a_i)$ everywhere.
- **Result 2 (Prop. 2):** Any *new* aggregate equilibrium lies on the boundary of the feasible set, sustained by behavioral types playing non-optimal actions.
- **Contribution:** Generalizes Alcocer et al. (2020) from 2×2 games with one uniform-mixing population to *any* finite game, *any* behavioral distribution, and *all* Nash equilibria.

---

## Section 2: Model (~3 min)

### Slide 5 (p. 7) — Heterogeneous-Population Setup (~1.5 min)
- Standard finite normal-form game $G$.
- Each role $i$ is a population: $\alpha_i \in [0,1)$ behavioral (fixed $b_i$), $1-\alpha_i$ optimizing (choose $r_i$).
- **Point to equation:** $x_i = (1-\alpha_i)r_i + \alpha_i b_i$ is what everyone actually faces.
- **Pause 2 sec.** Note that $(\alpha_i, b_i)$ is common knowledge, and multiple behavioral types (e.g., level-1 + uniform) simply aggregate into one $\alpha_i b_i$.

### Slide 6 (pp. 8–12) — Visualizing Aggregate Play: Two Actions (~1 min)
- Click through $\alpha_i = 0 \to 1$: aggregate play $x_i$ is a convex combination sliding along the segment between $r_i$ and $b_i$.

### Slide 7 (pp. 13–17) — Three Actions: 2D Simplex Embedded in $\mathbb{R}^3$ (~1 min)
- With 3 actions, $p_1+p_2+p_3=1$ slices a flat 2D triangle inside $\mathbb{R}^3$. Again, $x_i$ slides along the segment from $r_i$ to $b_i$.

### Slide 8 (p. 18) — Equilibrium & Aggregate Attainability (~1.5 min)
- **Def. 1:** Optimizers best-respond to *aggregate* play $x_{-i}$ (not just other optimizers). Existence guaranteed by Nash (1950a) since payoffs are multilinear in $r$.
- **Def. 2:** A benchmark $\sigma \in \mathrm{NE}(G)$ is *aggregate-attainable* if there is an equilibrium $r$ that reproduces $\sigma$ in aggregate.

### Slide 9 (p. 19) — Visualizing Equilibrium: Best-Response Fixed Point (~1 min)
- Intuition for Nash existence in $[0,1]^2$: continuous payoffs $\implies$ upper-hemicontinuous best responses with no gaps $\implies$ curves must intersect at $(r_1^*, r_2^*)$.

### Slide 10 (p. 20) — Math Primer: Simplex, Support, & Multilinearity (~1 min)
- **Quick refresher** before the theorems:
  - $\Delta(A_i)$ is the probability simplex (non-negative weights summing to 1).
  - $\mathrm{supp}(s_i)$ = actions played with positive probability.
  - **Key property (multilinearity):** Expected payoff is linear in your own mixed strategy, so mixing is a best response iff *every* action in the support is a best response.
  - This single property drives both Nash existence of $r$ and the sufficiency proof of Prop. 1.

---

## Section 3: Main Results & Examples (~8.5 min)

### Slide 11 (p. 22) — Proposition 1: Aggregate Nash Attainability (~2 min)
- **Condition:** $\alpha_i b_i(a_i) \le \sigma_i(a_i)$ for all $i, a_i$.
- **Intuition:** Behavioral types "use up" part of the Nash probability budget. Optimizers fill the gap via $r_i(a_i) = \frac{\sigma_i(a_i) - \alpha_i b_i(a_i)}{1-\alpha_i}$.
- **Pause 2–3 sec after equations.**
- **Why it works:** Since $\sigma \in \mathrm{NE}(G)$, any action in $\mathrm{supp}(\sigma_i)$ is a best response; $r_i$ only uses actions in $\mathrm{supp}(\sigma_i)$, so $r_i$ is also a best response!
- **Two corollaries:**
  1. Upper bound $\bar{\alpha}_i$ on behavioral share.
  2. Support restriction: **pure NE is very fragile**—any $\alpha_i > 0$ putting weight off-equilibrium kills it.

### Slide 12 (p. 23) — Example 1: Asymmetric Matching Pennies (~1.5 min)
- **Left (Matching Pennies, $a > 1$):**
  - Mismatcher must play $H$ with prob $\frac{a}{a+1} > \frac{1}{2}$ in NE.
  - Behavioral Matchers always play $H$ ($b_M(H)=1$), behavioral Mismatchers mix 50/50.
  - **Pause after matrix.** Two constraints: $\alpha \le 1/2$ (from Matcher) and $\alpha \le \frac{2}{a+1}$ (from Mismatcher's $T$ probability).

### Slide 13 (p. 24) — Example 2: Coordination Game (~1.5 min)
- Even if behavioral types strongly favor $(U,L)$ ($b=0.8$), putting $0.2$ on $(D,R)$ gives $0.4 \times 0.2 = 0.08 > 0$ off-equilibrium.
- Both pure NE $(U,L)$ and $(D,R)$ are pruned; **only the mixed NE survives** ($0.32 < 1/3$ and $0.08 < 2/3$).

### Slide 14 (p. 25) — Geometry: Relative Interior vs. Relative Boundary (~1.5 min)
- **Point to the triangle:** With 3 actions, $\Delta(A_i)$ is a triangle. Because $\sum x_i = 1$, it is a flat 2D slice inside $\mathbb{R}^3$—that's why we say *relative* interior and *relative* boundary.
- Behavioral types push each edge inward by $\alpha_i b_i(a_i)$, leaving the smaller shaded triangle $D_i(\alpha_i, b_i)$.
- Inside $\mathrm{ri}\,D_i$: optimizers play every action ($r_i > 0$). On $\partial D_i$: at least one action hits $r_i(a_i) = 0$.

### Slide 15 (p. 26) — Proposition 2: New Equilibria Lie on the Boundary (~2 min)
- **Feasible set $D(\alpha, b)$:** Product of those sub-simplices across all roles.
- **Pause 2–3 sec after Prop. 2.**
- **Takeaway:** Any *new* equilibrium must lie on the boundary $\partial D(\alpha, b)$, where non-optimal actions are played *exclusively* by behavioral types ($r_i = 0$).

### Slide 16 (p. 27) — Visualizing Proposition 2: Set-Theoretic View (~1 min)
- Point to the three regions: pruned NE outside $D$, exact coincidence of $H^A$ and $\mathrm{NE}$ inside $\mathrm{ri}\,D$, and new equilibria confined to the boundary ring $\partial D$.

### Slide 17 (p. 28) — Proof Intuition: Why Interior Equilibria Are Nash (~1.5 min)
- Walk through the 4-step chain:
  1. Start in the interior ($x_i > \alpha_i b_i$ everywhere).
  2. Therefore $r_i > 0$ everywhere—**full support**.
  3. By multilinearity, if a best response has full support, *every* action is optimal.
  4. So $x_i$ itself is a best response $\implies x \in \mathrm{NE}(G)$!

### Slide 18 (p. 29) — Example: A New Boundary Equilibrium (~2 min)
- **Left:** 3×3 game with unique mixed NE $(1/3, 1/3, 1/3)$, which still survives ($\alpha = 0.2$, max floor $0.16 < 1/3$).
- **Right:** Yet another equilibrium appears! Optimizers play pure $U$ and $M$ ($r_1=(1,0,0), r_2=(0,1,0)$).
- **Pause after $x_1, x_2$.**
- Why? Behavioral types put $0.16$ on $R$ for player 2, making $U$ uniquely optimal for player 1 ($0.42 > 0.38 > -0.42$), and $M$ uniquely optimal for player 2 ($2.82$).
- Non-optimal actions ($C, D, L, R$) are played *only* by behavioral types.

---

## Section 4: Discussion & Summary (~3 min)

### Slide 19 (p. 31) — Implications & Limitations (~1.5 min)
- **Empirical takeaway:** Don't reject Nash at the aggregate level just because individuals fail individual-level mixing tests. Conversely, aggregate deviations can't be arbitrary—they must occur at boundary actions.
- **Authors' caveat:** Not a selection theorem (optimizers are indifferent among best responses when attaining a mixed NE).
- **Own assessment:** Common knowledge of $(\alpha_i, b_i)$ is strong; in practice, $b_i$ may itself respond to stakes/incentives, and separating $\alpha_i$ from $b_i$ empirically is tricky.

### Slide 20 (p. 32) — Summary (~1.5 min)
- *(Great time-management slide: if short on time, say "Thank you for your attention; here are the three takeaways" and stop.)*
- 1. Survival iff $\alpha_i b_i(a_i) \le \sigma_i(a_i)$.
- 2. Pure NE are pruned by any off-equilibrium behavioral noise.
- 3. New equilibria only emerge on the boundary, sustained by behavioral play.
- **Verbal close:** "Thank you for your attention—we're happy to take any questions."

---

## Anticipated Q&A (5-Minute Question Period)
1. **Q: Why can't optimizers just ignore behavioral types if $\alpha_i$ is small?**
   - *Paper:* For a *pure* NE, even $\alpha_i = 0.01$ on an off-equilibrium action makes exact aggregate recovery impossible, because aggregate play can never put $0$ probability on that action.
2. **Q: Does Proposition 1 guarantee optimizers *will* play the compensating strategy $r_i$?**
   - *Paper:* No—the authors explicitly note it is *not* a selection theorem. At a mixed NE, optimizers are indifferent across all actions in $\mathrm{supp}(\sigma_i)$, so $r_i$ is *a* best response, not the unique one.
3. **Q: What if there are multiple behavioral types (e.g., level-1 and level-2)?**
   - *Paper:* Section 2 shows they collapse without loss of generality into a single $\alpha_i = \sum_k \alpha_i^k$ and $b_i = \sum_k \frac{\alpha_i^k}{\alpha_i} b_i^k$.
4. **Q: How realistic is common knowledge of $(\alpha_i, b_i)$?**
   - *Own assessment:* Strong assumption in one-shot games, more plausible in repeated/market settings or lab experiments where population shares are induced/known (like Alcocer et al., 2020).
