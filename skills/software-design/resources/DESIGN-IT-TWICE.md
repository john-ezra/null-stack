# Design It Twice

Before committing to an interface, weigh at least two genuinely different shapes. This is a habit of thought, not a deliverable: the alternatives are weighed in reasoning, and what gets written is the chosen design and why it wins. Confidence that one shape is right does not waive the second: a shape you expect to lose still earns its place, because its weaknesses make the winner's trade-offs explicit. Write alternatives out as designs, or dispatch subagents to produce them, only when the user asks for that. The method applies at every level, from a system's split into modules down to one method's signature. Uses the vocabulary in [MODULE-DESIGN.md](MODULE-DESIGN.md).

## Process

### 1. Frame the problem space

Before weighing alternatives, establish:

- The callers and their common operation
- What any interface must guarantee, whatever its shape
- The dependencies involved and their category from [DEEPENING.md](DEEPENING.md), when applicable
- The data model, dominant access paths, and owner of every mutable write
- Which decision, if any, needs an executable prototype because reasoning about the interface cannot settle it
- Two or three plausible next changes, so the comparison can rehearse them

### 2. Weigh different shapes

The shapes must differ in interface, not size; a trimmed copy of the first teaches nothing. These constraints each pull toward a different shape, so use them to find candidates:

- Smallest surface: the fewest operations that still cover every caller in the frame, each doing a whole job.
- Widest reach: serve uses the frame did not name and leave room to extend without reshaping.
- Common caller first: the default call takes nothing the common case does not already have.
- Seam first, when dependencies cross it: shape the ports and adapters before the operations.

For each shape, think through how the common caller uses it, what the implementation hides, its dependency and adapter strategy, and which callers gain the most and the least.

Spend the most thought where a wrong choice is expensive to change later:

- Public interfaces and callers you do not control
- Storage schemas, wire formats, and other persisted shapes
- Seams with many callers, where reshaping means changing them all

When the choice depends on observable timing, layout, library behavior, or another empirical fact, build the smallest isolated disposable prototypes that distinguish the alternatives. Keep prototype code outside the production path, record the observation, then return to interface design. A prototype informs the decision; it does not become the interface by accident.

*Too far:* writing every candidate out as a design unasked, or pinning every feature of a shape that will be discarded, spends the implementation's time on what loses.

### 3. Compare and recommend

Compare the shapes on:

- Ease of use for callers, weighted most heavily
- Interface simplicity and common-case knowledge
- Depth, locality, and seam placement
- Information hiding and error modes
- Generality without speculative features
- The plausible next changes named in the frame, and whether each stays local under this shape
- Whether the design permits an efficient implementation

Recommend one design or a deliberate hybrid. If none is attractive, use their flaws to produce another. With the recommendation, say in a sentence or two each which other shapes were weighed and why they lost, and which ideas a hybrid took from them. Shapes that converge are evidence the shape is natural. Shapes that diverge wildly are evidence that the frame needs revision, not a reason to average incompatible designs.

## When the user asks for written alternatives

Give every alternative the same technical brief (callers, constraints, dependencies, the knowledge hidden behind the seam, project vocabulary) and a different constraint from step 2. When the user asks for parallel exploration, dispatch one subagent per alternative with an isolated output, and fix the comparison criteria from step 3 before dispatch so candidates cannot redefine success. Each alternative gives, in this order:

1. A caller usage example
2. The interface comments and signatures, including parameters, invariants, ordering, and error modes, with bodies empty
3. What the implementation hides
4. The dependency and adapter strategy
5. Trade-offs: which callers get the most from it and which get little
6. A rationale naming the constraint that shaped it and the tempting alternatives it rejected

Present each separately, then compare and recommend as in step 3.
