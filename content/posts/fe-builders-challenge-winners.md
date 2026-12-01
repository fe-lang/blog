+++
title = "Fe Builders Challenge: The Winners"
date = "2026-12-01"
+++

The first Fe Builders Challenge is over, and we are thrilled with how it went.

When we planned the challenge, we had no reference point for what to expect.
In the end, **80 projects** made it in with a valid submission. What surprised us even more
than the number was the quality. Builders took on cryptography, verification,
testing tools, developer infrastructure, DeFi mechanisms and games, and many of
them pushed Fe into places we had not tried ourselves. Several projects found
and reported real compiler bugs along the way, which made Fe better for
everyone.

Thank you to everyone who spent three weeks building with Fe, asked questions
on Zulip, and sent us feedback. And thank you to our jury, who reviewed far more
work than any of us expected when we sat down to plan this.

## How we judged

The 80 submissions were split into four groups, and each group was reviewed by
two judges, independently and without conferring. Each judge's top two projects
made the shortlist. Where both judges of a group picked the same project, it
counted once, which left us with **13 projects**. In the final round, the
jury scored all 13 against the same public rubric, and the winners follow from
each project's average rank across the judges.

## Three prizes were not enough

We owe you some honest self-criticism. We designed the challenge with a single
track and three prizes. Looking at what you built, that format does not do
justice to the range, the number and the quality of the submissions. The whole
shortlist is strong, and many projects that did not make the shortlist are
strong too. There is far more standout work than three prizes can
recognize. The submissions also showed how versatile Fe already is: the same
language powered smart contracts, native tools, apps in the browser and checks
that run inside the compiler itself.

