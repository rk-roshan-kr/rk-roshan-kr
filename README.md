<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="hero-dark.svg">
    <img src="hero-light.svg" alt="Roshan Kumar Gupta, founder of earthoslab" width="100%">
  </picture>
</p>

> I'm nineteen and I'm building earthoslab. Intelligence comes from architecture, not scale. This page is that bet written in code instead of an essay.

## earthoslab

earthoslab is a research lab I founded. Synapse is what gets built here, and the book came out of it.

The bet: a system holding a model of cause and effect can do things a bigger system that only predicts cannot. I'd rather settle that with code than with an argument.

---

## Synapse

A signed causal graph, not a neural network. Every edge carries a polarity, so the system knows whether a cause pushes something up or down. It writes what it learns straight into state instead of retraining, quarantines claims that contradict what it already holds, and says nothing when it has no grounded path.


<p align="center">
  <img src="synapse-graph.svg" alt="The signed causal graph: wood to fire to ash, and a claim quarantined" width="100%">
</p>

|  | a language model | Synapse |
| :--- | :--- | :--- |
| optimises for | the next token | causal transitions |
| state | a context window that resets | memory that persists |
| after deployment | frozen | writes new facts, no retraining |
| when it does not know | answers anyway | abstains |

```
> taught  fire makes ash
> taught  wood is burnable

> wood burns, what is left
ash

> what caused the ash
fire

> trace
fire -> ash            stored edge
ash  -> fire           same edge, traversed backwards
```

It's not an LLM and the code is private. [earthoslab.com](https://earthoslab.com)

---

## TARS

Transit detection in NASA TESS photometry. A planet crossing its star dims it by a fraction of a percent for a few hours, and in a sparse light curve that signal is a handful of points inside a lot of noise.


<p align="center">
  <img src="tars-curve.svg" alt="A light curve with a transit dip, and the shapes that fail the physics test" width="100%">
</p>

1. Find the dips.
2. Test each one against the shape a transit must have.
3. Throw out what the physics does not allow.

## The AGI Question

<p align="center">
  <img src="https://www.earthos.shop/cover.jpg" width="150" alt="The AGI Question, cover">
</p>

*What Does It Take to Become a Mind?* Fourteen chapters on the difference between systems that answer well and systems that understand. I wrote it at nineteen and published it myself in June 2026.

[Read the first 29 pages](https://www.earthos.shop) · [Buy the book](https://www.earthos.shop)

## FieldChain

*FieldChain: A Wire-Speed Primitive for Energy-Efficient Storage Integrity.*


<p align="center">
  <img src="fieldchain-path.svg" alt="A chain of storage blocks verified by a pulse along the write path" width="100%">
</p>

**Best Student Paper. CCNCPS 2026, Dubai.**

---

## Now

Building the first public demo of Synapse: a personal agent whose memory persists past the conversation.

## Elsewhere

[LinkedIn](https://linkedin.com/in/roshan-kumar-gupta-582594267) · [Website](https://roshankumargupta.tech) · [earthoslab.com](https://earthoslab.com) · [earthos.shop](https://earthos.shop) · [roshan@earthoslab.com](mailto:roshan@earthoslab.com)

If you think scale alone gets there, tell me why. I answer my email.
