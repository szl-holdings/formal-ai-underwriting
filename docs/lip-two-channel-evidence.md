# Two-Channel Evidence Doctrine and the Connector-Receipt Type

Status: RESEARCH SPECIFICATION, PROPOSE-ONLY. Derived from the estate leader study of AI Mindmeld: A Latent Interconnect Protocol (Golkar, Kovalic, Ho, September 2026, arXiv:2610.30215; code Apache-2.0 at PolymathicAI/AI-Mindmeld). Study lap 2026-12-04. Nothing here is deployed; nothing here certifies anything.

## 1. The problem the paper surfaced

The Latent Interconnect Protocol (LIP) injects specialist-model representations directly into a frozen LLM's hidden states through small learned connectors. This opens a channel with high information bandwidth but no textual surface: the claim enters the LLM's reasoning as latent state, and the paper's own evaluation documents that current LLMs do not interpret it reliably. Two findings, both from the paper's main text:

- LLMs were not trained to treat specialist representations as native inputs; access to information does not ensure its reliable interpretation, integration, or use during reasoning. The LLM sometimes describes an injected protein representation as a familiar word or protein name.
- Generating a rationale before answering reduces protein property prediction performance across all three evaluated LLMs (Gemma 3 4B, Gemma 3 12B, Kimi K2.6).

In estate vocabulary: a latent channel can carry plausible-looking wrongness with no certificate surface. That is the same threat class the Lambda gate exists to catch, arriving through a new door.

## 2. Doctrine: two channels, two evidence classes

The estate admits exactly two evidence classes. This enumeration is closed by this specification:

- **Discovery**: information that may guide hypothesis generation, exploration, and the formulation of candidate claims. Latent-injected information is ALWAYS Discovery class. There is NO path by which Discovery-class evidence participates in, informs, influences, biases, or otherwise reaches a Lambda-gated decision. The only permitted transition is re-derivation (Section 3).
- **Certificate**: information re-derived through the certificate channel: a tool call returning explicit values, a COFFEE oracle check, a Lean or Coq formal contract, or another mechanism whose output carries a machine-checkable certificate. Only Certificate-class evidence may participate in a Lambda-gated decision, and a Certificate is REQUIRED for every Lambda-gated claim.

The word "inform" is deliberately absent from the Discovery permissions. A latent channel that "informs" a gated decision would create a loophole exactly as wide as the channel itself.

## 3. The transition rule: re-derivation, not aggregation

A Discovery-class finding may name a claim ("this molecule may inhibit this protein"). Before that claim can be gated, the claim itself must be re-derived through the certificate channel: the same proposition, checked by an explicit-verifier mechanism, producing a certificate receipt that references the discovery receipt as lineage but does NOT inherit its evidence class. Evidence class is a property of the verification channel, never of the pedigree.

## 4. Connector-receipt type extension

Every LIP connector invocation MUST emit a connector receipt (schema extension of the signed training-data receipt family):

| Field | Content |
| --- | --- |
| specialist_id | The specialist model and extraction recipe (read layers, pooling) |
| llm_id | The frozen receiver LLM and revision |
| connector_weight_hash | sha256 of the connector artifact (maps, standardization, schedule) |
| injection_schedule | The selected injection layers and learned mixing weights |
| evidence_class | Exactly one of: Discovery, Certificate. For latent injection this is ALWAYS Discovery |
| lineage | Optional reference to the discovery receipt that prompted re-derivation, for Certificate-class receipts only |

Receipt formula (Lean-checkable form, to be formalized alongside the existing receipt formulas): a claim is Lambda-gated admissible if and only if it carries a receipt whose evidence_class is Certificate. Any connector receipt, by construction of the protocol, has evidence_class Discovery and therefore NEVER satisfies admissibility on its own.

## 5. Honest scope

- This document does not claim LIP works, does not claim connectors are safe, and does not endorse any model. The paper's own evidence cuts against strong claims in the near term.
- The interpretation-fidelity property (that a frozen LLM conditioned on a latent slot answers as it would given a faithful textual rendering) is UNPROVEN and is treated as a tracked conjecture in the Lean workstream (lutar-lean, LipInterconnect.lean).
- License note: AI-Mindmeld code is Apache-2.0; released connectors are CC BY 4.0 with the ChemFM and PGLM families CC BY-NC. NC items are excluded from monetized paths (Cloudflare, x402, PyPI) until a license review says otherwise.

## 6. References

- Siavash Golkar, Jake Kovalic, Shirley Ho. AI Mindmeld: A Latent Interconnect Protocol. September 2026. https://polymathic-ai.org/papers/aimm.pdf (preprint arXiv:2610.30215)
- PolymathicAI/AI-Mindmeld repository: https://github.com/PolymathicAI/AI-Mindmeld
- Released connectors: https://huggingface.co/sgolkar/ai-mindmeld-connectors
- Kimi advisory AIMM-ABSORB-EXEC-20261204-b52c7e19 (echo exact; conditions carried: two constructors only, no inform-or-influence language, Certificate required for Lambda-gated claims)
