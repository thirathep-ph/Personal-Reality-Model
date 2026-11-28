# Personal Reality Model

**[Live interactive demo →](https://thirathep-ph.github.io/Personal-Reality-Model/)**

![Personal Reality Model interface](preview.jpeg)

A conceptual dynamical framework modeling perception, emotion, and behavioral equilibrium. Formal toy model — not self-help advice.

## Framework

### 1. Personal Reality ($\mathcal{W}^p$)

Personal reality is the value and importance a person assigns to things across multiple dimensions — people, objects, reputation, goals, and more. Each thing carries its own weight, so two people facing the same event can feel differently.

$$
\mathcal{W}^{p}=\{(w_i^{p},\,\mathbf{z}_i^{p})\},\qquad \mathbf{z}_i^{p}=(s_i,v_i,r_i)
$$

### 2. EIE Inference Engine (Encoder–Interpretation–Expectation)

The encoder is personal: each person reads the same event differently.

$$
I_t^{p}=f_p(x_t;\,W^p,b^p)=\sum_i w_i^{p}\big(\mathbf{z}_i^{p}+b^p+A_i\,\delta(x_t)\big)
$$

Expectation comes from personal reality itself:

$$
Exp_t^{p}=g(W^p)\quad(\text{vanishes as }Exp_t\to 0)
$$

generating a three-vector emotional prediction error:

$$
\Delta\Phi_t^{p}=I_t^{p}-Exp_t^{p}
$$

### 3. Decision Head (SVR Competition)

A loss to Value or Reward raises the Safety logit; softmax turns logits into shares of the behavioral pool.

$$
z_S=\kappa\max\!\big(0,-(\Delta\Phi_V+\Delta\Phi_R)\big),\quad
z_V=\kappa\Delta\Phi_V,\quad z_R=\kappa\Delta\Phi_R
$$

$$
(S_t,V_t,R_t)=\mathrm{softmax}(z/\tau)
$$

When negative $\Delta\Phi_t$ drops Value and Reward, Safety takes a larger share — defensive withdrawal, silence, or cutting ties.

### 4. Homeostatic Action Policy ($a_t$)

$$
a_t=\arg\min_{a\in\mathcal{A}}\left|E_{\text{total}}(t)-\mathbf{w}_t^\top\big(\mathbf{z}_t+\Delta\mathbf{z}(a,\Delta\Phi_t)\big)\right|
$$

```mermaid
flowchart LR
    x[Event x_t] --> E[Personal Encoder f_p]
    W[Personal Reality W^p] --> E
    E --> I[Interpretation I_t]
    W --> Exp[Expectation g W^p]
    I --> D[Prediction Error ΔΦ_t]
    Exp --> D
    D --> Z[Logits z_S z_V z_R]
    Z --> SVR[softmax → S V R shares]
    SVR --> a[Action a_t]
```

## Visual walkthrough

The simulator walks through the chain in five steps:

1. **Event $x_t$** — impact on Value and Reward (left = loss, right = gain).
2. **Personal encoder $f_p$** — the same event produces different interpretations for Alice, Bob, and Charlie.
3. **Interpretation vs Expectation** — filled bars are $I_t$, hollow bars are $Exp_t$.
4. **Prediction error $\Delta\Phi_t$** — per-axis deviation; a loss to V/R raises the Safety logit.
5. **Decision** — logits $z$ pass through softmax to become S · V · R shares.

## Parameters

| Symbol | Meaning |
|--------|---------|
| $w_i^{p}$ | How much person $p$ values item $i$ (personal importance) |
| $\mathbf{z}_i^{p}=(s_i,v_i,r_i)$ | Where that item lands in the Safety · Value · Reward space |
| $b^{p}$ | Encoder bias — how the person reads the same event |
| $A_i$ | Item sensitivity to the event (which axis it responds on) |
| $\delta(x_t)$ | Event impact on Value / Reward (negative = loss) |
| $\kappa$ | Gain turning prediction error into logits (fixed at 1.2 here) |
| $\tau$ | Softmax temperature — crisp vs mixed decision |

## Worked example

Alice under **Rejection shock** ($\delta_V=\delta_R=-0.3$), read from the simulator:

| Stage | Value |
|-------|-------|
| Interpretation $I$ | $(0.58,\ 0.20,\ 0.11)$ |
| Expectation $Exp$ | $(0.95,\ 1.02,\ 0.66)$ |
| Prediction error $\Delta\Phi = I - Exp$ | $(-0.37,\ -0.82,\ -0.54)$ |
| Logits $z$ ($\kappa=1.2$) | $(1.63,\ -0.98,\ -0.65)$ |
| Shares after softmax ($\tau=1.2$) | $S=0.79,\ V=0.09,\ R=0.12$ |

The drop in Value/Reward logits raises the Safety logit, so Safety takes the largest share — withdrawal, silence, or cutting ties. Bob under the same event gets $I=(0.18,0.58,0.08)$ and $S=0.74$: same event, different encoder and personal reality, different result. With $Exp\to0$, $\Delta\Phi=0$ and the shares return to $(0.33,0.33,0.33)$.

## Key Behavioral Insights

1. **Defensive Escalation.** Negative prediction error lowers Value/Reward logits; Safety takes the larger share, producing withdrawal, silence, or cutting ties.
2. **Emotional Autonomy ($Exp_t \to 0$).** With no expectation formed, prediction error collapses; behavior stops being reactive to others' updates.
3. **De-escalation via Emotional Acknowledgement.** Naming $\Delta\Phi_t$ reduces the need for Safety to over-compensate, letting Value and Reward recover their share.
