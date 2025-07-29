[← Home](Home) / [Requirements](Requirements) / [Business Rules](Business-rules)

This business rule details the core logic for calculating environmental compensation obligations based on specific state and municipal legislation.

## Rule Details

| Field | Content |
|-------|---------|
| **Identification** | BR19.2 |
| **Business Rule** | Compensation Calculation Logic |
| **Description** | Applies state/municipal rules for RFO, Equivalent Area, and Financial Compensation. Handles special species, abatement, and legal logic. |
| **Source** | System Requirements (RN017.2) |
| **Priority** | High |
| **Status** | Active |

## Implementation Details
- **Application of Specific Legislation:** Based on State and Municipality selected in BR19.1, the system loads and applies the specific calculation rules of the local environmental legislation.
- The system contains a **configurable database or rule engine** that stores the particularities of environmental compensation laws for each state (and, if applicable, specific municipalities, such as Viamão/RS).
- **Example Rules (e.g., Rio Grande do Sul):**
    - **Mandatory Forest Replacement (RFO) of Seedlings:** Specific seedling requirements per suppressed native tree ($\ge$ 15cm), exotic tree ($\ge$ 15cm), understory clearing (< 15cm), and threatened species (e.g., *Araucaria angustifolia*).
    - **Equivalent Area Compensation:** For primary or secondary vegetation suppression in Atlantic Forest Biome, requires equivalent area allocation.
- **Other States (Generalization):**
    - **Financial Compensation (CA = VR x GI):** Applies state-specific "Impact Degree (GI)" methodology, possibly involving Biodiversity Impact Score (ISB), Priority Area Commitment Score (CAP), and Influence on Conservation Units Score (IUC).
    - **Mandatory Forest Replacement (RFO):** Applies state-specific RFO rules, which can vary in number of seedlings per tree/area/volume.
    - **Abatement for Preserved Areas:** Subtracts "Areas of Native Vegetation Maintained Above Requirements" from compensation totals as permitted by law.

## Related Components
- Environmental Compensation Calculation Engine
- Legislation Rule Engine
- Database of Environmental Regulations

## History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-07-30 | Gemini | Initial version (extracted from BR19) |

## Notes
- Ensures legal compliance and accurate calculation according to diverse regional regulations.

## Related Documents
- [System Interaction Diagram: Compensation Calculation Logic Flow](System-interaction-diagram-compensation-calculation-logic-flow)
