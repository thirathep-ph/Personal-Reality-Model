# Personal Reality Model

**[Interactive demo →](https://thirathep-ph.github.io/Personal-Reality-Model/)**

```mermaid
flowchart TB
    subgraph READ["Reading and expecting"]
        direction LR
        x[Event x_t] --> E[Encoder f_p] --> I[Interpretation I_t]
        W[Personal reality W^p] --> DEC[Decoder d_p] --> Exp[Expectation Exp_t]
    end
    Exp --> D[Prediction error ΔΦ_t]
    I --> D
    D --> Z[Weights from S · V · R losses]
    Z --> SVR[softmax → S · V · R shares]
    SVR --> a[Action a_t: defensive or offensive]
    a -.->|update, slowed by attachment α| W
```

**Overview.** An event is read by a personal encoder into an interpretation. A personal decoder turns personal reality into an expectation. Their difference drives Safety · Value · Reward shares, which shape a defensive or offensive action — or a positive one that makes another person feel safe, valued, and rewarded. Actions feed back into personal reality, slowed by attachment.

## Abstract

We describe a small model of how the same event can lead to different reactions in different people. Every person carries a personal reality: the things they value and how much they matter to them. A personal encoder reads the event; a personal decoder turns that reality into an expectation. Comparing the reading with the expectation produces a prediction error, which shifts the balance between Safety, Value, and Reward. The model captures several patterns: a defensive or offensive safety response after a loss, calm when nothing is expected, staying put under attachment even as error accumulates, and recovery when the loss passes.

## 1. Introduction

The same event can comfort one person and wound another. We model this with two person-specific components: a reality of what matters, and an encoder for how events are read. A decoder turns that reality into an expectation. The event is the same; the interpretation is not. Comparing interpretation with expectation gives a three-part error — Safety, Value, Reward. A drop in any of them raises the Safety share, which may show as withdrawal or as asserting and protecting. Attachment can hold a person in place even while the error keeps accumulating.

## 2. Methodology

### 2.1 Personal reality

For a person $p$, each thing $i$ they value has a weight $w_i^p$ and a position $\mathbf{z}_i^p=(s_i,v_i,r_i)$ on three axes — Safety, Value, and Reward:

$$
\mathcal{W}^p=\{(w_i^p,\mathbf{z}_i^p)\}.
$$

Personal reality is not fixed. After an event it drifts toward what was experienced:

$$
\mathcal{W}_{t+1}^{p}=\mathcal{W}_t^{p}+(1-\alpha^p)\,\eta\ \Delta\Phi_t^{p}.
$$

Here $\eta$ is how readily the person updates; $\alpha^p\in[0,1]$ is attachment — how strongly the person holds on to the current reality. High $\alpha^p$ slows or prevents change: the person is reluctant to leave or adapt even when prediction error accumulates.

Two people can value the same things by different amounts, which is why they start from different expectations.

### 2.2 Encoder, decoder, interpretation, and expectation

The encoder is personal. It combines what a person values, their own bias $b^p$, and how sensitive each thing is to what happened:

$$
I_t^p=\sum_i w_i^p\big(\mathbf{z}_i^p+b^p+A_i\ \delta(x_t)\big).
$$

A personal decoder $d_p$ turns personal reality into an expectation — what the person predicts will happen given what matters to them:

$$
Exp_t^p=d_p(W^p),
$$

and the prediction error is the difference:

$$
\Delta\Phi_t^p=I_t^p-Exp_t^p.
$$

### 2.3 From error to balance

A loss to Safety, Value, or Reward raises the Safety weight. This can appear as a defensive response (withdrawal, silence) or an offensive one (asserting, protecting, confronting) — the direction depends on the situation, not on the share itself. These weights are turned into shares that always add up to one:

$$
z_S=\kappa\max\!\big(0,-(\Delta\Phi_S+\Delta\Phi_V+\Delta\Phi_R)\big),\quad
z_V=\kappa\Delta\Phi_V,\quad z_R=\kappa\Delta\Phi_R,
$$

$$
(S_t,V_t,R_t)=\mathrm{softmax}(z/\tau).
$$

Here $\kappa$ scales how strongly a prediction error moves the shares; $\tau$ controls how sharply one dimension dominates — a low $\tau$ gives a decisive response, a high one keeps the shares mixed.

The action a person takes is the one that disturbs this balance the least:

$$
a_t=\arg\min_{a\in\mathcal{A}}\left|E_{\text{total}}(t)-\mathbf{w}_t^\top\big(\mathbf{z}_t+\Delta\mathbf{z}(a,\Delta\Phi_t)\big)\right|.
$$

## 3. Results and interpretation

### 3.1 A worked example

Alice experiences a rejection — a drop of $0.3$ in both Value and Reward. The model gives:

| Stage | $(S,V,R)$ |
|-------|-----------|
| Interpretation $I$ | $(0.58,\ 0.20,\ 0.11)$ |
| Expectation $Exp$ | $(0.95,\ 1.02,\ 0.66)$ |
| Prediction error $\Delta\Phi$ | $(-0.37,\ -0.82,\ -0.54)$ |
| Weights $z$ | $(1.63,\ -0.98,\ -0.65)$ |
| Final shares | $(0.79,\ 0.09,\ 0.12)$ |

**Table 1.** Alice under rejection. Value and Reward fall, so Safety rises to 0.79 — withdrawal or silence.

Bob, facing the same event, reads it as $I=(0.18,0.58,0.08)$ and ends at $S=0.74$: same event, different encoder and decoder, different outcome. When expectation drops to zero, the error disappears and the shares level out at $(0.33,0.33,0.33)$. When the reading exceeds expectation, Value and Reward take the larger shares.

A loss felt directly in Safety — feeling unsafe — also raises the Safety share, even if Value and Reward are unchanged. The resulting action may be defensive (withdrawal) or offensive (asserting, protecting); the share alone does not decide the direction. With attachment $\alpha^p$ near 1, the update term $(1-\alpha^p)\eta\Delta\Phi_t^p$ shrinks: the person stays in place even while prediction error keeps accumulating.

### 3.2 Response patterns

- **Safety response.** A drop in Safety, Value, or Reward raises the Safety share. It may appear defensive (withdrawal, silence) or offensive (asserting, protecting, confronting) — the direction depends on the situation.
- **Emotional autonomy.** With no expectation from the decoder, there is no error to react to; the balance stays level.
- **Attachment.** High $\alpha^p$ holds personal reality in place — the person stays even when prediction error keeps accumulating, reluctant to leave or adapt.
- **Recovery.** When the loss passes, Safety no longer needs to compensate.
- **Positive action.** An action that makes someone feel safe, valued, or rewarded raises their interpretation above expectation, so $\Delta\Phi$ becomes positive. The Safety share falls — the person no longer needs a guard — and Value and Reward dominate. They respond by approaching, speaking up, and staying connected rather than withdrawing or attacking.

### 3.3 Seeing it in the simulator

![Five stages of the model under rejection](figures/event-to-action-chain.png)

**Figure 1.** Alice under rejection, shown in five steps: the event, three people's readings, interpretation against expectation, prediction error, and the resulting balance.

![Personal realities of three people](figures/three-personal-realities.png)

**Figure 2.** Alice, Bob, and Charlie. Each dot is something they value — money, a partner, work, health, freedom. Where the dot sits shows how much that thing serves Safety, Value, or Reward for that person.

## 4. Conclusion

This model links what a person values to how they read an event through an encoder, and links that reading to a shifting balance between Safety, Value, and Reward via a decoder-built expectation. It reproduces a defensive or offensive response to loss, a level response when nothing is expected, staying put under attachment, and recovery when the loss passes. The model describes how a balance shifts rather than predicting what someone will do.

## Disclaimer *

This project is an educational conceptual model, not medical, psychological, or therapeutic advice. It is not intended to diagnose, treat, or influence any person's condition or behavior, and no professional–client relationship is created by reading or using it. Its constants were chosen to make the examples clear, not measured from data, and it does not predict real behavior.

To the fullest extent permitted by law, the author makes no warranties and is not liable for any loss, damage, or harm arising from the use of, or reliance on, this model, its outputs, or the accompanying simulator. Use it at your own risk. For personal or clinical guidance, consult a qualified professional.
