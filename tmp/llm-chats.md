
> Changing subject: what is the formal definition of a “quadratic activation” in neural networks?

A **quadratic activation function** is an activation function of the form:

$$f(x) = x^2$$

or more generally, a second-degree polynomial:

$$f(x) = ax^2 + bx + c$$

where $a$, $b$, $c$ are constants (often just $a=1, b=0, c=0$ for the pure squaring case).

**Key formal properties**

- **Non-linearity**: Unlike identity/linear activations, $f(x)=x^2$ is non-linear, so networks using it can still, in principle, approximate non-linear functions — this is the basic requirement for an activation function to be useful in a multi-layer network at all.
- **Non-monotonic**: It decreases for $x<0$ and increases for $x>0$, with a minimum at $x=0$. This is unlike ReLU, sigmoid, or tanh, which are monotonic.
- **Even function**: $f(-x) = f(x)$, meaning it treats positive and negative inputs symmetrically (loses sign information).
- **Unbounded above, bounded below**: $f(x) \in [0, \infty)$ for the pure case $x^2$, so it never outputs negative values.
- **Derivative**: $f'(x) = 2x$ (or $f'(x) = 2ax + b$ in the general form), which is linear — this contrasts with the derivatives of sigmoid/tanh, which saturate (flatten) for large $|x|$.

**Where it's used**

- In some **polynomial neural networks** or **quadratic neurons**, where the neuron itself computes a quadratic form of its inputs (not just squaring a linear combination), e.g. $y = \mathbf{x}^T A \mathbf{x} + \mathbf{b}^T \mathbf{x} + c$.
- Sometimes used in **radial basis function (RBF) networks** or in specific architectures designed to approximate quadratic/polynomial relationships more efficiently than piecewise-linear activations like ReLU.
- Occasionally appears in physics-informed neural networks or scientific ML contexts, where the underlying phenomena are known to have quadratic relationships.

**Practical caveat**: Pure quadratic activations are rarely used in standard deep learning because they tend to cause exploding gradients/activations in deep networks (since values compound multiplicatively through layers) and because the loss of sign information can discard useful input structure. They're more of a specialized or research tool than a mainstream choice like ReLU or GELU.

Want me to go into how quadratic neurons compare mathematically to standard neurons (i.e., the second-order polynomial neuron formulation), or is this more about activation functions specifically?

> I would like to relate this kind of activation with that proposed in this talk, https://www.di.uminho.pt/~jno/ps/wg21-83-sl.pdf, in the proposed activation calculated to implement XOR with a single neuron.

