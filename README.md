# ClinQMed

Clinical-Query-Guided Semantic Compression for Medication Recommendation

## Motivation

Medical pre-trained language models provide rich, high-dimensional representations
of clinical and medication text descriptions. Medication recommenders typically
compress these representations into a lower-dimensional recommendation space.
The challenge is to retain information relevant to the current patient during
compression: the same medication description can contain information with
different relevance across clinical contexts.

ClinQMed introduces patient context before dimensionality reduction. Diagnosis
and procedure queries combine longitudinal patient context with current-visit
semantics to select and aggregate contextual tokens from drug, molecule and
substructure descriptions. Shared adapters compress the selected information,
and adaptive query fusion and cross-granularity attention combine the resulting
representations. A parallel stream learns medication features from identifiers
and molecular graphs; the two streams are combined for medication prediction.

## Framework

![ClinQMed framework](assets/framework.png)
