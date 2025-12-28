# ALS Longitude Prize Application

**Application for**: Longitude Prize on ALS  
**Deadline**: December 3, 2025 at 15:00 GMT  
**Status**: Application Materials  
**Organization**: CrisPRO.ai

---

## 📋 Overview

This repository contains the complete application materials for the Longitude Prize on ALS, proposing a multi-modal foundation model approach to ALS drug target discovery.

---

## 📄 Application Documents

### Main Application
- **`ALS_LONGITUDE_PRIZE_APPLICATION.md`** - Complete application (28,206 words)
  - Project Title: "Multi-Modal Foundation Models for ALS Drug Target Discovery"
  - Project Summary (100 words)
  - Criterion 1: Innovative Computational Methods (30%)
  - Criterion 2: Scientific Rigor (30%)
  - Criterion 3: Feasibility & Timeline (20%)
  - Criterion 4: Impact & Scalability (20%)

### Supporting Materials
- **`PLATFORM_CAPABILITIES_GROUNDING.md`** - Platform capabilities and validation
- **`ALS_APPLICATION_REFERENCES.md`** - Application references
- **`ALS_APPLICATION_REFERENCES_PDF.txt`** - PDF references (text format)

---

## 🎯 Project Summary

We propose applying our validated multi-modal AI platform—combining genomic foundation models (Evo2, 9.3T tokens), pathway aggregation, and structural validation (AlphaFold 3)—to discover novel ALS drug targets. Our approach achieved AUROC 0.976 and 100% structural validation in oncology target discovery.

**Key Approach**:
1. Score all known ALS variants using zero-shot Evo2 prediction
2. Map variants to ALS-specific pathways (proteostasis, RNA metabolism, axonal transport)
3. Identify druggable pathway nodes via Target Lock scoring
4. Validate top targets structurally

---

## 🔬 Core Innovation

### Multi-Modal Foundation Model Integration

**1. Evo2 Sequence Oracle (9.3T tokens)**
- Zero-shot variant impact prediction
- Multi-window context analysis (4096-25000 bp)
- Single-nucleotide resolution
- Validated AUROC 0.976 ± 0.035

**2. Target Lock Multi-Signal Algorithm**
```
Target_Lock = 0.35×Functionality + 0.35×Essentiality + 0.15×Chromatin + 0.15×Regulatory
```

**3. AlphaFold 3 Structural Validation**
- 100% structural pass rate in validation
- RNA-DNA acceptance criteria (pLDDT ≥50, iPTM ≥0.30)

---

## 📊 Validation Results

- **AUROC**: 0.976 ± 0.035 (1000-bootstrap CI)
- **Precision@3**: 1.000 (perfect top-3 ranking)
- **Structural Validation**: 100% pass rate (15/15 guides)
- **Effect Sizes**: Cohen's d > 2.5

---

## 🔗 Related Resources

- **CrisPRO.ai Platform**: [https://crispro.ai](https://crispro.ai)
- **Publications**: [https://github.com/crispro-ai/Publications](https://github.com/crispro-ai/Publications)
- **Longitude Prize**: [https://longitudeprize.org/](https://longitudeprize.org/)

---

## 📧 Contact

**Organization**: CrisPRO.ai  
**Email**: Fahad@CrisPRO.ai

---

## 📝 License

This application and supporting materials are provided for the Longitude Prize on ALS application process.

---

**Last Updated**: January 2025

