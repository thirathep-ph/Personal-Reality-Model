# Personal Reality Model

**[Live interactive demo →](https://thirathep-ph.github.io/Personal-Reality-Model/)**

![Personal Reality Model interface](preview.jpeg)

A minimalist computational note on a conceptual dynamical framework modeling human perception, emotion, and behavioral equilibrium. Formal toy model — not self-help advice.

## Framework

### 1. Personal Reality ($\mathcal{W}_t$)

Personal reality is the value and importance a person assigns to things across multiple dimensions — people, objects, reputation, goals, and more. Each dimension carries its own weight, so $\mathcal{W}_t$ is inherently multidimensional: two people facing the same event can feel differently because their matrices assign different value to those dimensions.

$$
\mathcal{W}_{t+1} = \mathcal{W}_t + \eta \cdot \mathcal{L}\!\left(E_{\mathcal{W}_t}(x_t),\, y_t\right)
$$

This is why Safety ($S_t$), Value ($V_t$), and Reward ($R_t$) priors differ from person to person: the same shock to $V_t$ or $R_t$ triggers a different $S_t$ share depending on what an individual's $\mathcal{W}_t$ values most.

Interpersonal drift arises when someone's current state ($\mathcal{W}_{t_n}$) is predicted with an outdated surrogate model ($\mathcal{W}_{t_0}$).

### 2. EIE Inference Engine (Encoder–Interpretation–Expectation)

Raw objective events ($x_t$) are encoded into a subjective World Interpretation:

$$
I_t = E_{\mathcal{W}_t}(x_t)
$$

generating emotional prediction error:

$$
\Delta \Phi_t = I_t - Exp_t(\mathcal{W}_t)
$$

### 3. SVR Behavioral Competition (Safety, Value, Reward)

Rather than a fixed conserved sum, the three dimensions occupy shares of a total behavioral pool. A loss to Value or Reward lowers its logit, so Safety takes a larger share — withdrawn, silent, or cutting ties.

$$
(S_t, V_t, R_t) = \mathrm{softmax}\!\left(z_S, z_V, z_R\right)
$$

where the Safety logit rises with the losses to Value and Reward:

$$
z_S = \lambda\big(\max(0,-\Delta V) + \max(0,-\Delta R)\big),\quad z_V \propto \Delta V,\quad z_R \propto \Delta R
$$

### 4. Homeostatic Action Policy ($a_t$)

External behavior minimizes equilibrium distortion:

$$
a_t = \arg\min_{a \in \mathcal{A}} \left| E_{\text{total}}(t) - \mathbf{w}_t^\top \left(\mathbf{z}_t + \Delta \mathbf{z}(a, \Delta \Phi_t)\right) \right|
$$

When negative $\Delta \Phi_t$ drops $V_t$ and $R_t$, $S_t$ takes a larger share to restore balance.

```mermaid
flowchart LR
    x[Raw Event x_t] --> W[Personal Reality W_t & Encoder E_Wt]
    W --> I[Interpretation I_t]
    Exp[Expectation Exp_t] --> D[Emotional Delta ΔΦ_t]
    I --> D
    D --> S[SVR Competition · softmax z_S · z_V · z_R]
    S --> a[Action a_t]
    a -.->|feedback/update| W
```

## Key Behavioral Insights

1. **Defensive Escalation.** Negative emotional delta lowers the logits of Value and Reward; Safety takes the larger share, producing withdrawal, silence, or cutting ties.
2. **Emotional Autonomy ($Exp_t \to 0$).** As expectation vanishes, prediction error collapses regardless of the event; behavior stops being reactive to others' updates.
3. **De-escalation via Emotional Acknowledgement.** Naming $\Delta \Phi_t$ reduces the need for Safety to over-compensate, allowing $V_t$ and $R_t$ to recover their share without defensive spikes.
