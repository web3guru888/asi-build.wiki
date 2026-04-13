# Phase 31.3 — NormTracker: Social Norm Acquisition & Cultural Compliance

> **Issue**: [#661](https://github.com/web3guru888/asi-build/issues/661) | **Status**: Specified | **Show & Tell**: [#668](https://github.com/web3guru888/asi-build/discussions/668) | **Q&A**: [#669](https://github.com/web3guru888/asi-build/discussions/669)

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Data Model](#data-model)
- [Norm Acquisition](#norm-acquisition)
- [Compliance Checking](#compliance-checking)
- [Cultural Adaptation](#cultural-adaptation)
- [Norm Evolution Detection](#norm-evolution-detection)
- [Integration with Moral Framework](#integration-with-moral-framework)
- [Metrics & Observability](#metrics--observability)
- [Testing Strategy](#testing-strategy)
- [References](#references)

---

## Overview

`NormTracker` manages the system's awareness of **social norms** — the implicit and explicit rules governing acceptable behavior within communities and cultures. While `MoralFramework` (31.1) handles abstract ethical principles, `NormTracker` bridges the gap to **situated social behavior**, enabling culturally sensitive ethical reasoning.

### Key Capabilities

1. **Norm acquisition**: Learn new social norms from explicit rules or observed behavior
2. **Compliance monitoring**: Check actions against applicable norms in real-time
3. **Cultural adaptation**: Switch between cultural profiles with different norm sets
4. **Evolution detection**: Track norms that are strengthening, weakening, or emerging
5. **Violation reporting**: Generate structured violation reports with suggested corrections

### Theoretical Foundation

The component draws on:
- **Bicchieri's Grammar of Society**: Norms as conditional preferences (empirical + normative expectations)
- **Hofstede's Cultural Dimensions**: Six dimensions for modeling cultural variation
- **Cialdini's Norm Typology**: Descriptive norms (what people do) vs. injunctive norms (what people approve of)

## Architecture

```
┌────────────────────────────────────────────────────────────┐
│                        NormTracker                          │
│                                                             │
│  ┌──────────────────┐  ┌──────────────────────────────────┐│
│  │   Norm Database   │  │     Cultural Profile Manager     ││
│  │                   │  │                                  ││
│  │ • SocialNorm      │  │ • CulturalProfile               ││
│  │ • category        │  │ • Hofstede dimensions            ││
│  │ • strength        │  │ • Active/overridden norms        ││
│  │ • domain          │  │ • Profile switching              ││
│  │ • conditions      │  │                                  ││
│  │ • exceptions      │  │                                  ││
│  └────────┬──────────┘  └──────────────┬───────────────────┘│
│           │                            │                    │
│           ▼                            ▼                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Compliance Engine                       │   │
│  │                                                      │   │
│  │  1. Get applicable norms (domain + culture filter)   │   │
│  │  2. Check conditions / exceptions                    │   │
│  │  3. Evaluate compliance score                        │   │
│  │  4. Generate NormViolation if below threshold        │   │
│  │  5. Suggest correction                               │   │
│  └──────────────────────┬──────────────────────────────┘   │
│                         │                                   │
│                         ▼                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │           Norm Evolution Detector                    │   │
│  │                                                      │   │
│  │  • Track compliance rate over time                   │   │
│  │  • Detect weakening (rate < 30%)                     │   │
│  │  • Detect strengthening (folkway → mores)            │   │
│  │  • Detect emerging patterns                          │   │
│  └─────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────┘
```

## Data Model

### Norm Categories

| Category | Description | Example |
|----------|-------------|---------|
| PRESCRIPTIVE | What one should do | "Acknowledge sources" |
| PROSCRIPTIVE | What one should not do | "Don't share private data" |
| PERMISSIVE | What is acceptable | "May use informal language in chat" |
| CONSTITUTIVE | What counts as what | "Three reviews count as consensus" |

### Norm Strength Hierarchy

```
┌──────────┐
│   LAW    │  weight: 1.0  — codified, formal sanction
├──────────┤
│  TABOO   │  weight: 0.9  — severe prohibition
├──────────┤
│  MORES   │  weight: 0.5  — strong moral expectation
├──────────┤
│ FOLKWAY  │  weight: 0.2  — informal, mild sanction
└──────────┘
```

### Cultural Dimensions (Hofstede)

```python
class CulturalDimension(enum.Enum):
    INDIVIDUALISM = "individualism"           # vs. collectivism
    POWER_DISTANCE = "power_distance"         # acceptance of hierarchy
    UNCERTAINTY_AVOIDANCE = "uncertainty_avoidance"  # tolerance of ambiguity
    MASCULINITY = "masculinity"               # vs. femininity
    LONG_TERM_ORIENTATION = "long_term_orientation"  # vs. short-term
    INDULGENCE = "indulgence"                 # vs. restraint
```

### Core Data Structures

```python
@dataclass(frozen=True)
class SocialNorm:
    norm_id: str
    description: str
    category: NormCategory
    strength: NormStrength
    cultural_context: str        # e.g., "western_professional"
    domain: str                  # e.g., "communication", "privacy"
    conditions: tuple[str, ...]  # context conditions for applicability
    exceptions: tuple[str, ...] = ()
    confidence: float = 1.0
    last_updated: str = ""

@dataclass(frozen=True)
class NormViolation:
    violation_id: str
    norm: SocialNorm
    action_id: str
    severity: float              # 0.0 to 1.0
    context: dict[str, object]
    suggested_correction: str | None = None

@dataclass(frozen=True)
class CulturalProfile:
    profile_id: str
    name: str
    dimensions: dict[str, float]      # dimension → score (0-100)
    active_norms: tuple[str, ...]     # norm_ids active in this culture
    overridden_norms: tuple[str, ...] = ()  # norms not applied
```

## Norm Acquisition

Norms can be acquired through multiple channels:

### 1. Explicit Registration

```python
await norm_tracker.acquire_norm(SocialNorm(
    norm_id="privacy_001",
    description="Do not share user data without explicit consent",
    category=NormCategory.PROSCRIPTIVE,
    strength=NormStrength.LAW,
    cultural_context="universal",
    domain="privacy",
    conditions=("has_user_data",),
))
```

### 2. Observational Learning (Future)

Detect patterns in historical actions to infer new norms:

```
FUNCTION detect_emerging_norms(historical_actions):
    patterns = frequent_pattern_mining(historical_actions, min_support=0.8)
    FOR pattern IN patterns:
        IF NOT matches_existing_norm(pattern):
            proposed_norm = SocialNorm(
                description=describe_pattern(pattern),
                category=infer_category(pattern),
                strength=NormStrength.FOLKWAY,  # start as folkway
                confidence=pattern.support)
            propose_for_review(proposed_norm)
```

## Compliance Checking

The compliance engine evaluates actions against all applicable norms:

```python
async def check_compliance(self, action_id: str, context: dict[str, object]) -> list[NormViolation]:
    domain = str(context.get("domain", "general"))
    culture = self._resolve_culture(context)
    applicable = await self.get_norms(domain, culture)
    
    violations: list[NormViolation] = []
    for norm in applicable:
        if not self._conditions_met(norm.conditions, context):
            continue
        if self._exception_applies(norm.exceptions, context):
            continue
        
        compliance = self._evaluate_compliance(action_id, norm, context)
        self._compliance_history[norm.norm_id].append(compliance >= 0.5)
        
        if compliance < 0.5:
            severity = (1.0 - compliance) * _STRENGTH_WEIGHT[norm.strength.value]
            violations.append(NormViolation(
                violation_id=f"viol_{norm.norm_id}_{action_id}",
                norm=norm, action_id=action_id,
                severity=min(severity, 1.0), context=context,
                suggested_correction=self._suggest_correction(action_id, norm)))
    
    return sorted(violations, key=lambda v: v.severity, reverse=True)
```

### Compliance Flow

```
Action + Context
       │
       ▼
  ┌─────────────────┐
  │ Get applicable   │ ← domain filter + cultural profile
  │ norms            │
  └────────┬─────────┘
           │
           ▼
  ┌─────────────────┐
  │ Check conditions │ ← skip if conditions not met
  └────────┬─────────┘
           │
           ▼
  ┌─────────────────┐
  │ Check exceptions │ ← skip if exception applies
  └────────┬─────────┘
           │
           ▼
  ┌─────────────────┐
  │ Evaluate score   │ ← 0.0 to 1.0
  └────────┬─────────┘
           │
     score < 0.5?
    ┌──────┴──────┐
    ▼             ▼
 Violation    Compliant
 (severity    (record in
  computed)    history)
```

## Cultural Adaptation

Cultural profiles allow the system to adapt norm evaluation to different cultural contexts:

```python
western_professional = CulturalProfile(
    profile_id="western_pro",
    name="Western Professional",
    dimensions={
        "individualism": 75,
        "power_distance": 35,
        "uncertainty_avoidance": 45,
        "masculinity": 55,
        "long_term_orientation": 50,
        "indulgence": 65,
    },
    active_norms=("directness_001", "privacy_001", "punctuality_001"),
    overridden_norms=("hierarchy_deference_001",),  # not enforced in flat orgs
)

east_asian_academic = CulturalProfile(
    profile_id="east_asian_acad",
    name="East Asian Academic",
    dimensions={
        "individualism": 25,
        "power_distance": 70,
        "uncertainty_avoidance": 80,
        "masculinity": 55,
        "long_term_orientation": 85,
        "indulgence": 30,
    },
    active_norms=("hierarchy_deference_001", "face_saving_001", "consensus_001"),
    overridden_norms=("directness_001",),  # indirect communication preferred
)
```

## Norm Evolution Detection

Norms are not static; they strengthen, weaken, and emerge over time:

```python
async def detect_norm_evolution(self, historical_actions: list[dict[str, object]]) -> list[SocialNorm]:
    evolving: list[SocialNorm] = []
    for norm_id, history in self._compliance_history.items():
        if len(history) < 10:
            continue
        recent = history[-10:]
        rate = sum(recent) / len(recent)
        
        if rate < 0.3:  # norm weakening
            evolving.append(self._norms[norm_id])
        elif rate > 0.95 and self._norms[norm_id].strength == NormStrength.FOLKWAY:
            evolving.append(self._norms[norm_id])  # strengthening
    
    return evolving
```

| Evolution Type | Indicator | Action |
|---------------|-----------|--------|
| Weakening | Compliance < 30% over last 10 checks | Flag for review |
| Strengthening | Folkway at 95%+ compliance | Consider promoting to mores |
| Emerging | New consistent pattern detected | Propose as new folkway |
| Obsolescence | No applicable checks in 100 cycles | Archive |

## Integration with Moral Framework

`NormTracker` feeds into the `EthicsOrchestrator` pipeline as the first evaluation stage:

```
1. NormTracker.check_compliance(action, context)
   → list[NormViolation]
   → if critical (severity > 0.9) → VETO (short-circuit)
   
2. MoralFramework.evaluate_action(action, context)
   → list[EthicalEvaluation]
   
3. DilemmaResolver.resolve(dilemma)
   → Resolution
   
4. ValueAligner.evaluate_alignment(action, context)
   → AlignmentReport
```

## Metrics & Observability

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `norm_tracker_checks_total` | Counter | — | Total compliance checks |
| `norm_tracker_violations_total` | Counter | `strength`, `category` | Violations by type |
| `norm_tracker_norms_active` | Gauge | — | Active norm count |
| `norm_tracker_cultural_adaptations_total` | Counter | — | Culture switches |
| `norm_tracker_norm_evolution_events_total` | Counter | `type` | Norm evolution events |

## Testing Strategy

| # | Test Case | Assertion |
|---|-----------|-----------|
| 1 | Compliant action against prescriptive norm | No violations returned |
| 2 | Proscriptive norm violation detected | `severity > 0` |
| 3 | Exception handling | Norm with valid exception returns no violation |
| 4 | Cultural adaptation | Profile switch changes applicable norms |
| 5 | Norm acquisition | New norm is retrievable |
| 6 | Strength ordering | taboo > mores > folkway |
| 7 | Domain filtering | Only domain-relevant norms checked |
| 8 | Norm evolution — weakening | Declining compliance triggers event |
| 9 | Concurrent compliance checks | Thread-safe under asyncio |
| 10 | Empty norm set | No violations returned |
| 11 | Serialization round-trip | SocialNorm survives JSON |

## References

1. **Bicchieri, C.** — *The Grammar of Society* (conditional preferences)
2. **Hofstede, G.** — *Culture's Consequences* (cultural dimensions)
3. **Cialdini, R. & Trost, M.** — *Social Influence* (descriptive vs. injunctive norms)
4. **Brennan, G. et al.** — *Explaining Norms* (norm emergence)
5. **Haidt, J.** — *The Righteous Mind* (moral foundations across cultures)
6. **Gabriel, I.** — *AI, Values, and Alignment* (cultural sensitivity)

---

*Phase 31.3 of the ASI-Build cognitive architecture. See [Phase 31 Planning](https://github.com/web3guru888/asi-build/discussions/658) for the full roadmap.*
