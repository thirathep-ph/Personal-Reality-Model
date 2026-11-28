# Personal Reality Model

**A small conceptual model of why the same event makes different people feel different things — with an interactive simulator.**

[Open the interactive demo →](https://thirathep-ph.github.io/Personal-Reality-Model/)

![Personal Reality Model interface](preview.jpeg)

---

## What is this?

This repo contains two things: a short note explaining a model, and one HTML file you can open in a browser to play with it.

It is **not** a scientific paper, not a theory of everything, and not self-help advice. It is a toy model built from an everyday observation:

> The same event can comfort one person and hurt another. Someone who "overreacts" is often protecting something they value. When nothing is expected, nothing feels like a betrayal.

The model gives those observations a small mathematical structure so we can talk about them precisely.

## The idea in three sentences

1. Every person carries a **personal reality** — a weighted collection of things they care about (people, objects, reputation, goals…). Different weights, different inner world.
2. Everyone **reads events through their own encoder**. The event is objective; the interpretation is not.
3. Behavior is a **competition between Safety, Value, and Reward**. When Value and Reward fall, Safety takes a larger share — which looks like withdrawal, silence, or cutting ties.

## The model

**Personal reality.** For person $p$, each thing $i$ they value has an importance $w_i^p$ and lands somewhere on three axes — Safety, Value, Reward:

$$
\mathcal{W}^p=\{(w_i^p,\ \mathbf{z}_i^p)\},\qquad \mathbf{z}_i^p=(s_i,v_i,r_i)
$$

**Interpretation.** The encoder $f_p$ is personal. It combines what the person values, their own bias $b^p$, and the event $\delta(x_t)$:

$$
I_t^p=\sum_i w_i^p\big(\mathbf{z}_i^p+b^p+A_i\,\delta(x_t)\big)
$$

**Expectation and error.** Expectation comes from personal reality itself; prediction error is the difference:

$$
Exp_t^p=g(W^p),\qquad \Delta\Phi_t^p=I_t^p-Exp_t^p
$$

**Decision.** A loss to Value or Reward raises the Safety logit. Softmax turns the three logits into shares of the behavioral pool:

$$
z_S=\kappa\max\!\big(0,-(\Delta\Phi_V+\Delta\Phi_R)\big),\quad z_V=\kappa\Delta\Phi_V,\quad z_R=\kappa\Delta\Phi_R
$$

$$
(S_t,V_t,R_t)=\mathrm{softmax}(z/\tau)
$$

Shares always add up to 1. Nothing here predicts behavior — it only describes how the balance shifts.

## A worked example

Alice, under **Rejection shock** (event impact −0.3 on both Value and Reward):

| Stage | Value (S, V, R) |
|-------|-----------------|
| Interpretation $I$ | $(0.58,\ 0.20,\ 0.11)$ |
| Expectation $Exp$ | $(0.95,\ 1.02,\ 0.66)$ |
| Prediction error $\Delta\Phi$ | $(-0.37,\ -0.82,\ -0.54)$ |
| Logits $z$ | $(1.63,\ -0.98,\ -0.65)$ |
| Shares | $S=0.79,\ V=0.09,\ R=0.12$ |

Value and Reward fall, so Safety takes the largest share — withdrawal or silence. Bob, under the **same event**, interprets it as $I=(0.18,0.58,0.08)$ and ends at $S=0.74$: same event, different personal reality and encoder, different result.

Two other cases make the boundary clear:

- **Emotional autonomy** ($Exp\to0$): no expectation is formed, $\Delta\Phi=0$, shares return to $(0.33,0.33,0.33)$.
- **Gain** ($I>Exp$): $\Delta\Phi$ is positive, so Value and Reward take the larger shares instead.

## Using the interactive page

Open `index.html` locally or use the demo link. The page walks through the chain in five panels:

1. **Event** — impact on Value and Reward (left = loss, right = gain).
2. **Personal encoder** — the same event read by Alice, Bob, and Charlie.
3. **Interpretation vs Expectation** — filled bars are $I$, hollow bars are $Exp$.
4. **Prediction error** — above zero = gain, below zero = loss.
5. **Decision** — logits above, resulting S · V · R shares below.

Pick a person, move the sliders, then try the presets: **Baseline**, **Rejection shock**, **Autonomy**, **Gain**. The three vector panels at the bottom show each person's personal reality; drag them to rotate.

## What this is not

- Not calibrated to data. The constants $\kappa=1.2$ and $\tau=1.2$ were chosen so the example is legible.
- Not a prediction tool. It describes a shift in balance, not what someone will do.
- Not a claim that emotions are three numbers. It is a deliberately small model of one pattern: losing Value/Reward makes Safety louder.

## Files

- `index.html` — the entire interactive page (single file, no build step).
- `preview.jpeg` — screenshot shown above.
- `README.md` — this note.

GitHub Pages is enabled from the `main` branch at the root folder.
