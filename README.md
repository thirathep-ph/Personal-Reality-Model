# Personal Reality Model

**[Live demo →](https://thirathep-ph.github.io/Personal-Reality-Model/)**

A conceptual dynamical framework modeling perception, emotion, and behavioral equilibrium. Toy model — not self-help advice.

## Framework

### 1. Personal Reality ($\mathcal{W}_t$)

A time-dependent weight matrix shaped by past experience and conditioning across multiple axes — people, objects, reputation, goals. Each axis carries its own weight:

$$
\mathcal{W}_{t+1} = \mathcal{W}_t + \eta \cdot \mathcal{L}\!\left(E_{\mathcal{W}_t}(x_t),\, y_t\right)
$$

This is why Safety ($S_t$), Value ($V_t$), and Reward ($R_t$) priors differ from person to person.

### 2. EIE Inference Engine

Raw objective events ($x_t$) are encoded into subjective interpretation:

$$
I_t = E_{\mathcal{W}_t}(x_t)
$$

generating emotional prediction error:

$$
\Delta \Phi_t = I_t - Exp_t(\mathcal{W}_t)
$$

### 3. SVR Behavioral Conservation Law (soft)

Behavioral energy drifts gradually toward a target total energy across Safety, Value, Reward:

$$
w_S S_t + w_V V_t + w_R R_t \approx E_{\text{total}}(t)
$$

### 4. Homeostatic Action Policy ($a_t$)

External behavior minimizes equilibrium distortion:

$$
a_t = \arg\min_{a \in \mathcal{A}} \left| E_{\text{total}}(t) - \mathbf{w}_t^\top \left(\mathbf{z}_t + \Delta\mathbf{z}(a,\Delta\Phi_t)\right) \right|
$$

When negative $\Delta \Phi_t$ drops $V_t$ and $R_t$, $S_t$ compensates (defensive withdrawal, silence, or cutting ties) to restore balance.

```mermaid
flowchart LR
    x[Raw Event x_t] --> W[Personal Reality W_t & Encoder E_Wt]
    W --> I[Interpretation I_t]
    Exp[Expectation Exp_t] --> D[Emotional Delta ΔΦ_t]
    I --> D
    D --> S[SVR Conservation w_S·S + w_V·V + w_R·R ≈ E_total]
    S --> a[Action a_t]
    a -.->|feedback/update| W
```

## Key Behavioral Insights

1. **Defensive Escalation.** Negative emotional delta reduces Value and Reward; the conservation law forces Safety to compensate, producing withdrawal, silence, or cutting ties.
2. **Emotional Autonomy ($Exp_t \to 0$).** As expectation vanishes, prediction error collapses regardless of the event; behavior stops being reactive to others' updates.
3. **De-escalation via Emotional Acknowledgement.** Naming $\Delta \Phi_t$ reduces the need for Safety to over-compensate, allowing $V_t$ and $R_t$ to recover without defensive spikes.

## How to use the simulator

1. Pick a **Personal Reality axis** — it sets the starting balance of Safety / Value / Reward.
2. Move sliders for **Event impact on Value**, **Event impact on Reward**, **Expectation level**, and **Total energy**.
3. Click **Step** to advance time one tick; watch the histogram and time series update.
4. Click **Reset history** to clear the time series and start over.

## Deployment

Enable GitHub Pages under Settings → Pages (source: `main` / root).