# 0023 — Components are the things the cook makes

Status: Accepted

> Decided 2026-11-26. Supersedes [ADR 0008](0008-single-step-sub-preparations.md), which
> nested every preparation made apart as a sub-component, however small.

## Question

When is part of a recipe a component of its own, and when is it a step of another? ADR 0008
answered by the prose: a preparation made apart and named again where it comes back is a
sub-component. Applied to whole collections, that turned every side bowl into a part: the
milk mixture of a dough, the dry ingredients of a batter, the egg wash brushed on at the end.
And the steps that bring the parts together were left as top-level steps after the last
component, so a card printed them with no heading, as if they continued the part above
("dough (above)" and "filling (above)" read as ingredients of the streusel).

## Decision

- **A component is one of the things the cook makes.** A part becomes a component only when
  a cook would list it among what they make: "the dough, the filling, the streusel". It is
  made in its own stretch of work and waits until a later stage brings it in. Ask: would the
  cook say "first I make the …"? The original's ingredient parts usually name these things
  already.
- **A mixture made on the way is a step, not a component.** Whisking the milk, butter and
  eggs for a dough, proofing yeast in warm water, whisking an egg wash to brush on: each is a
  step of the component it serves, even when it is made in another bowl and the prose names
  it again ("add the milk mixture to the flour mixture").
- **Where a thing made apart goes.** Made in the middle of a chain (Potato Soup's white sauce,
  stirred up while the potatoes boil), it is a sub-component of the component the chain sits
  in, so the chain is not cut in two. Made before the chain starts, it is a top-level
  component. Either way it takes the directions' own noun.
- **The steps that bring the things together are a component too**, named for what they make
  (`## Kolaches`, `## Cake`, `## Rolls`), never *Assembly* unless the recipe's own word is
  assembly. The original's own joining part keeps its name.

## Reasoning

- **The parts are the cook's, not the prose's.** A cook plans a recipe as the few things they
  make and the moment they come together. Components named that way are the ones a reader
  recognizes, on the card and on the chart.
- **The card reads the way the work is done.** With the joining steps under a heading named
  for the dish, each thing brought in from an earlier part is named under that heading, at the
  step that uses it.
- **What is given up.** A mixture made in a side bowl now sits in its component's column, so
  the chart no longer draws it as a branch of its own: the step before it appears to feed it.
  That is accepted. The chart shows the things that are made and where they meet, not every
  bowl. ADR 0004's strict topology still holds for the components: each is a branch, and each
  is linked where it comes in.

## Rejected

- **Keep ADR 0008** (a sub-component for every preparation the prose names again): it is
  mechanical and checkable, but it names bowls the cook does not think of as things, and it
  multiplied small parts across a collection.
- **Leave the joining steps top-level**: true to recipes with no joining part, but the card
  prints them under no heading, and the links in them read as belonging to the part above.
