# Design Document: bias-lens

## Core Philosophy

**Transparency over accuracy.** We can't build an unbiased bias detector, but we can be honest about our assumptions and methods.

## Architecture Layers

### Layer 1: Pattern Flags
Statistical analysis comparing input text to baseline corpora:
- Word frequency deviations
- Sentiment distribution anomalies  
- Emotional loading patterns
- Passive vs active voice ratios

**Implementation:** Simple statistical baselines, computationally cheap.

### Layer 2: Perspective Diversity
Measures how many sides of an issue are represented:
- Keyword coverage across political spectrum
- Presence of counterarguments
- Attribution to diverse sources
- Qualifier usage ("some experts believe" vs "experts agree")

**Implementation:** Template matching + trained classifiers.

### Layer 3: Source Transparency
Evaluates claim attribution and verifiability:
- Citation count and quality
- Specific vs vague attribution
- Primary vs secondary source ratios
- Verification pathway existence

**Implementation:** Entity extraction + fact-checking database integration.

### Layer 4: Adversarial Probing
Red team approach using fine-tuned models:
- Models trained to detect specific bias types
- Adversarial examples as test cases
- Ensemble disagreement as bias signal
- Human feedback loop integration

**Implementation:** Multiple specialized classifiers voting.

## Data Sources

### Training Corpora
- Media Bias/Fact Check ratings
- AllSides bias ratings
- Reuters/AP (neutral baseline)
- Diverse political news sources

### Test Sets
- Human-labeled bias examples
- Synthetic adversarial examples
- Cross-domain generalization tests

## Output Format

```json
{
  "overall_score": 0.7,
  "confidence": 0.85,
  "layer_scores": {
    "pattern_flags": 0.6,
    "perspective_diversity": 0.8,
    "source_transparency": 0.4,
    "adversarial_probing": 0.9
  },
  "explanations": [
    "High emotional loading in paragraph 2",
    "Limited counterargument representation",
    "Few direct source citations"
  ],
  "suggestions": [
    "Add quotes from opposing viewpoints",
    "Include specific source attribution"
  ]
}
```

## Known Limitations

See `docs/biases.md` for full disclosure of system biases and assumptions.