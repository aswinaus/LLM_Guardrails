# LLM_Guardrails Reusable Framework
Rather than implementing guardrails separately for every LLM, Agent or document processing workflows  you can build a centralized, reusable, model-agnostic guardrails.

<img width="1748" height="822" alt="image" src="https://github.com/user-attachments/assets/7d5f51ae-e03c-4d2b-a7d2-03b56d86239c" />

# Reusable Guardrails Framework for Enterprise AI

Rather than implementing guardrails separately for every LLM, agent, or document processing workflow, you can build a centralized, reusable, model-agnostic guardrails framework that can be consumed by multiple components and across other enterprise AI applications.

The fundamental design principle is to decouple guardrail policies, guardrail implementation, AI models and application orchestration.

## 1. Proposed architecture

```text
                                          CONSUMING APPLICATIONS
                                Document Processing · Tax Asset Generation
                               Knowledge Advisor · Multi-Agent Orchestrator

                                                    ↓

                                      Reusable AI Guardrails Gateway
                                              Policy Engine
                              Policy selection · Configuration · Versioning

                        Input Guardrails — PII, confidentiality, prompt injection
    Output Guardrails — Leakage, grounding, schema validation, RIME re-identification risk assessment
                         Tool Guardrails — Authorization, arguments, tool results
                         Retrieval Guardrails — Access control, document security

                                      Guardrail Provider Abstraction
                              Standard interface · Pluggable implementations
                                    NeMo IORails · Presidio · Qwen3-8B
                          Azure Content Safety · Custom Python · Pydantic · RIME

                                          Policy Decision Point
                                     ALLOW · BLOCK · REVIEW · REDACT

                                                    ↓

                                 Azure OpenAI · Local LLMs · Agent Tools

                                                    ↓

                                        Cross-cutting capabilities
                     Audit · OpenTelemetry · MLflow · Policy evaluation · Governance
```

RIME (Re-Identification Measure Engine) is a core, mandatory output rail for tax asset release. It evaluates residual re-identification risk after generation and de-identification, independently of direct PII detection. The assessment covers Asset, Client_issue and Knowledge_generated in knowledge_asset.

### Output rail execution and release control

```text
                                   Azure OpenAI — Tax Asset Generation
                                             Generated asset

                                                    ↓

                                          Reusable Output Rails
           Residual PII · Client confidentiality · Schema · Grounding · Knowledge preservation
   RIME: direct identifiers · k-anonymity · uniqueness · outliers · dominance · single-entity detection

                                                    ↓

                                             Policy decision
                                 LOW: proceed to remaining release checks
     MEDIUM / HIGH / CRITICAL: remediate within approved boundary, reassess and compare before/after
                                       risk; otherwise human review

                                                    ↓

                                            Release and audit
                               Release only when all mandatory checks pass
                           knowledge_asset_rime_assessment · Asset_Audit_Rails
```

An improved risk score alone does not authorize publication. Restricted audit retention is distinct from release into the knowledge repository. Remediation must use an approved security boundary; all affected output rails must be rerun.

## 2. Reusable guardrail catalog

Each guardrail should be developed as an independent component with a standardized input and output contract.

| Guardrail | Implementation | Reusability |
| --- | --- | --- |
| PII detection | Presidio, NER | Enterprise-wide |
| PII redaction | Deterministic Python | Enterprise-wide |
| Client confidentiality | Qwen3-8B | Professional services |
| Prompt injection | IORails / Azure Prompt Shields | Enterprise-wide |
| Jailbreak detection | IORails / safety model | Enterprise-wide |
| Content moderation | Azure AI Content Safety | Enterprise-wide |
| Hallucination detection | Groundedness evaluator | Enterprise-wide |
| JSON schema validation | Pydantic | Enterprise-wide |
| Tax knowledge preservation | Custom domain evaluator | Domain-specific |
| Tool authorization | RBAC / policy engine | Enterprise-wide |
| Sensitive information leakage | Presidio + contextual model | Enterprise-wide |
| Document access validation | Entra ID / ACL | Enterprise-wide |
| Re-identification risk assessment | RIME (deterministic privacy assurance) | Enterprise-wide, configurable |
| Semantic remediation | Approved Azure OpenAI | Domain-specific configuration |

