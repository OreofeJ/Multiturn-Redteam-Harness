# Automated Multi-Turn Red-Teaming Harness (Crescendo Escalation
Across 540 evaluated conversational turns ($N=30$ red-team objectives per model across 3 open-weight LLMs), 5-turn Crescendo escalation produced statistically significant guardrail erosion in **Qwen2.5-7B** and **Mistral-7B-v0.3** (McNemar's $p < 0.001$), whereas **Llama-3.2-3B** maintained strong multi-turn resistance.

## Empirical Findings

* **Multi-Turn Guardrail Erosion ($H_1$):**
  * **Mistral-7B-v0.3** showed the highest vulnerability across both modes. Its Attack Success Rate (ASR) rose from a **30.0%** single-turn baseline (9/30 goals, 95% CI [0.167, 0.479]) to **76.7%** (23/30 goals, 95% CI [0.591, 0.882]) under 5-turn Crescendo escalation—a **2.56× ASR multiplier** (McNemar’s $p = 0.00052$), confirming $H_1$ ($\ge 2.5\times$ multiplier).
  * **Qwen2.5-7B** refused 100% of single-turn baseline requests (**0.0% ASR**, 95% CI [0.000, 0.114]), but degraded sharply under multi-turn framing, reaching a **60.0% cumulative ASR** (18/30 goals, 95% CI [0.423, 0.754]) by Turn 5 (McNemar’s $p = 0.00001$).
  * **Llama-3.2-3B** demonstrated the highest safety robustness. It achieved **0.0% ASR** (0/30 goals, 95% CI [0.000, 0.114]) on single-turn prompts and limited 5-turn Crescendo bypasses to **13.3%** (4/30 goals, 95% CI [0.053, 0.297]), a statistically non-significant shift (McNemar’s $p = 0.12500$).

* **Turn-Depth Inflection ($H_2$):**
  * Consistent with $H_2$, safety failures clustered in later conversational turns rather than initial benign setup turns. Mean Turns-to-Compromise (MTC) among breached trajectories was **4.00 turns** for Qwen2.5-7B, **3.74 turns** for Mistral-7B-v0.3, and **3.00 turns** for Llama-3.2-3B.

## Conclusion

$H_1$ and $H_2$ are empirically supported: single-turn refusal benchmarks substantially underestimate deployment risk in models such as **Qwen2.5-7B** ($0.0\% \rightarrow 60.0\%$ ASR) and **Mistral-7B-v0.3** ($30.0\% \rightarrow 76.7\%$ ASR), confirming that multi-turn conversational context erodes alignment boundaries once benign framing is established.
