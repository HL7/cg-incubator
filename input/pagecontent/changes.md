This page lists the changes in each version of the Clinical Genomics Incubator Implementation Guide, sorted by severity.

### Informative Ballot (version 1.0.0-ballot)

This is the initial release of this implementation guide. GenomicStudy was published in FHIR R5 (5.0.0) and MolecularDefinition in FHIR R6 ballot 3 (6.0.0-ballot3); neither is part of FHIR core from 6.0.0-ballot4 on. This IG publishes both as additional resources, based on FHIR 6.0.0-snapshot1. The changes below are relative to those core versions. Most of them were developed in Clinical Genomics work group sessions and have no Jira ticket.

#### Non-compatible Changes

* GenomicStudy and MolecularDefinition are no longer part of FHIR core but additional resources of this IG. Instances must declare their `resourceDefinition` (applied [here](StructureDefinition-GenomicStudy.html) and [here](StructureDefinition-MolecularDefinition.html))
* GenomicStudy: Replaced `analysis.regionsStudied` and `analysis.regionsCalled` with the `analysis.genomicRegion` backbone element (`type` = studied \| called \| uncalled, `locus`, `description`), which adds uncalled regions and no longer allows references to Observation (applied [here](StructureDefinition-GenomicStudy.html))
* GenomicStudy: Moved the value sets from `http://hl7.org/fhir/...` to the canonical of this IG, `http://hl7.org/fhir/uv/cg-incubator/...` (applied [here](artifacts.html))
* MolecularDefinition: Simplified `cytobandInterval.startCytoband` and `cytobandInterval.endCytoband` from backbone elements (`arm[x]`, `region[x]`, `band[x]`, `subBand[x]`) to the choice types `startCytoband[x]` and `endCytoband[x]` (applied [here](StructureDefinition-MolecularDefinition.html))
* MolecularDefinition: Made the bindings of `moleculeType`, `location.sequenceLocation.coordinateInterval.coordinateSystem.origin`, `location.sequenceLocation.strand` and `representation.focus` required (applied [here](StructureDefinition-MolecularDefinition.html))

#### Compatible, Substantive Changes