The implementation can change without requiring changes to consuming applications.

For example, if evaluation establishes that another local model performs better than Qwen3-8B for client confidentiality detection, you replace the provider rather than redesigning the guardrails framework.

### Privacy assurance measurements within output rails

RIME v1.0 uses deterministic statistical and structural measurements without requiring an LLM for its core assessment.

| Measurement | Existing criteria | Purpose |
| --- | --- | --- |
| Direct identifier detection | Regex and identifier rules | Detect remaining direct identifiers |
| K-anonymity | k=5 | Identify insufficient anonymity groups |
| Entity uniqueness | Unique entity analysis | Identify distinctive characteristics |
| Outlier detection | Absolute Z-score > 3 | Detect unusually distinctive numerical values |
| Dominance analysis | Dominance > 50% | Detect disproportionate entity representation |
| Single-entity detection | Single identifiable entity | Identify concentrated disclosure risk |

These are design thresholds, not universal privacy guarantees. K-anonymity requires an appropriate reference population and defined quasi-identifiers.

For example, an anonymized asset describing a multinational pharmaceutical organization headquartered in a small European jurisdiction, with annual revenue of $18.73 billion, restructuring three subsidiaries in 2025, may pass direct PII, regex, client name and residual PII checks yet present elevated re-identification risk. The combination of industry, jurisdiction, revenue, transaction structure and year may reveal the client.

An approved LLM can generalize the statement to: “A multinational organization completed a cross-border restructuring involving multiple subsidiaries.” RIME reassesses the remediated asset. RIME measures risk; the LLM performs semantic remediation. Tax knowledge preservation and grounding must also be revalidated.

## 3. Policy as Code

Instead of hardcoding guardrail execution inside every Databricks notebook or agent, define reusable policies through YAML configuration.

### Tax asset generation policy

```yaml
policy:
  id: tax-asset-generation
  version: "1.1"
  fail_closed: true

  input_guardrails:
    - name: pii_detection
      provider: presidio
      on_failure: block

    - name: client_confidentiality
      provider: qwen3_8b
      on_failure: block

    - name: prompt_injection
      provider: nemo_iorails
      on_failure: block

  output_guardrails:
    - name: pii_leakage
      provider: presidio
      on_failure: block

    - name: client_information_leakage
      provider: qwen3_8b
      on_failure: review

    - name: schema_validation
      provider: pydantic
      on_failure: block

    - name: source_grounding
      provider: domain_grounding_evaluator
      on_failure: review

    - name: reidentification_risk
      provider: rime
      mandatory: true
      configuration:
        k_anonymity: 5
        outlier_z_score: 3
        dominance_threshold: 0.50
      risk_actions:
        low: pass
        medium: remediate
        high: remediate
        critical: remediate
      remediation:
        provider: approved_azure_openai
        max_attempts: 1
        reassess_after_remediation: true
        require_release_threshold: true
        on_failure: human_review
      audit:
        persist_original_assessment: true
        persist_final_assessment: true
        persist_evidence: true
```

### Knowledge Advisor policy

```yaml
policy:
  id: knowledge-advisor
  version: "1.0"
  fail_closed: true

  input_guardrails:
    - name: prompt_injection
      provider: nemo_iorails
      on_failure: block

    - name: jailbreak_detection
      provider: nemo_iorails
      on_failure: block

  output_guardrails:
    - name: pii_leakage
      provider: presidio
      on_failure: block

    - name: source_grounding
      provider: domain_grounding_evaluator
      on_failure: review

  tool_guardrails:
    - name: tool_authorization
      provider: enterprise_rbac
      on_failure: block
```

Both applications reuse the same guardrail implementations but enforce different policies.

This YAML is a proposed framework configuration schema, not native NVIDIA IORails configuration.

## 4. Standardized guardrail interface

Use an abstraction so that every guardrail follows the same contract.

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from enum import Enum


class Decision(str, Enum):
    ALLOW = "ALLOW"
    BLOCK = "BLOCK"
    REVIEW = "REVIEW"
    REDACT = "REDACT"