Every submission deserves to be seen, so we have collected all 80 projects in
the [Fe Builders Challenge archive](https://github.com/fe-lang/fe-builders-challenge/tree/main/2026),
with links to each repository at its submitted commit. If you are looking for Fe
code to learn from, it is a great place to start.

So we have decided to do more. The Fe team will highlight more projects as
**Fe Team Picks**: projects that best reflect our vision for Fe, whether or not
they made the shortlist. We will award **additional prize money** to some of
them, on top of the three prizes below. We want to give these projects the
attention they deserve. We will announce the picks when we're ready, here and on X.

If your project didn't make the shortlist and you feel we missed something, we
want to hear about it. Join us on [Zulip](https://fe-lang.zulipchat.com), tell
us what you built and what you learned about Fe along the way, and let's keep
the conversation going. The jury's results stand, but your perspective will
help us see the full picture as we choose the Team Picks.

## The winners

### 1st place ($2,500): Tensile

[Repository](https://github.com/AbrahamPaulJ/tensile) ·
[Live demo](https://abrahampaulj.github.io/tensile/demo/) ·
[Project page](https://abrahampaulj.github.io/tensile/) · by
[@AbrahamPaulJ](https://github.com/AbrahamPaulJ)

Tensile is an integer neural-network inference kernel. Anyone can compute a
model's answer offchain; if someone posts a wrong answer onchain, anyone else
can prove it wrong in a single transaction by re-running just one neuron.

What makes this work is one of Fe's biggest strengths: **the same Fe code runs
onchain, natively and in WebAssembly**. The kernel declares no effects: it
touches no storage and makes no calls, so nothing ties it to the EVM. The exact
same neuron function computes the answer in a native program or in the browser
and settles the dispute in the contract. There is no second
implementation that could drift out of sync with the first; offchain and
onchain results agree bit for bit.

The model also lives in the types: layer shapes and fixed-point scales are const
generics, so **a layer of the wrong shape or a bias at the wrong scale simply does
not compile**. The jury praised the idea and how it uses Fe's type system and
multi-target support to make the code both safer and easier to read. Tensile
also turned up several compiler issues during development.

{{ video(src="https://abrahampaulj.github.io/tensile/tensile-demo.mp4", poster="https://abrahampaulj.github.io/tensile/poster.jpg", title="Tensile demo") }}

### 2nd place ($1,500): fevm-replay

[Repository](https://github.com/PugarHuda/fevm-replay) ·
[Live site](https://fevm-replay.vercel.app/) · by
[@PugarHuda](https://github.com/PugarHuda)

fevm-replay builds on [fevm](https://github.com/fe-lang/fevm), the EVM that
the Fe team wrote in Fe, and puts it to work against real mainnet data. The
project replays Ethereum mainnet blocks in fevm and validates them statelessly:
from the parent block's witness alone, fevm computes the end state, and the
roots it produces match the block header.

The best part is where this runs. fevm-replay compiles the same Fe code to
WebAssembly, so **anyone can validate a real mainnet block right in the
browser**: the [live site](https://fevm-replay.vercel.app/verify.html) fetches
a recent block, validates it on the spot and rejects a tampered one. Fe's
effects make it explicit that the validation touches nothing beyond its
inputs, which is what lets the same code run natively and in the browser. On top of that, the project checks Fe ports of well-known contracts such
as WETH9, DAI and Uniswap V2 pairs against **real mainnet traffic**.

Most judges saw it as a serious verification harness and a real stress test for
fevm. Pushing fevm into the browser also uncovered a bug in Fe's WebAssembly
backend, which was [fixed upstream](https://github.com/argotorg/fe/pull/2060)
during the challenge.

{{ video(src="https://fevm-replay.vercel.app/tour.mp4", poster="https://fevm-replay.vercel.app/tour.jpg", title="fevm-replay tour") }}

### 3rd place ($1,000): exhaust

[Repository](https://github.com/edycutjong/exhaust) ·
[Project page](https://exhaust.edycu.dev/) · by
[@edycutjong](https://github.com/edycutjong)

exhaust turns `fe build` into a bounded model checker. A `const fn` explores
every reachable state of a contract's state machine, up to a stated capacity,
at compile time, and if an invariant can break, the build fails and names it. The function it explores is
the same one the deployed contract runs.

For many judges, this was **the most distinctly Fe-native idea in the
challenge**. It
also shows how much more developers could check at compile time as Fe's const
evaluation grows more expressive.

{{ youtube(id="xmKGKjVZAwA", title="exhaust: the Fe compiler is the model checker") }}

## The shortlist

All 13 shortlisted projects are strong, and the margins at the top were very
close.
Here are the other ten, in alphabetical order:

- **[AnyOrder](https://github.com/Dotman-Bei/anyorder)**: a uniform-price
  batch-auction exchange whose fills within a batch do not depend on
  transaction order, so sandwich attacks have no ordering to exploit. Effects make sure the clearing logic cannot
  move funds. [Website](https://anyorder.suitz.xyz/) ·
  [Video](https://youtu.be/8QCVwiO_9c8)
- **[Assay](https://github.com/bomanaps/assay)**: proves facts about Ethereum
  from a single beacon root, with one Fe codebase compiled to a mainnet
  contract, a native CLI and a browser module that all return the same verdict.
  [Live demo](https://bomanaps.github.io/assay/run.html) ·
  [Video](https://youtu.be/720HFKK_0-A)
- **[Fe Codec](https://github.com/emeieiron/fe-codec)**: serde-style
  serialization for Fe. Define a type once and get JSON, deterministic CBOR and
  EIP-712 encoders, compiled per format without runtime dispatch.
  [Playground](https://emeieiron.github.io/fe-codec/playground/)
- **[Fe Compatibility](https://github.com/7ashraf/fe-compatibility)**: helps
  teams check Solidity-to-Fe ports against the original by pinpointing the first observable
  difference in return data, logs, state or storage.
- **[FeCheck](https://github.com/Xuefeng-Zhu/fecheck)**: property-based and
  state-machine testing for Fe. A counterexample found in fast native runs
  replays byte for byte against the deployed EVM contract.
  [Video](https://github.com/Xuefeng-Zhu/fecheck/tree/main/docs/media)
- **[felony](https://github.com/0xnonso/felony)**: an onchain bidding game
  designed around training a private AI model and using zero-knowledge proofs
  to show that every move follows its committed strategy.
  [Live app](https://felony-app.vercel.app)
- **[Ferrotype](https://github.com/RaYYeR220/ferrotype)**: lets a contract read
  another contract's storage at a past block from nothing but a trusted block
  hash, and uses it to let the holders of any ERC-20 vote on a treasury.
  [Live demo](https://ferrotype.vercel.app/try) ·
  [Video](https://youtu.be/1mOroCLm2z8)
- **[Pacioli](https://github.com/enliven17/pacioli)**: an auth-capture escrow
  that models every payment tab as a double-entry ledger, with Fe effects
  keeping refunds away from held funds.
  [Website](https://pacioli.cankat.art/)
- **[Sparktest](https://github.com/AjKadri/sparktest-fe)**: a property-testing
  library in Fe that finds an input that breaks your rule, shrinks it even through
  panics, and replays it on the EVM, natively and in the browser.
  [Live demo](https://ajkadri.github.io/sparktest-fe/)
- **[Typed CEI](https://github.com/Peeter1111/fe-typed-cei)**: turns a
  checks-effects-interactions boundary from a review convention into a
  compiler-checked Fe API, using ownership and effects to keep ledger updates
  apart from external calls.

## What's next

Winners will hear from us by email about the payout. To everyone else: please
keep building. Fe 26.7 is out, and we would love to see where your projects
go from here.

We would also love to hear from you. How has your view of Fe changed over these
three weeks? What was it like to work with, what got in your way, and what do
you dream of building next? Share your reflections and requests on
[Zulip](https://fe-lang.zulipchat.com), mention
[@official_fe](https://x.com/official_fe) on X, or open an issue on
[GitHub](https://github.com/argotorg/fe/issues). Every story and every request
helps shape where Fe goes next.

Thank you again to our jury: Austin Griffith, Ahmed Castro, Marius van der
Wijden, Philogy, Rahul Kothari, jistro, Grant Wuerker and Micah.
