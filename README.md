# Personal Reality Model

**[Live interactive demo →](https://thirathep-ph.github.io/Personal-Reality-Model/)**  
*Enable GitHub Pages (source: `main` branch, root folder) after pushing. Replace the link above once Pages is published.*

A minimalist computational note on a conceptual dynamical framework modeling human perception, emotion, and behavioral equilibrium. Formal toy model — not self-help advice.

## Framework

### 1. Personal Reality ($\mathcal{W}_t$)

A time-dependent weight matrix shaped by past experience and conditioning across multiple axes — people, objects, reputation, goals, and more. Each axis carries its own weight, so $\mathcal{W}_t$ is inherently multidimensional: two people looking at the same event can interpret it differently because their matrices assign different importance to those axes.

$$
\mathcal{W}_{t+1} = \mathcal{W}_t + \eta \cdot \mathcal{L}\!\left(E_{\mathcal{W}_t}(x_t),\, y_t\right)
$$

This is why Safety ($S_t$), Value ($V_t$), and Reward ($R_t$) priors differ from person to person: the same shock to $V_t$ or $R_t$ triggers a different $S_t$ compensation depending on what an individual's $\mathcal{W}_t$ weighs most.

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

### 3. SVR Behavioral Conservation Law (Safety, Value, Reward)

Behavioral energy is conserved across Safety ($S_t$), Value ($V_t$), and Reward ($R_t$), weighted by personal priors:

$$
w_S S_t + w_V V_t + w_R R_t = E_{\text{total}}(t) = 1
$$

### 4. Homeostatic Action Policy ($a_t$)

External behavior minimizes equilibrium distortion:

$$
a_t = \arg\min_{a \in \mathcal{A}} \left| E_{\text{total}}(t) - \mathbf{w}_t^\top \left(\mathbf{z}_t + \Delta \mathbf{z}(a, \Delta \Phi_t)\right) \right|
$$

When negative $\Delta \Phi_t$ drops $V_t$ and $R_t$, $S_t$ automatically spikes (defensive withdrawal, silence, or cutting ties) to restore balance.

```mermaid
flowchart LR
    x[Raw Event x_t] --> W[Personal Reality W_t & Encoder E_Wt]
    W --> I[Interpretation I_t]
    Exp[Expectation Exp_t] --> D[Emotional Delta ΔΦ_t]
    I --> D
    D --> S[SVR Conservation w_S·S + w_V·V + w_R·R = 1]
    S --> a[Action a_t]
    a -.->|feedback| W
    a -.->|next round| x
```

## Key Behavioral Insights

1. **Defensive Escalation.** Negative emotional delta reduces Value and Reward; the conservation law forces Safety to compensate, producing withdrawal, silence, or cutting ties.
2. **Emotional Autonomy ($Exp_t \to 0$).** As expectation vanishes, prediction error collapses regardless of the event; behavior stops being reactive to others' updates.
3. **De-escalation via Emotional Acknowledgement.** Naming $\Delta \Phi_t$ reduces the need for Safety to over-compensate, allowing $V_t$ and $R_t$ to recover without defensive spikes.

## Deployment

Push to `main`; enable GitHub Pages under Settings → Pages (source: `main` / root). The simulator is the single file `index.html`.