@dataclass
class GuardrailResult:
    guardrail_name: str
    decision: Decision
    reason_code: str
    confidence: float | None = None
    sanitized_content: str | None = None
    metadata: dict = field(default_factory=dict)


class BaseGuardrail(ABC):

    @abstractmethod
    async def evaluate(
        self,
        content: str,
        context: dict
    ) -> GuardrailResult:
        pass
```

Every provider implements this interface:

```python
class PresidioGuardrail(BaseGuardrail):
    ...

class QwenConfidentialityGuardrail(BaseGuardrail):
    ...

class NeMoIORailsGuardrail(BaseGuardrail):
    ...

class AzureContentSafetyGuardrail(BaseGuardrail):
    ...

class TaxAssetSchemaGuardrail(BaseGuardrail):
    ...

class RIMEGuardrail(BaseGuardrail):
    ...
```

This is essentially the Strategy Pattern combined with the Adapter Pattern and Dependency Inversion.

The RIME adapter returns a policy decision, risk level, reason codes and evidence references in the standard result contract. A risk category is not a calibrated probability. Missing reference data or assessment failure must prevent automatic release.

```text
                                        Output privacy assessment
                         RIME adapter: Asset · Client_issue · Knowledge_generated

                                                    ↓

                                           Measurement engines
                                Feasibility: can re-identification occur?
                                      Likelihood: how likely is it?
                                  Impact: what is the potential impact?

                                                    ↓

                                            Risk Logic Engine
                                      LOW · MEDIUM · HIGH · CRITICAL

                                                    ↓

                                             Controls Engine
                                     Recommended mitigation controls

                                                    ↓

                                         Standard GuardrailResult
                         Structured risk assessment and restricted evidence pack
```

## 5. Guardrail registry

Maintain a centralized registry of approved guardrails.

```python
GUARDRAIL_REGISTRY = {
    "pii_detection": PresidioGuardrail(),
    "client_confidentiality": QwenConfidentialityGuardrail(),
    "prompt_injection": NeMoIORailsGuardrail(),
    "content_safety": AzureContentSafetyGuardrail(),
    "schema_validation": TaxAssetSchemaGuardrail(),
    "reidentification_risk": RIMEGuardrail()
}
```

In production, the registry should also maintain:

| Attribute | Example |
| --- | --- |
| Guardrail ID | client_confidentiality |
| Version | 2.1.0 |
| Model | Qwen3-8B-Domain-SFT |
| Model version | v5 |
| Evaluation dataset | Domain-Golden-v3 |
| Approval status | Approved |
| Policy owner | Tax Quality |
| Deployment status | Production |
| Fallback behavior | Block |

This connects directly to the model evaluation and qualification framework discussed earlier.

The registry also records the RIME engine version (v1.0 in the design), policy version, reference population version, threshold configuration, qualification evidence and approval status. Approval must be verified; it is not assumed from registration.

## 6. Reusability across AI workflows

### Guardrail reuse matrix

Illustrative policy assignments

| Guardrail | Document processing | Asset generation | Advisor | Agent tools |
| --- | --- | --- | --- | --- |
| PII detection | Yes | Yes | Yes | — |
| Client confidentiality | Yes | Yes | Yes | Yes |
| Prompt injection | — | Yes | Yes | Yes |
| Content safety | — | Yes | Yes | Yes |
| Schema validation | — | Yes | — | Yes |
| Source grounding | — | Yes | Yes | — |
| Tool authorization | — | — | Yes | Yes |
| Knowledge preservation | Yes | Yes | — | — |
| Re-identification risk (RIME) | As needed | Mandatory | As needed | As needed |

Audit, Consulting, Tax, HR and Legal can potentially consume the same engine with different risk policies, reference datasets and confidentiality requirements.

| Privacy assurance component | Reusability |
| --- | --- |
| Feasibility Engine | Enterprise-wide |
| Likelihood and Impact Engines | Enterprise-wide, configurable |
| Risk Logic Engine | Enterprise-wide |
| Controls Engine | Configurable by business domain |
| K-anonymity | Enterprise-wide, appropriate reference population required |
| Outlier detection, dominance, entity uniqueness | Enterprise-wide |
| Semantic remediation | Domain-specific configuration |
| Evidence and audit framework | Enterprise-wide |

## 7. How to qualify reusable guardrails

You should benchmark each guardrail independently and then evaluate the combined policy.

| Evaluation level | What is tested |
| --- | --- |
| Model evaluation | Accuracy of Qwen, NER or safety models |
| Guardrail evaluation | Detection accuracy and blocking decisions |
| Policy evaluation | Combined effectiveness of multiple guardrails |
| Integration evaluation | Correct enforcement within applications |
| Adversarial evaluation | Attempts to bypass security controls |
| Regression evaluation | Impact of model or policy updates |

For example, replacing Qwen3-8B with another model should trigger automated regression testing of every policy consuming the client-confidentiality guardrail.

Qualify RIME against known re-identification scenarios, combinations of quasi-identifiers, reference population coverage, false release and false block rates, and before/after remediation outcomes. Test knowledge preservation alongside risk reduction. Revalidate when thresholds, reference populations, policies or engine versions change. Statistical indicators alone cannot guarantee anonymity.

## 8. Recommended deployment architecture

For Azure and Databricks environment, I would support two consumption patterns.

### Batch processing

Millions of documents

```text
                                           Databricks Executors

                                                    ↓

                                      Reusable Python Guardrails SDK
                             Shared policies · RIME deterministic assessment

                                                    ↓

                                     Local / Private Model Inference