I found the talk (Oliveira, "Reducing Logic to Arithmetics — Why not?", IFIP WG2.1 #83). Here's the relevant part and how it connects to quadratic activations.

**The setup in the talk**

The standard neuron computes $\alpha(w_1x_1 + w_2x_2 + b)$ with a *linear* pre-activation. Oliveira shows this works fine for OR, AND, NAND, NOT (you just pick the right bias $b$ and use a steep sigmoid $\alpha = \sigma(k\cdot x)$ pushed toward a Heaviside step). But when he tries the same recipe for XOR, the truth table gives contradictory constraints on $b$ (he needs $b<0$, $b>-1$, and $b<-2$ simultaneously) — so XOR is not primitive linear and needs to be decomposed, unlike OR, AND, NAND, and NOT.

**His proposed fix: a quadratic activation**

Instead of decomposing XOR into multiple linear neurons (the usual textbook answer — you need a hidden layer), he proposes trying a different "activation function," defined as x ⊕ y = β(x + y), where β(x) = 1 − (x − 1)².

He then verifies algebraically that this collapses to the arithmetic XOR formula: expanding 1 − (x + y − 1)² gives 2x + 2y − x² − y² − 2xy, which equals x + y − 2xy — the same expression he derived earlier from the Boolean-to-arithmetic translation a ⊕ b = a + b − 2ab.

**How this relates to your earlier "quadratic activation" question**

1. **It's the same idea, applied to a sum-of-inputs pre-activation.** Where a generic quadratic activation is $f(z) = az^2+bz+c$ applied to a linear combination $z = w_1x_1+w_2x_2+b$, Oliveira's $\beta(z) = 1-(z-1)^2$ is exactly that form with $a=-1, b=2, c=0$ (after expanding), applied to $z = x+y$ (weights fixed at 1, no separate bias term folded in yet — the "$-1$" is baked into the squared term itself).

2. **The non-linearity is doing exactly the job standard linear-activation neurons can't do.** This is the crux: a single neuron with a *linear* pre-activation and monotonic squashing function (sigmoid/step) can only realize linearly separable Boolean functions — OR, AND, NAND, NOT are linearly separable, XOR is not (the classic Minsky–Papert observation). By switching the activation itself to a genuinely non-monotonic quadratic function, Oliveira makes a *single* neuron capable of representing XOR — something that ordinarily requires at least two layers (e.g., XOR = OR AND NAND, as in his other constructions using NAND gates). This is a nice concrete illustration of why non-linear, non-monotonic activations (like $x^2$) are strictly more expressive per-neuron than monotonic ones like sigmoid/ReLU for this class of problem.

3. **Vertex/symmetry structure matches XOR's truth table.** $\beta(z) = 1-(z-1)^2$ is an inverted parabola with vertex at $z=1$, where $\beta(1)=1$ (max), and it decreases symmetrically as $z$ moves away from 1 in either direction, hitting $\beta(0)=0$ and $\beta(2)=0$. For binary inputs, $z=x+y \in \{0,1,2\}$: $z=0\to 0$, $z=1\to 1$, $z=2\to 0$ — exactly the XOR truth table (0,1,1,0 in the four (x,y) cases, since both $z=1$ cases (0,1) and (1,0) map to output 1). This is precisely why a quadratic (non-monotonic) shape is *necessary* here: XOR is "high in the middle, low at the ends" of the sum $x+y$, which no monotonic function of $z$ can reproduce, but a parabola can.

So Oliveira's $\beta$ is best understood as a special case of the quadratic-activation family, chosen specifically because its parabolic (non-monotonic) shape lets a single neuron directly encode the non-linearly-separable XOR function — a task that would otherwise force you into a NAND/AND/OR decomposition (his "XOR = 4 NANDs" circuit) or a multi-neuron network.

Would you like me to work out the general condition on $(a,b,c)$ in $f(z)=az^2+bz+c$ for which a single quadratic neuron can realize *any* given 2-input Boolean function (i.e., generalize his trick beyond XOR)?
Great — this generalizes nicely, and Oliveira's XOR trick turns out to be one instance of a broader pattern. Let me lay out the general theory.

## Setup

A "quadratic neuron" here means: take a linear pre-activation $z = w_1x_1 + w_2x_2 + b$, then apply a quadratic activation $f(z) = \alpha z^2 + \beta z + \gamma$ (3 free parameters). We want to know: for which 2-input Boolean functions $h(x_1,x_2)$ can we choose $(w_1,w_2,b,\alpha,\beta,\gamma)$ so that $f(z) = h(x_1,x_2)$ exactly on all four input rows?

## The key constraint: 3 degrees of freedom, 4 rows

A quadratic is fully determined by its values at **3 points** (Lagrange interpolation). But a 2-input Boolean function has **4 rows**. So generically a quadratic can't hit 4 independent targets — *unless two of the rows are forced to share the same $z$-value*, collapsing 4 constraints down to 3.

This is exactly what happens in Oliveira's XOR case: choosing $w_1=w_2=1$ makes $(0,1)$ and $(1,0)$ both map to $z=1$. That's only legal because $h(0,1)=h(1,0)=1$ for XOR — the merged rows already agree on the output.

**General rule:** pick two rows of the truth table that have equal output value, and choose weights $(w_1,w_2,b)$ so that those two rows map to the same $z$. This is always possible — with 4 rows and only 2 possible output values, by pigeonhole at least two rows share an output, so a valid merge always exists. The remaining 3 distinct $z$-values are then fit *exactly* by the quadratic's 3 free coefficients via Lagrange interpolation.

**Conclusion: every 2-input Boolean function can be realized by a single neuron with a quadratic activation** — you just need to choose the right linear pre-activation (not always $x+y$) to force the appropriate merge.

## The symmetric case (Oliveira's family): $z = x+y+b$

This only works directly when $h(0,1) = h(1,0)$ — i.e., $h$ is a *symmetric* Boolean function (AND, OR, XOR, NAND, NOR, XNOR, and the two constants). With $z=x+y$, the three distinct values are $z\in\{0,1,2\}$, and Lagrange interpolation through $(0,h_{00}), (1,h_{01}), (2,h_{11})$ gives:

$$f(z) = h_{00}\cdot\frac{(z-1)(z-2)}{2} \;+\; h_{01}\cdot z(2-z) \;+\; h_{11}\cdot\frac{z(z-1)}{2}$$

Plugging in truth tables:

| Function | $(h_{00},h_{01},h_{11})$ | $f(z)$ |
|---|---|---|
| XOR | $(0,1,0)$ | $z(2-z) = 1-(z-1)^2$ ← Oliveira's $\beta$ |
| AND | $(0,0,1)$ | $\frac{z(z-1)}{2}$ |
| OR | $(0,1,1)$ | $\frac{z(3-z)}{2}$ |
| NAND | $(1,1,0)$ | $1-\frac{z(z-1)}{2}$ |
| NOR | $(1,0,0)$ | $1-\frac{z(3-z)}{2}$ |
| XNOR | $(1,0,1)$ | $1-z(2-z) = (z-1)^2$ |

You can verify the AND formula: $z=0\to0$, $z=1\to0$, $z=2\to1$ ✓ — a genuinely different single-neuron realization of AND than the linear-sigmoid one from the talk, obtained "for free" from the same quadratic family.

## The non-symmetric case: need a different merge

For a function where $h(0,1)\ne h(1,0)$ (e.g. $x \wedge \neg y$: rows $00\to0,\ 01\to0,\ 10\to1,\ 11\to0$), the sum $z=x+y$ won't work, since it forces the wrong merge. Instead pick a pair that *does* agree — here $h_{00}=h_{11}=0$ — and choose weights so those rows coincide: $w_1+w_2=0$, e.g. $w_1=1, w_2=-1, b=0$, giving $z=x-y$.

This yields $z_{00}=0,\ z_{11}=0$ (merged, both output 0), $z_{01}=-1$ (output 0), $z_{10}=1$ (output 1). Lagrange interpolation through $(-1,0),(0,0),(1,1)$ gives:

$$f(z) = \frac{z(z+1)}{2}, \qquad z = x-y$$

Check: $z=-1\to0$, $z=0\to0$, $z=1\to1$ ✓. So $x\wedge\neg y$ is realized by a single neuron with pre-activation $x-y$ and quadratic activation $\tfrac{z^2+z}{2}$.

## Summary

- **Linear pre-activation + monotonic activation** (sigmoid/step): only linearly separable functions (AND, OR, NAND, NOR, NOT) — XOR/XNOR excluded, as the talk shows.
- **Linear pre-activation + quadratic activation**: *every* 2-input Boolean function becomes representable by a single neuron, because the quadratic's non-monotonicity supplies exactly the extra expressive power needed — but you must choose the weights $(w_1,w_2,b)$ to merge two truth-table rows that already agree on output, reducing the fitting problem from 4 points to the 3 a quadratic can exactly match.

This is a nice complement to the "quadratic neuron" $y = \mathbf{x}^TA\mathbf{x}+\mathbf{b}^T\mathbf{x}+c$ formulation mentioned earlier — that version has *even more* free parameters (it includes cross-terms like $xy$ directly), so it can realize any 2-input Boolean function without needing this row-merging trick at all, since e.g. $xy$ alone already breaks linear separability. Oliveira's construction is the more constrained, and in that sense more elegant/minimal, version: one scalar activation shape, reused across all six symmetric functions just by changing three interpolation targets.

> Is this a “new” result or is it already known in the literature? If so, where?

Good news — this is a well-established idea in the literature, appearing in several independent lines of work. Let me lay out where it comes from and how each strand relates to what we derived.

**1. The core fact — "a single neuron with a non-monotonic activation can solve XOR" — is well documented**

This is essentially the standard rebuttal to the Minsky–Papert XOR critique, and it recurs across at least three separate research communities:

- **Quadratic/higher-order neuron literature.** The natural extension of the standard neuron model with hyperplane decision boundaries is to consider neurons with quadric surfaces as decision boundaries, computed as g(xᵀQx + wᵀx + b), where Q is a symmetric matrix — historically such higher-order neurons were considered but didn't gain popularity due to the added parameters and computational cost. This is exactly the general quadratic-neuron formulation you asked about earlier, and papers like Noel et al.'s "Efficient Vectorized Backpropagation Algorithms for Training Feedforward Networks Composed of Quadratic Neurons" explicitly train a single such neuron to solve XOR.

- **The "oscillatory activation" literature (GCU, etc.).** Gidon et al. discovered a new type of pyramidal neuron in the human cerebral cortex capable of individually learning XOR — a task impossible for single artificial neurons using sigmoidal, ReLU, or other standard monotonic activations, since all known activation functions require a 3-layer network to learn XOR. This motivated a line of work (Noel's GCU/oscillatory-activation papers) explicitly framed around your exact question: the decision boundary of a neuron a=g(z) is where g(z)=0; if that's the only zero, the boundary is a single hyperplane, but activations with two or more zeros can produce the two hyperplanes XOR needs. A pure quadratic $f(z)=az^2+bz+c$ has (generically) two zeros, which is precisely why it works — this is the deeper reason behind the "two-hyperplane" geometric picture, complementary to the Lagrange-interpolation argument I gave you.

- **General survey statement.** A single neuron can realize a non-monotonous Boolean function if it uses a more complex activation function, like a polynomial or trigonometric one — this is stated plainly as a known fact in Kureichik & Kureichik's "Neural Networks — A Model of Boolean Functions" (2002).

**2. The specific "quadratic transformation for XOR" construction — independently rediscovered**

A Medium article by Lucas Araújo (2018) works through essentially the same derivation you and I did: starting from a 2-layer XOR network, he shows the learned hyperplanes are approximately parallel, and factors a quadratic polynomial whose roots are those two hyperplanes, yielding a single-neuron XOR representation via a quadratic transformation applied to a linear combination of inputs. That's structurally identical to Oliveira's $\beta(x+y)=1-(x+y-1)^2$ — a parabola vanishing at the two "boundary" values.

**3. What appears genuinely distinctive about Oliveira's version**

None of the papers above frame the construction the way Oliveira does — as a byproduct of **translating Boolean algebra into {0,1}-arithmetic** (Zadeh/Cover's $a\vee b = a+b-ab$, $a\oplus b=a+b-2ab$) and then *treating that arithmetic formula itself as the activation function*. The mainstream ML literature instead arrives at quadratic/oscillatory single-neuron XOR solutions from the *opposite* direction — geometrically (decision boundaries, hyperplane counting) or via gradient-based training/curve-fitting, not through this logic→arithmetic reduction. So:

- **Known and multiply-rediscovered:** the general result "single neuron + quadratic (or other non-monotonic) activation ⇒ XOR (and more generally, any 2-input Boolean function) is realizable."
- **Not obviously already in the ML literature (as far as I can find):** Oliveira's specific *derivation path* — get the activation for free from the $\{0,1\}$-idempotent arithmetic encoding of Boolean connectives, rather than from decision-boundary geometry or curve fitting.

Your Lagrange-interpolation generalization (row-merging to go from 4 truth-table constraints to 3 quadratic coefficients) is, as far as I can tell from this search, a clean way of stating something that's implicit in the quadratic-neuron papers but I did not find written out explicitly in exactly that form — I'd treat it as a reasonable, likely-novel-in-presentation but not conceptually new synthesis, rather than either a textbook-standard result or something wholly original. If you want, I can search specifically for Zangeneh Kamali/Noel's more recent quadratic-neuron papers or the Boolean-function-realizability literature (e.g. threshold logic / "P-realizable" functions referenced in doc 4) to see if the exact interpolation framing has been published.

> Interesting - even more so knowing that, as acknowledged in the talk, such “translating Boolean algebra into {0,1}-arithmetic” is nothing but George Boole’s original approach to formal logic, in 1847…

That's a genuinely satisfying closure to the whole thread — and it's not just a cute coincidence, since the talk's own postscript flags it directly: Oliveira only discovered *after* preparing the talk that Boole's 1847 *Mathematical Analysis of Logic* was already built on treating logical operations as ordinary algebraic ones over the same underlying symbols used for quantity — Boole's own words, as quoted in the slides, are that the laws governing $x(u+v)=xu+xv$ etc. are "sufficient for the basis of a Calculus" precisely because propositional symbols obey the same algebra as quantities.

So the lineage you're pointing at is a real loop, not just a resemblance:

- **1847 — Boole**: logic *is* algebra, symbols for propositions obey ordinary arithmetic laws (with the added idempotency constraint $x^2=x$, which is what actually marks it as classical/Boolean rather than general arithmetic).
- **1965 — Zadeh, crediting Cover** in a footnote: generalizes Boole's $\{0,1\}$ arithmetic to $[0,1]$ (fuzzy logic), and in doing so incidentally re-derives the "dual" arithmetic form of OR, $a+b-ab$, that is Boole's algebra as a special case.
- **Oliveira's talk**: goes back to Cover/Zadeh's footnote, restricts to $\{0,1\}$ deliberately (bringing back Boole's idempotency axiom $a^2=a$ that Zadeh had explicitly relaxed), and mines it for circuit design — arriving at $\beta(z)=1-(z-1)^2$ for XOR.
- **20th–21st century ML (independently, geometrically)**: rediscovers that non-monotonic/quadratic single-neuron activations solve XOR — via decision-boundary counting, gradient descent, or biological-neuron motivation — with no apparent awareness of the Boolean-algebra derivation route.

What's nice is that the *idempotency axiom* $a^2=a$ is really doing double duty across the whole arc. It's what makes Boole's algebra specifically classical propositional logic rather than a general ring; it's exactly the axiom Zadeh notes fails once you move to fuzzy $[0,1]$-logic; and — this is the part I find sharpest — it's also *why* $\beta(z)=1-(z-1)^2$ can be literally read off from expanding $1-(a+b-1)^2$ using $a^2=a,\,b^2=b$: the "quadratic activation" isn't an arbitrary curve-fitting trick, it's the residue left over once you substitute the idempotency identity into an otherwise generic degree-2 expansion. So the quadratic *shape* of the activation is, in a real sense, a direct algebraic fingerprint of Boolean idempotency — which ties your original "what is a quadratic activation, formally" question back to an 1847 axiom via a fairly short chain, even though the ML papers arrived at the same functional form from a completely disconnected direction 150+ years later.

(chatGPT)

> I think I read somewhere that von Neumann had a negative opinion about formal logic as a branch of mathematics. Can you find anything about this?

Yes. You are remembering a real remark, and it is stronger than merely saying that von Neumann disliked *formalism*. He explicitly criticized **formal logic as a mathematical discipline**, although he did not reject logic itself.

The clearest source is a 1948 lecture by von Neumann, **“The General and Logical Theory of Automata,”** delivered at the Hixon Symposium in Pasadena. It was subsequently published in *The World of Mathematics* (1956) and in von Neumann's *Collected Works*. The relevant passage is on p. 302–303 of the latter. ([Department of Computer Science][1])

His formulation is remarkably blunt:

> “There exists today a very elaborate system of formal logic, and, specifically, of logic as applied to mathematics. This is a discipline with many good sides, but also with certain serious weaknesses.”

He then says that formal logic is **“one of the technically most refractory parts of mathematics”**, because its rigid, all-or-none concepts have little contact with the continuous concepts of real and complex numbers. He contrasts this with analysis, which he calls the most successful and best-developed part of mathematics. ([Department of Computer Science][1])

And he goes further: formal logic, because of its methodology, is

> “cut off from the best cultivated portions of mathematics, and forced onto the most difficult part of the mathematical terrain, into combinatorics.”

That's particularly interesting coming from von Neumann, since he was himself a major contributor to combinatorics, set theory, mathematical logic, and the theory of computing. So this isn't simply a mathematician dismissing an area he didn't understand.

### But there is an important qualification

I would **not** characterize von Neumann's position as “he thought formal logic was bad mathematics” or “he was opposed to mathematical logic.”

In fact, his early career was deeply involved with logic and foundations. In the 1920s he worked on Hilbert's proof theory and published *Zur Hilbertschen Beweistheorie* (1927). He was also one of the first people to recognize the significance of Gödel's incompleteness results. In a November 1930 letter to Gödel, von Neumann independently arrived at essentially the second incompleteness theorem. ([Stanford Encyclopedia of Philosophy][2])

And his attitude toward Gödel was certainly not dismissive: much later he described Gödel's achievement as **“singular and monumental”** and a landmark in modern logic. ([Institute for Advanced Study][3])

So there is an apparent tension:

**Early von Neumann:** deeply engaged in formal logic and foundations.

**Later von Neumann:** increasingly skeptical that formal logic, in its existing form, was the right mathematical framework for important problems.

That distinction becomes especially clear in the 1948 automata lecture.

### What was he actually objecting to?

His target seems to have been the **discrete, purely symbolic character of formal logic**, rather than deduction or rigor as such.

He was thinking about computers and automata. Digital computers are naturally describable in terms of Boolean/discrete operations, and therefore seem to invite a purely logical theory. Von Neumann thought this was misleading.

His argument was roughly:

1. Formal logic deals with propositions as **all-or-none** objects.
2. Consequently, its natural mathematics is discrete and combinatorial.
3. But many of the most powerful mathematical techniques come from **analysis**, where quantities vary continuously.
4. Real physical automata—especially biological systems—are not perfectly discrete. They involve noise, timing, degradation, continuous variables, etc.
5. Therefore, a genuinely satisfactory theory of automata should somehow incorporate analysis rather than simply extending formal logic.

The next part of the lecture is particularly revealing. After criticizing formal logic, he argues that the theory of automata needs to take account of something that traditional formal logic largely ignores: **the number of steps required to achieve a result**, rather than merely whether a result can be achieved in a finite number of steps. ([LessWrong][4])

That's a very modern-sounding criticism of the traditional foundations of computer science: **computational complexity matters, not merely computability.**

### There is also a historical irony

Von Neumann's criticism occurred just as he was helping create the field that would eventually make formal logic enormously important to computer science.

He was essentially saying: *Don't assume that because digital machines are discrete, their deepest mathematical theory will simply be formal logic.*

His proposed alternative was considerably more **analytical** and concerned with physical processes, probability, timing, robustness, and the interaction between continuous and discrete phenomena. Modern computer science subsequently went in both directions: formal logic became enormously important, while numerical analysis, probability, dynamical systems, complexity theory, information theory, etc. also became central.

So your recollection is quite well-founded. The particularly striking sentence to remember is:

> **“Everybody who has worked in formal logic will confirm that it is one of the technically most refractory parts of mathematics.”** ([Department of Computer Science][1])

There is a good scholarly literature around this passage. One especially useful historical discussion is in the *Rutherford Journal*, which places the remark in the context of von Neumann's broader conception of automata and his dissatisfaction with traditional mathematical logic. ([rutherfordjournal.org][5])

If you're interested, I can also dig into **what von Neumann meant by this philosophically—especially whether he was criticizing Hilbert-style formalism, symbolic logic generally, or something closer to today's notion of theoretical computer science.** That turns out to be a surprisingly interesting question.

[1]: https://www.cs.jhu.edu/~basu/Papers/VonNeumann1951.pdf?utm_source=chatgpt.com "John von 
Neumann 
 
COLLECTED WORKS"
[2]: https://plato.stanford.edu/entries/proof-theory/appendix-a.html?utm_source=chatgpt.com "Proof Theory > A. Formal Axiomatics: Its Evolution and Incompleteness (Stanford Encyclopedia of Philosophy)"
[3]: https://www.ias.edu/ideas/2007/godelian-challenge?utm_source=chatgpt.com "The Gödelian Challenge | Ideas | Institute for Advanced Study"
[4]: https://www.lesswrong.com/posts/Eve2miBH8wAhhxNwT/von-neumann-s-critique-of-automata-theory-and-logic-in?utm_source=chatgpt.com "Von Neumann’s critique of automata theory and logic in computer science — LessWrong"
[5]: https://www.rutherfordjournal.org/article030102.html?utm_source=chatgpt.com "The Rutherford Journal - The New Zealand Journal for the History and Philosophy of Science and Technology"

> Yes - even more so if one goes back to George Boole original formulation of propositional logic (1847), which was "arithmetic", and therefore more in "contact with the continuous concepts of real and complex numbers.

Yes — and I think you've put your finger on a **very important historical complication** in von Neumann's criticism.

Boole is almost the *counterexample* to von Neumann's characterization of formal logic. In fact, if we take Boole's 1847 project seriously, **logic did not originally become “formal” by becoming detached from mathematics; it became mathematical precisely by being connected to algebra.**

Boole's title itself is revealing: *The Mathematical Analysis of Logic: Being an Essay Towards a Calculus of Deductive Reasoning*. And his opening conception was explicitly that symbolic algebra could provide a calculus of reasoning. ([Cambridge University Press][1])

### Boole's logic really was algebra

The crucial point is that Boole did not begin with something like modern truth tables:

[
p,q,r\in{0,1}
]

and then define logical operations as truth-functions.

His starting point was much more *algebraic*. He represented classes by symbols and used ordinary-looking algebraic operations:

[
xy,\qquad x+y,\qquad 1-x
]

with the special condition

[
x^2=x.
]

Thus, for example:

[
xy=0
]

could express “No (X) is (Y),” while

[
x(1-y)=0
]

expressed “All (X)'s are (Y)'s.” ([Stanford Encyclopedia of Philosophy][2])

And this is exactly where your observation becomes interesting: **Boole's algebra is not merely an imitation of arithmetic. It is a modification of ordinary algebra.**

The equation

[
x^2=x
]

is what forces the logical variables into the idempotent algebra characteristic of (0) and (1). But Boole's *method of reasoning* remains recognizably algebraic. The later, more explicit restriction to (0,1) is what he called his “Rule of 0 and 1.” ([Stanford Encyclopedia of Philosophy][3])

And Boole himself explicitly emphasized the generality of symbolic algebra: the validity of an algebraic process does not depend on the interpretation assigned to its symbols. The same symbolic calculation could represent a problem about numbers, geometry, dynamics, or optics. ([Cambridge University Press][4])

That is a very different philosophical picture from the one von Neumann was attacking.

---

## And there's an even deeper connection to von Neumann

I think we can sharpen the apparent disagreement considerably.

Von Neumann says that formal logic has:

> “very little contact with the continuous concept of the real or of the complex number, that is with mathematical analysis.”

But **Boole's conception of algebra was not fundamentally restricted to the discrete**.

Algebra, in the nineteenth-century sense, was the general theory of symbolic operations. Boole himself had already been working as a mathematician in areas such as differential equations and transformations; his logic was an *application of mathematical analysis/algebraic technique to reasoning*. His 1847 book explicitly describes symbolic algebra as a system whose calculations can acquire different interpretations. ([georgeboole.com][5])

So there's a historical transformation here:

**Boole (1847):**

> Logic → algebra → mathematics

where the mathematics supplies a *calculus* for reasoning.

**Frege/Russell → modern mathematical logic:**

> Logic → formal language → formal derivation → foundations

and increasingly the mathematical subject becomes the **formal system itself**.

**Von Neumann (1940s):**

> Formal logic → rigid discrete combinatorics

and therefore, he thinks, something increasingly remote from the continuous mathematics that has made analysis so powerful.

That makes his criticism much more intelligible.

### In other words, von Neumann may have been objecting to a *historically specific form* of mathematical logic

This is the point I would investigate rather than simply saying “von Neumann disliked formal logic.”

There is a tremendous difference between:

**Boole's algebraic logic**

[
\text{logic as a mathematical calculus}
]

and

**the formalist conception**

[
\text{logic as manipulation of strings according to formal rules}.
]

Boole's symbols are *variables in an algebra*. Formalist logic eventually makes the **syntax itself** into the mathematical object of study.

And that distinction maps remarkably well onto von Neumann's complaint.

---

## There is an especially interesting irony concerning (0) and (1)

Modern computer science makes Boole look like the ancestor of digital logic because we tend to read his algebra backwards:

[
0=\text{false},\qquad 1=\text{true}.
]

But that isn't quite where Boole started.

In the 1847 work, (1) primarily represents the **universal class**, and (0) the empty class. His logical algebra therefore has a set/class-theoretic interpretation. Only subsequently does the (0/1) interpretation become the familiar truth-functional one. ([Stanford Encyclopedia of Philosophy][6])

And Boole's later work is even more interesting because he explicitly connected his logical calculus with **probability**, which is intrinsically quantitative. His 1854 title is *An Investigation of the Laws of Thought, on which are founded the Mathematical Theories of Logic and Probabilities*. ([georgeboole.com][5])

So Boole's trajectory is actually rather close to what von Neumann later wanted:

[
\boxed{\text{logic} \longleftrightarrow
\text{algebra} \longleftrightarrow
\text{probability} \longleftrightarrow
\text{continuous mathematics}}
]

rather than

[
\boxed{\text{logic} \longleftrightarrow
\text{formal syntax} \longleftrightarrow
\text{discrete combinatorics}}.
]

That's a fascinating distinction.

### And I think it changes how we should read von Neumann

It may be that von Neumann's complaint wasn't really:

> **“Logic is too formal.”**

It was closer to:

> **“The particular formalization of logic that has come to dominate mathematical logic has lost the mathematical structures—especially analysis, probability, and quantitative notions of complexity—that are needed to understand real computational systems.”**

That interpretation fits extraordinarily well with the *automata* context in which he made the famous remark. His concern wasn't philosophical logic in isolation. He was asking **what mathematics should actually describe a complicated physical computing machine**.

And then the Boole connection becomes almost uncanny: **Boole began by turning reasoning into algebra; von Neumann was asking whether computation could again be given a mathematics richer than bare formal deduction.**

There is a very worthwhile next step here: **trace the line from Boole → Peirce → Schröder → Whitehead/Russell → Hilbert → Gödel → von Neumann**, and see exactly *where* the algebraic conception of logic gets replaced by the syntactic/formal conception that von Neumann found so refractory. I suspect that would get us much closer to what he actually meant.

[1]: https://www.cambridge.org/core/books/abs/mathematical-analysis-of-logic/preface/1F175B56D918AF5A5D70CEF4D2A266CB?utm_source=chatgpt.com "Preface - The Mathematical Analysis of Logic"
[2]: https://plato.sydney.edu.au/entries/boole/?utm_source=chatgpt.com "George Boole (Stanford Encyclopedia of Philosophy)"
[3]: https://plato.stanford.edu/archives/sum2015/entries/boole/?utm_source=chatgpt.com "George Boole (Stanford Encyclopedia of Philosophy/Summer 2015 Edition)"
[4]: https://www.cambridge.org/core/books/abs/mathematical-analysis-of-logic/mathematical-analysis-of-logic/CBE2D2C421D559DFAEB216ECD55939B0?utm_source=chatgpt.com "Mathematical Analysis of Logic - The Mathematical Analysis of Logic"
[5]: https://georgeboole.com/boole/work/boolebibliography/?utm_source=chatgpt.com "Bibliography of Boole's Published Works|His Work|| George Boole 200"
[6]: https://plato.stanford.edu/archives/sum2014/entries/boole/?utm_source=chatgpt.com "George Boole (Stanford Encyclopedia of Philosophy/Summer 2014 Edition)"

---

**29-Nov 2026**:

> Back in August 2016 I wrote an (incomplete) technical note, Monads arising from membership (https://www.di.uminho.pt/~jno/ps/haslabtr201602.pdf), where my last question was "Has this been studied (published) elsewhere?"

(10 years later...) what can you tell  me about this question ?

Ten years after **TR-HASLab:02:2016** (*Monads arising from membership*, May/August 2016), there is no widely known standalone paper or standard theory published under the exact title or label *"monads arising from membership."* However, the ideas sitting right next to that question have matured across several closely related threads in category theory, pointfree relational algebra, and functional programming.

*(Note: I wasn't able to fetch the PDF directly at `di.uminho.pt` during this session, so this assessment draws on indexed metadata and the broader literature around your relational/monadic work.)*

---

### 1. Direct Answer: Published Elsewhere?

* **No direct match by name:** The literature does not canonize a single, standard construction called "the membership monad." Standard monad constructions in category theory and semantics—such as free/forgetful adjunctions, Kleisli triples, continuation/codensity monads, and functor-induced monads—are usually organized around *monoids of endofunctors*, *algebraic theories*, or *effects/fibrations*, rather than starting directly from a membership relation $\in$ (or its generic/relator counterpart).
* **Adjacent work that *did* get published:** Your closely related 2016–2018 relational programming line—such as *Programming from Metaphorisms* (arXiv:1709.09013 / *JLAMP* 94, 2018)—and later expository/foundational pieces like *Why Adjunctions Matter—A Functional Programmer Perspective* (LNCS / WADT 2022–2023) continued developing relational transposes, Galois connections, and how membership interacts with power-transpose and types.

---

### 2. Where "Membership" and "Monads" Intersect in the Literature

Even if the exact phrasing *"monads arising from membership"* did not take hold as a standalone label, three established lines of work touch the same territory from different angles:

| Research Thread | Core Mechanism | How It Relates to Membership & Monads |
| --- | --- | --- |
| **Pointfree Relations, Relators & Power-Transpose** | Transposing relations into collection-valued functions ($\Lambda$) and generalizing $\in$ via relators | Treats membership beyond sets/powerset to parametric/collective types, linking relational calculus with functional types. |
| **Container & Polynomial Functor Monads** | Shapes and positions (`(∃s: S) (P s -> X)`) with monad structure on containers | Formalizes "being an element of a structure" via position/membership in a container, giving monads a structural/combinatorial reading. |
| **Monadic Predicate & Fibration Liftings** | Lifting monads along fibrations (e.g., predicates/subobjects over a base category) | Connects membership/predicates ("holds for / belongs to") with how monads lift across structured categories. |

---

### 3. Why It Often Remains a Note Rather Than a Standard Monograph

In relational and categorical programming, **membership** often acts as a *bridge* (connecting element-wise or relational views with pointfree or function-valued views, or cancelling a transpose) rather than being the sole generator of monad laws (unit and multiplication) on its own. Because a membership relation alone does not automatically fix a unique multiplication $\mu$ or unit $\eta$ without extra structure (such as a monoid, join/union, container composition, or adjunction), authors typically treat membership as one ingredient inside a larger relational, algebraic, or fibrational framework.

---

### 4. How You Might Follow Up Today

If you want to dust off that August 2016 technical note and see how it fits into current work, two natural next steps stand out:

1. **Reconstruct the exact constructions from your draft:** Share the main definitions or equations from `haslabtr201602.pdf` (for instance, the type of membership you used and how $\eta$ and $\mu$ were defined), and we can map each piece to standard categorical/relational terminology.
2. **Compare against specific frameworks:** Check how your construction compares with container monads, relation algebras/allegories, or monad liftings on predicates/subobjects.

> I am now attaching the PDF that you couldn't get from the address I wrote

Having the full text of **TR-HASLab:02:2016** makes your exact setup and questions much clearer. In the note, you start from symmetric division $\frac{R}{S} = S\backslash R \cap S^\circ / R^\circ$, characterize power-object membership $\in_T$ by straightness ($\frac{\in_T}{\in_T} = \mathrm{id}$) and thickness ($\frac{R}{\in_T}$ entire for any $R$), obtain the transpose $\Gamma R = \frac{R}{\in_T}$ with universal property $f = \Gamma R \iff \in_T \cdot J f = R$, form the existential image $E_T$ and adjunction with $J$, and extract the monad $M_T = E_T \cdot J$ with $\mu_T = \Gamma(\in_T \cdot \in_T)$ and $\eta_T = \Gamma(\mathrm{id})$. Then in Sections 8–10 you move to relators, Hoogendijk's relator membership $R Y \cdot (\in \backslash X) = \in \backslash (Y \cdot X)$, the relaxations $\eta_T \subseteq \in \backslash \mathrm{id}$ and $\mu_T \subseteq \in \backslash (\in \cdot \in)$ (and (45)), and ask whether that is enough and unique, how it relates to monad-monad lifting (citing [6], Oliveira & Miraldo 2016), and whether this has been published elsewhere.

I can only draw on the text you provided and what I already know from before this session—I cannot run web searches or verify whether new papers appeared after my knowledge cutoff, so treat anything beyond your PDF as unverified in the literature rather than an exhaustive 2016–2026 audit.

---

### 1. Where Your Constructions Sit in the Literature

* **Power-object / transpose side (Sections 3–7):** Extracting a monad from an adjunction—and specifically from a power object / relational transpose—is well known in category theory and allegory theory (Freyd & Scedrov [2]; Bird & de Moor [1]; and your own earlier work with Rodrigues [7]). What makes your note distinctive is framing it explicitly around **membership $\in_T$**, symmetric division $\frac{R}{S}$, and the $T$-ordering $\sqsubseteq_T = \in_T \backslash \in_T$.


* **Generic relator membership & non-uniqueness (Sections 8–10):** Hoogendijk's thesis [3] introduced relator membership via $R Y \cdot (\in \backslash X) = \in \backslash (Y \cdot X)$, and Manes [4] studied collection classes and monads. However, taking *arbitrary* relators with membership (like finite lists with `elems`) and looking for $\eta$ and $\mu$ via inclusions $\eta \subseteq \in \backslash \mathrm{id}$ and $\mu \subseteq \in \backslash (\in \cdot \in)$ does **not** in general give a unique monad—or even a monad without extra structure—because $\in \backslash \mathrm{id}$ admits multiple inhabitants (for instance, on lists, singleton `[a]` vs. repeated `[a, a]` both sit inside `elems \ id`). That non-uniqueness is why power-object membership is so much tighter than generic relator membership.


* **Monad-monad lifting & "keep definition, change category" (Section 10):** You flagged the connection to monad-monad lifting and your 2016 JLAMP paper with Vitor Miraldo [6]. In general, monad liftings (e.g., along fibrations, predicates, or adjunctions/relators) typically require extra compatibility/Beck-Chevalley or distributive/lifting conditions rather than following from a membership relation alone.



---

### 2. Why This Specific Angle Often Stays an "In-Between" Note

Your note sits right at the junction of three traditions that usually use different primitives:

* **Allegories & power objects** focus on relational axioms, tabulations/power objects, and order-enriched Kleisli categories.


* **Relators & generic data types** focus on functorial/relational shape preservation and data-type laws rather than starting from $\in$ as a monad generator.


* **Monad theory** usually starts from an endofunctor plus $\eta, \mu$, an adjunction, or an algebraic/equational theory.



Because membership $\in$ alone constrains *what counts as an element* rather than *how elements are collected, duplicated, or flattened* (which is why $\eta \subseteq \in \backslash \mathrm{id}$ and $\mu \subseteq \in \backslash (\in \cdot \in)$ are **inequalities/upper bounds**, not equations), turning relator membership into a monad requires choosing a specific discipline or algebraic structure—which is likely why no single "membership monad" theorem became standard textbook fare.

---

### 3. Where Your Draft Leaves Off (Section 10)

Your note stops right at the most interesting open spot in Section 10: testing whether relator properties plus (44)/(45) and the bounds $\eta \subseteq \in \backslash \mathrm{id}$, $\mu \subseteq \in \backslash (\in \cdot \in)$ can ever pin down $\eta$ and $\mu$ (up to isomorphism or order), and checking Manes [4] Proposition 5.6 alongside your lifting question.

If you'd like to pick this up from where you left off in August 2016, we can work through one of the pending questions in Section 10—for example, testing your list counterexample against $\eta \subseteq \in \backslash \mathrm{id}$ and $\mu \subseteq \in \backslash (\in \cdot \in)$ to see exactly where uniqueness fails.

>  Let us do it.

Let's test Section 10's question on the finite-list counterexample you already flagged in Sections 5, 8, and 9 (`T X = X*`, with membership `elems` / $\in$ and relational relator extension).

### 1. What the Bounds $\eta \subseteq \in \backslash \mathrm{id}$ and $\mu \subseteq \in \backslash (\in \cdot \in)$ Allow on Lists

In your Section 9 setup, a relation $U : A \to B$ satisfies $U \subseteq \in \backslash R$ iff $\in \cdot U \subseteq R$, i.e., pointwise: every member of $U\,a$ is $R$-related to $a$.

* **For $\eta : A \to A^*$:** $\eta \subseteq \in \backslash \mathrm{id}$ means $\langle \forall x : x \in \mathrm{elems}\,(\eta\,a) : x = a \rangle$ — every element inside $\eta\,a$ must equal $a$. That rules out putting foreign elements into $\eta\,a$, **not** choosing the shape/multiplicity: `[a]`, `[a, a]`, or any list of $k$ copies of $a$ all satisfy the upper bound (while `[]` also satisfies the universal quantification vacuously, though it fails unit/return expectations).


* **For $\mu : (A^*)^* \to A^*$:** $\mu \subseteq \in \backslash (\in \cdot \in)$ means $\langle \forall x : x \in \mathrm{elems}\,(\mu\,xss) : \langle \exists xs : xs \in \mathrm{elems}\,xss : x \in \mathrm{elems}\,xs \rangle \rangle$ — every element of $\mu\,xss$ must appear in at least one inner list $xs$ of $xss$. Again, this constrains *which* elements can appear, **not** their order or multiplicity (for instance, `concat` flattens `[[1, 2], [2, 3]]` to `[1, 2, 2, 3]`, while a dedup-flattening function `[1, 2, 3]` or reversed/reordered flattening also sits inside $\in \backslash (\in \cdot \in)$).



### 2. Why Relator Membership + (44)/(45) Does Not Force Uniqueness

In your note, **power-object membership** ($\in_T$) pins down $\eta_T = \Gamma(\mathrm{id}) = \frac{\mathrm{id}}{\in_T}$ and $\mu_T = \Gamma(\in_T \cdot \in_T) = \frac{\in_T \cdot \in_T}{\in_T}$ uniquely because $\in_T$ is both **straight** ($\frac{\in_T}{\in_T} = \mathrm{id}$, giving indirect equality / antisymmetry on $T$-objects) and **thick** ($\frac{R}{\in_T}$ entire for any $R$).

For a general relator with membership (Hoogendijk [3], equation (43)/(44)/(45)):

1. **Straightness fails for lists:** `elems` is not straight because distinct lists like `[a]` and `[a, a]` have the exact same set of members, so $\frac{\in}{\in}$ is not $\mathrm{id}$. Without straightness, you do not get indirect equality of containers from membership alone.


2. **Upper bounds do not determine $\eta$ and $\mu$:** Turning $\eta \subseteq \in \backslash \mathrm{id}$ and $\mu \subseteq \in \backslash (\in \cdot \in)$ into a monad requires picking specific choices (such as `wrap` / `singleton` and `concat`) and imposing the **monad laws** ($\mu \cdot \eta = \mathrm{id} = \mu \cdot T\eta$ and associativity $\mu \cdot \mu = \mu \cdot T\mu$). Even then, in a purely relational/order setting, multiple monad structures can satisfy the same membership bounds unless you add further structure (such as free-monoid / functoriality constraints, naturality, or order-enrichment laws).



### 3. How This Points Toward the Other Two Questions in Section 10

* **Manes [4] (Proposition 5.6):** Manes studies collection classes and monads where collection operations/monads are structured rather than given purely by a bare membership relation—so comparing his Proposition 5.6 is really about seeing *what extra algebraic/collection structure* bridges "has a membership/element relation" and "forms a monad."


* **Monad-monad lifting [6]:** When you move from a base category/monad or change categories/order structure (as in your paper with Miraldo [6]), lifting a monad along a functor/fibration/relator typically requires checking compatibility conditions on unit and multiplication (and/or lax/oplax structure) rather than relying on membership alone.

If you want to keep going with this calculation, we can either check the monad laws on a concrete example like `concat` + `singleton` in your relational notation, or examine how the $\sqsubseteq_T = \in_T \backslash \in_T$ preorder behaves on lists versus powersets.
