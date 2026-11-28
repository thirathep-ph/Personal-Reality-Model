# Personal Reality Model

**[Interactive demo →](https://thirathep-ph.github.io/Personal-Reality-Model/)**

```mermaid
flowchart LR
    x[Event x_t] --> E[Personal encoder f_p]
    W[Personal reality W^p] --> E
    W --> Exp[Expectation g W^p]
    E --> I[Interpretation I_t]
    I --> D[Prediction error ΔΦ_t]
    Exp --> D
    D --> Z[Logits z_S · z_V · z_R]
    Z --> S[softmax → S · V · R shares]
    S --> a[Action a_t]
```

**Overview diagram.** Closed loop of the model: an event is read through a personal encoder, compared with an expectation derived from personal reality, and converted by a softmax decision head into Safety · Value · Reward shares.

## Abstract

We present a compact conceptual model of how an objective event becomes a subjective behavioral response. Each individual is described by a *personal reality* — a weighted set of valued objects positioned in a three-dimensional space of Safety, Value, and Reward — and by a *personal encoder* that maps events into an interpretation. The comparison of this interpretation with an expectation derived from personal reality produces a prediction-error vector. A softmax decision head converts that error into shares of behavioral energy across the three dimensions. The model accounts for three observed patterns: defensive escalation following perceived loss, emotional autonomy when expectations vanish, and recovery of Value and Reward when prediction error is acknowledged. An interactive single-file implementation accompanies this note.

## 1. Introduction

The same event can produce different responses in different individuals. We model this variability with two person-specific components: (i) a personal reality, determining what is valued and how much, and (ii) an encoder, determining how an event is read. Their interaction generates an interpretation, which is compared against an expectation rooted in personal reality. The resulting prediction error is not treated as a scalar mood but as a three-vector over Safety, Value, and Reward. Its components drive a competitive decision process: a reduction in Value or Reward increases the share claimed by Safety, corresponding to withdrawal, silence, or disengagement.

## 2. Methodology

### 2.1 Personal reality

For individual $p$, each valued item $i$ carries an importance weight $w_i^p$ and a coordinate $\mathbf{z}_i^p=(s_i,v_i,r_i)$ in the Safety–Value–Reward space:

$$
\mathcal{W}^p=\{(w_i^p,\mathbf{z}_i^p)\}.
$$

The collection $\mathcal{W}^p$ constitutes personal reality. Differences in weights and coordinates across individuals produce different baseline expectations.

### 2.2 Encoder–Interpretation–Expectation

The encoder $f_p$ is individual-specific. It combines personal weights, an encoding bias $b^p$, and item sensitivities $A_i$ to the event $\delta(x_t)$:

$$
I_t^p=\sum_i w_i^p\big(\mathbf{z}_i^p+b^p+A_i\,\delta(x_t)\big).
$$

Expectation is a function of personal reality alone:

$$
Exp_t^p=g(W^p),
$$

and the emotional prediction error is the three-vector

$$
\Delta\Phi_t^p=I_t^p-Exp_t^p.
$$

### 2.3 Decision head

A loss to Value or Reward raises the Safety logit. Logits are delivered to a softmax head with temperature $\tau$:

$$
z_S=\kappa\max\!\big(0,-(\Delta\Phi_V+\Delta\Phi_R)\big),\quad
z_V=\kappa\Delta\Phi_V,\quad z_R=\kappa\Delta\Phi_R,
$$

$$
(S_t,V_t,R_t)=\mathrm{softmax}(z/\tau).
$$

The resulting shares are non-negative and sum to unity. The homeostatic action policy selects the action minimizing distortion:

$$
a_t=\arg\min_{a\in\mathcal{A}}\left|E_{\text{total}}(t)-\mathbf{w}_t^\top\big(\mathbf{z}_t+\Delta\mathbf{z}(a,\Delta\Phi_t)\big)\right|.
$$

## 3. Results and interpretation

### 3.1 Worked example

For Alice under rejection shock ($\delta_V=\delta_R=-0.3$), read from the implementation:

| Stage | $(S,V,R)$ |
|-------|-----------|
| Interpretation $I$ | $(0.58,\ 0.20,\ 0.11)$ |
| Expectation $Exp$ | $(0.95,\ 1.02,\ 0.66)$ |
| Prediction error $\Delta\Phi$ | $(-0.37,\ -0.82,\ -0.54)$ |
| Logits $z$ | $(1.63,\ -0.98,\ -0.65)$ |
| Shares | $(0.79,\ 0.09,\ 0.12)$ |

**Table 1.** Stage-by-stage values for Alice under rejection shock. A loss to Value and Reward raises the Safety logit, yielding a larger Safety share.

Under the same event, Bob's encoder yields $I=(0.18,0.58,0.08)$ and shares $(0.74,0.14,0.12)$. With $Exp\to0$, prediction error vanishes and shares return to $(0.33,0.33,0.33)$. When $I>Exp$, Value and Reward take the larger shares.

### 3.2 Behavioral phenomena

- **Defensive escalation.** Negative $\Delta\Phi_V$ or $\Delta\Phi_R$ increases $z_S$; Safety takes the larger share, corresponding to withdrawal, silence, or cutting ties.
- **Emotional autonomy.** As $Exp\to0$, $\Delta\Phi\to0$ and the shares return to their neutral balance; behavior loses its dependence on external confirmation.
- **De-escalation.** Reducing the need for Safety to compensate permits Value and Reward to recover their shares.

### 3.3 Interactive realization

The accompanying page renders the chain in five sequential panels: event impact, personal encoder readings for three individuals, interpretation against expectation, prediction error, and the softmax decision. Four presets — baseline, rejection shock, autonomy, and gain — illustrate the corresponding regimes.

![Five-step visualization of the model under rejection shock](figures/fig2-event-to-action.png)

**Figure 1.** The five stages for Alice under rejection shock: event impact, personal encoder readings for Alice, Bob, and Charlie, interpretation against expectation, prediction error, and the softmax decision. Filled bars denote interpretation; hollow bars denote expectation.

Three vector panels display the personal realities of the three individuals and may be rotated by dragging.

![Personal reality vectors of Alice, Bob, and Charlie](figures/fig3-personal-reality-vectors.png)

**Figure 2.** Personal realities of Alice, Bob, and Charlie in the Safety · Value · Reward space. Each dot is a valued item (money, partner, work, health, freedom); position reflects the importance each person assigns to that item along the three axes.

## 4. Conclusion

We have described a compact model in which personal reality and a personal encoder jointly determine how an event is interpreted, and in which a softmax decision head converts prediction error into Safety · Value · Reward shares. The worked example reproduces defensive escalation under loss, emotional autonomy when expectation vanishes, and recovery when Value and Reward rise. The parameters $\kappa$ and $\tau$ are illustrative constants chosen for legibility, not estimates fitted to data; the model describes a shift in balance rather than predicting specific actions, and its three-dimensional reduction does not attempt to capture the full structure of subjective experience. `index.html` is a single self-contained page implementing the model, served from the `main` branch at the repository root through GitHub Pages. Figures are kept in `figures/`.