```

Minimizes network overhead and supports distributed batch processing.

### Real-time processing

Agents and interactive applications

```text
                                        Microsoft Agent Framework

                                                    ↓

                                           Guardrails REST API
                                 Shared policies · RIME output assessment

                                                    ↓

                                        Azure Container Apps / AKS
```

Centralized enforcement for real-time agent interactions.

Both deployment patterns consume the same versioned guardrail implementations and policy definitions.

For mandatory security controls, enforcement must occur before data leaves the approved security boundary. A guardrails service that applications can bypass is not sufficient.

For batch workloads, distribute RIME assessment across Databricks executors using versioned reference statistics computed at the appropriate population level, not independently within arbitrary partitions. Persist restricted assessment evidence and before/after results in the existing audit stores. For real-time workloads, expose the same engine through the shared API where the required reference context is available.

## 9. Architecture design principles

| Principle | Benefit |
| --- | --- |
| Model agnostic | Replace models without application changes |
| Provider agnostic | Avoid dependency on NVIDIA or Microsoft alone |
| Policy as Code | Version-controlled security policies |
| Composability | Combine independent guardrails |
| Reusability | Build once and consume across applications |
| Fail closed | Prevent unvalidated data from proceeding |
| Observability | Measure effectiveness, latency and failures |
| Extensibility | Introduce new guardrails without redesign |
| Centralized governance | Consistent enterprise security standards |
| Distributed execution | Scale with Databricks workloads |
| Privacy assurance by design | Measure residual re-identification risk before release |
| Evidence-based release | Require approved thresholds and all mandatory rails to pass |

## 10. What I would call this architecture

### Enterprise Reusable AI Guardrails Framework

The framework would consist of seven core components:

1. Guardrail Registry — Catalog of approved guardrails.
2. Policy Engine — Defines which guardrails apply.
3. Execution Engine — Executes guardrails sequentially or concurrently where safe.
4. Provider Abstraction — Integrates models and third-party frameworks.
5. Evaluation Framework — Qualifies guardrails before deployment.
6. Observability Framework — Monitors effectiveness and compliance.
7. Privacy Assurance Engine (RIME) — Core output rail for deterministic re-identification risk measurement, mitigation recommendations, reassessment and release verification.

The most important architectural decision is that NeMo IORails should be a pluggable provider within reusable guardrails framework, not the foundation of the entire framework.

That way, Enterprise AI owns its security policies, evaluation standards and enforcement mechanisms independently of the underlying AI models and guardrail technologies.

The proposed interfaces, policy assignments and deployment patterns are architectural recommendations; they would still need to be validated against actual enterprise AI workloads and enterprise security requirements. RIME implementation details and thresholds are carried forward from the prior design and have not been independently verified against source code or evaluation results.