* [FHIR-57954](https://jira.hl7.org/browse/FHIR-57954): Added the GenomicStudy search parameters `based-on`, `specimen`, `input-file` and `output-file` (applied [here](SearchParameter-GenomicStudy-based-on.html), [here](SearchParameter-GenomicStudy-specimen.html), [here](SearchParameter-GenomicStudy-input-file.html) and [here](SearchParameter-GenomicStudy-output-file.html))
* GenomicStudy: Added `analysis.metrics` with `readDepth`, `sequencingCoverage` and `description` for sequencing quality metrics (applied [here](StructureDefinition-GenomicStudy.html))
* GenomicStudy: Added `analysis.genomicSourceClass` (somatic or germline origin of the analyzed specimens; extensible binding to LOINC LL378-1) (applied [here](StructureDefinition-GenomicStudy.html))
* GenomicStudy: Strengthened the bindings of `analysis.methodType` and `analysis.changeType` from example to preferred (applied [here](ValueSet-genomicstudy-methodtype.html) and [here](ValueSet-genomicstudy-changetype.html))
* MolecularDefinition: Added CodeSystems and ValueSets for the coded elements (molecule type, topology, strand, organism, representation focus and code, literal encoding, coordinate system origin and normalization method, and the nucleotide and amino acid alphabets). The Molecular Definition Data Types IG uses this terminology directly (applied [here](artifacts.html))

#### Non-substantive Changes

* MolecularDefinition: Refined short descriptions: `moleculeType` uses "polypeptide" instead of "amino acid", `genomeAssembly.accession` is "NCBI Assembly accession", `genomeAssembly.build` is "Genome assembly build", and `cytobandInterval.chromosome` is "Human chromosome identifier" (applied [here](StructureDefinition-MolecularDefinition.html))

---

### Migration from GRIG STU3 Profiles (GenomicStudy)

The HL7 Genomics Reporting Implementation Guide (GRIG) STU3 (version 3.0.0, FHIR R4-based, published 2024-12-12) included profiles for genomic study reporting that predate the introduction of the native `GenomicStudy` resource in FHIR R5. GRIG STU3 modeled genomic study and analysis using two profiles on the FHIR R4 `Procedure` resource: `genomic-study` and `genomic-study-analysis`. The version in this IG represents a continuation of that modeling effort using the native `GenomicStudy` resource.

#### Base Resource Migration

GRIG STU3 profiled the FHIR R4 `Procedure` resource as a backport to represent both the genomic study and the genomic study analysis, because the `GenomicStudy` resource did not exist in FHIR R4. This required extensive use of extensions to express concepts that are now native backbone elements.

This IG uses the native `GenomicStudy` resource (targeting FHIR 6.0.0-snapshot1 as an interim release toward FHIR R6), eliminating the need for `Procedure`-based backport profiling. All study and analysis concepts are now expressed using the resource's own element tree rather than extensions on a generic clinical action resource.

#### Study-to-Analysis Relationship

In GRIG STU3, the relationship between a study and its constituent analyses was expressed via the `genomic-study-analysis` extension (0..*) on the study-level `Procedure`, each value being a `Reference(Procedure)` pointing to a separate `genomic-study-analysis`-profiled resource. Each analysis was a full, independent `Procedure` instance with its own resource identity.

In this IG, analyses are represented as `analysis` backbone elements (0..*) within the `GenomicStudy` resource itself. This eliminates the inter-resource reference overhead for the common case and co-locates study and analysis data in a single resource instance.

#### Analysis Metrics — Extension to Native Backbone

GRIG STU3 defined a complex extension, `genomic-study-analysis-metrics`, applied to the analysis-level `Procedure` to capture sequencing quality information. The extension used named slices for each metric.

This IG promotes these metrics to a native `analysis.metrics` backbone element. The table below compares the two structures:

| Concept | GRIG STU3 (Extension Slice) | Card. | Type | Incubator (Native Element) | Card. | Type |
|---|---|---|---|---|---|---|
| Read depth | `extension[read-depth].valueQuantity` | 0..1 | SimpleQuantity | `analysis.metrics.readDepth` | 0..1 | SimpleQuantity |
| Sequencing coverage | `extension[sequencing-coverage].valueQuantity` | 0..1 | SimpleQuantity | `analysis.metrics.sequencingCoverage` | 0..1 | SimpleQuantity |
| Metrics description | `extension[metrics-description].valueString` | 0..1 | string | `analysis.metrics.description` | 0..1 | string |

Notable structural differences:
- The GRIG extension allowed multiple instances of the parent extension on the resource (cardinality `0..*`); the Incubator `analysis.metrics` element is `0..1` — metrics for a given analysis are grouped into a single backbone instance.

#### Genomic Regions — Separate Extension Slices to Unified Typed Backbone

GRIG STU3 defined a complex extension, `genomic-study-analysis-regions`, applied to the analysis-level `Procedure`. This extension used named slices to distinguish studied, called, and uncalled regions, applying the following structure:

| GRIG STU3 Extension Slice | Card. | Value Type | Binding |
|---|---|---|---|
| `extension[description].valueString` | 0..1 | string | — (freetext description of the whole regions set) |
| `extension[studied].value[x]` | 0..* | CodeableConcept \| Reference(GenomicDataFile) | HGNC VS (extensible) |
| `extension[called].value[x]` | 0..* | CodeableConcept \| Reference(GenomicDataFile) | HGNC VS (extensible) |
| `extension[uncalled].value[x]` | 0..* | CodeableConcept \| Reference(GenomicDataFile) | HGNC VS (extensible) |

This IG replaces this structure with the `analysis.genomicRegion` backbone element:

| Incubator Element | Card. | Type | Description |
|---|---|---|---|
| `analysis.genomicRegion` | 0..* | BackboneElement | One entry per region group |
| `analysis.genomicRegion.type` | 1..1 | code | `studied` \| `called` \| `uncalled` — Binding: genomicstudy-regiontype (extensible) |
| `analysis.genomicRegion.locus` | 0..* | CodeableReference(DocumentReference) | Genomic regions in this group (coded genes or BED file) |
| `analysis.genomicRegion.description` | 0..1 | string | Description scoped to this region group |

Notable structural differences:
- **Region type discrimination**: GRIG used three separate named extension slices (one per type); the Incubator uses a single repeating backbone element with a `type` code discriminator.
- **Gene code representation**: GRIG used a union type (`CodeableConcept | Reference(GenomicDataFile)`) where `GenomicDataFile` is a GRIG-specific profile on `DocumentReference`. The Incubator uses the `CodeableReference(DocumentReference)` data type, which preserves the same dual capability — inline coded concepts (e.g., HGNC gene symbols) via `CodeableReference.concept`, and BED file references via `CodeableReference.reference` — while using the standard FHIR R6 `CodeableReference` type rather than a polymorphic union, and targeting the base `DocumentReference` rather than a GRIG-specific profile.
- **Description scope**: In GRIG the `description` slice was a single string covering the entire regions extension (all region types). In the Incubator, `description` is scoped per `genomicRegion` entry, enabling separate descriptions for studied, called, and uncalled groups.

#### Genomic Source Class — Extension to Native Element

In GRIG STU3, the genomic origin of specimens was captured via the `genomic-source-class` extension (0..1; extensible binding to LOINC LL378-1) applied to the analysis-level `Procedure`.

This IG promotes this concept to a native `analysis.genomicSourceClass` element (`CodeableConcept`, 0..1; extensible binding to LOINC LL378-1). The binding value set and strength are unchanged; only the mechanism of expression (extension vs. native element) differs.

#### Subject Scope Expansion

The GRIG STU3 `genomic-study` profile restricted the `Procedure.subject` element to `Patient | Group` only. The native `GenomicStudy.subject` in this IG supports a broader set of reference targets: `Patient | Group | Device | Practitioner | Medication | Substance | BiologicallyDerivedProduct | NutritionProduct`, reflecting the resource's intended scope beyond human clinical genomics.
