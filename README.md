# 🧬 ACMG in 13 Questions

> **40,000 variants, now what?**
> A plain-English guide to the 13 evidence attributes behind ACMG/AMP variant classification: what you are *actually* supposed to look at in your exome variants, and what nobody explains clearly.

![Topic](https://img.shields.io/badge/topic-variant%20interpretation-blue)
![Guideline](https://img.shields.io/badge/guideline-ACMG%2FAMP%202015-green)
![Type](https://img.shields.io/badge/type-cheat%20sheet-orange)
![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen)

---

## 📖 Why this repo exists

You ran the pipeline (FASTQ → BAM → VCF → annotation). You now have tens of thousands of variants, and the real question begins: **which of them matter?**

The ACMG/AMP 2015 guidelines answer this with 28 criteria, which is overwhelming at first. In practice, those criteria group into **13 evidence attributes**. Each attribute asks one question about your variant and can push it toward *pathogenic* (🔴) or *benign* (🟢).

This guide explains each one in simple language.

---

## 🗺️ The big picture

```
 ╔══════════════════════════════════════════════════════════════╗
 ║          EXOME VARIANT  ➜  13 QUESTIONS  ➜  VERDICT          ║
 ╚══════════════════════════════════════════════════════════════╝

   40,000 variants
        │
        ▼
   ┌─────────────┐     ┌──────────────────────────────────┐
   │ 🧪 VCF/VEP  │────▶│  1. Is it RARE?        (PM2/BA1) │
   └─────────────┘     │  2. Does it BREAK it?  (PVS1)    │
                       │  3. Predicted harmful? (PP3/BP4) │
                       │  4. Known before?      (PS1/PM5) │
                       │  5. Lab-proven?        (PS3/BS3) │
                       │  6. Runs in family?    (PP1/BS4) │
                       │  7. De novo?           (PS2/PM6) │
                       │  ... and 6 more below            │
                       └───────────────┬──────────────────┘
                                       ▼
   ☠️ Pathogenic ▸ ⚠️ Likely Path ▸ ❓ VUS ▸ ✅ Likely Benign ▸ 😌 Benign
```

### Evidence strength levels

| Code prefix | Meaning | Direction | Weight |
|:-----------:|---------|:---------:|:------:|
| **PVS** | Pathogenic Very Strong | 🔴 | ██████ |
| **PS** | Pathogenic Strong | 🔴 | █████ |
| **PM** | Pathogenic Moderate | 🔴 | ███ |
| **PP** | Pathogenic Supporting | 🔴 | █ |
| **BA** | Benign Stand-alone | 🟢 | ██████ |
| **BS** | Benign Strong | 🟢 | █████ |
| **BP** | Benign Supporting | 🟢 | █ |

---

## 📋 Quick reference table

| # | Attribute | 🔴 Pathogenic | 🟢 Benign |
|---|-----------|:-------------:|:---------:|
| 1 | Computational data | PP3 | BP4 |
| 2 | Population data | PM2 | BA1 |
| 3 | Truncating variant | PVS1 | n/a |
| 4 | Missense variant | PP2 | BP1 |
| 5 | Similar missense variant | PS1 / PM5 | n/a |
| 6 | Domain | PM1 | n/a |
| 7 | In-frame / repeat variant | PM4 | BP3 |
| 8 | Variant database | PP5 | BP6 |
| 9 | Functional study | PS3 | BS3 |
| 10 | Segregation | PP1 | BS4 |
| 11 | Association study | PS4 | n/a |
| 12 | Compound heterozygous | PM3 | BP2 |
| 13 | De novo | PS2 / PM6 | n/a |

---

## 🔍 The 13 attributes explained

### 1️⃣ Computational data: PP3 vs BP4
**Question: Do prediction tools say it is damaging?**

- **PP3** → multiple in-silico tools agree the variant is damaging (protein function, conservation, or splicing impact).
- **BP4** → multiple tools agree there is no impact.
- **Tools to use:** REVEL, CADD, MetaLR, SpliceAI, PhyloP, GERP.
- ⚠️ This is **supporting evidence only**. Never classify a variant using prediction tools alone.

### 2️⃣ Population data: PM2 vs BA1
**Question: How common is this variant in healthy people?**

- **PM2** → absent or extremely rare in population databases (gnomAD, etc.).
- **BA1** → allele frequency **above 5%**. This is stand-alone evidence for **Benign**.
- 💡 Apply this filter first. It removes most of your variant list.

### 3️⃣ Truncating variant: PVS1
**Question: Does the variant break the gene completely?**

- **PVS1** → a null variant (nonsense, frameshift, canonical ±1/2 splice site, initiation codon loss, single or multi-exon deletion) in a gene where **loss of function is a known disease mechanism**.
- ⚠️ Check before applying:
  - Is LoF really the disease mechanism for this gene?
  - Is the variant in the **last exon** or the last ~50 bp of the penultimate exon? (It may escape nonsense-mediated decay.)
  - Is the transcript clinically relevant?
  - Is there an alternate start codon or rescue?
- There is no benign counterpart.

### 4️⃣ Missense variant: PP2 vs BP1
**Question: Is this gene sensitive to missense changes?**

- **PP2** → missense in a gene with a **low rate of benign missense variation**, where missense changes are a common disease mechanism.
- **BP1** → missense in a gene where **only truncating variants** are known to cause disease.

### 5️⃣ Similar missense variant: PS1 vs PM5
**Question: Has this amino-acid change (or this position) been seen before?**

- **PS1** → the **same amino-acid change** as a previously established pathogenic variant, even if the nucleotide change differs.
- **PM5** → a **different missense change at the same residue** as a known pathogenic missense variant.
- No benign counterpart.

### 6️⃣ Domain: PM1
**Question: Is it in a critical region?**

- **PM1** → located in a **mutational hotspot** or a well-established functional domain (e.g. an active site) with **no benign variation** in that region.

### 7️⃣ In-frame / repeat variant: PM4 vs BP3
**Question: Does it change protein length, and where?**

- **PM4** → in-frame deletion/insertion in a **non-repeat region**, or a **stop-loss** variant, that changes protein length.
- **BP3** → in-frame deletion/insertion in a **repetitive region** with no known function.

### 8️⃣ Variant database: PP5 vs BP6
**Question: What do reputable sources say?**

- **PP5** → a reputable source reports the variant as pathogenic, but the underlying evidence is not available to you.
- **BP6** → a reputable source reports it as benign, but the evidence is not available to you.
- **Sources:** ClinVar, LOVD, HGMD, expert-panel curations.
- ⚠️ **PP5 and BP6 are being phased out.** ClinGen advises against using them as standalone criteria, since they only repeat other labs' conclusions. Look at the underlying evidence instead, and avoid double-counting with PS1/PM5.

### 9️⃣ Functional study: PS3 vs BS3
**Question: Has it been tested in the lab?**

- **PS3** → well-established functional studies (in vitro or in vivo) show a **damaging effect**.
- **BS3** → well-established functional studies show **no damaging effect**.
- The assay must be validated and relevant to the disease mechanism.

### 🔟 Segregation: PP1 vs BS4
**Question: Does it follow the disease through the family?**

- **PP1** → the variant **co-segregates** with disease in multiple affected family members, in a gene known to cause the disease.
- **BS4** → **lack of segregation**: the variant is found in unaffected family members who should be affected (consider penetrance and age of onset).

### 1️⃣1️⃣ Association study: PS4
**Question: Is it enriched in patients?**

- **PS4** → the variant's prevalence is **significantly increased in affected individuals** compared with controls (case-control statistics, odds ratio, confidence interval).
- No benign counterpart.

### 1️⃣2️⃣ Compound heterozygous: PM3 vs BP2
**Question: What is it paired with on the other allele?**

- **PM3** → for **recessive disorders**, detected in *trans* with a known pathogenic variant. Phasing is needed.
- **BP2** → observed in *trans* with a pathogenic variant for a fully penetrant dominant disorder, or in *cis* with a pathogenic variant in any inheritance pattern.

### 1️⃣3️⃣ De novo: PS2 vs PM6
**Question: Did it arise new in the patient?**

- **PS2** → **de novo, with confirmed maternity and paternity**, in a patient with the disease and no family history.
- **PM6** → **assumed de novo**, but parentage is not confirmed.
- No benign counterpart.

---

## ⚖️ How the evidence is combined

Each triggered criterion is counted by strength. The combination decides the final class.

| Classification | Rules (summary) |
|----------------|-----------------|
| ☠️ **Pathogenic** | 1 Very Strong + (≥1 Strong, or ≥2 Moderate, or 1 Moderate + 1 Supporting, or ≥2 Supporting) · **or** ≥2 Strong · **or** 1 Strong + (≥3 Moderate, or 2 Moderate + ≥2 Supporting, or 1 Moderate + ≥4 Supporting) |
| ⚠️ **Likely Pathogenic** | 1 Very Strong + 1 Moderate · **or** 1 Strong + 1–2 Moderate · **or** 1 Strong + ≥2 Supporting · **or** ≥3 Moderate · **or** 2 Moderate + ≥2 Supporting · **or** 1 Moderate + ≥4 Supporting |
| 😌 **Benign** | 1 Stand-alone (BA1) · **or** ≥2 Strong benign |
| ✅ **Likely Benign** | 1 Strong benign + 1 Supporting benign · **or** ≥2 Supporting benign |
| ❓ **VUS** | Criteria not met, **or** pathogenic and benign evidence conflict |

---

## 🎯 Practical tips nobody mentions

1. **Filter by population frequency first.** BA1 removes most of your list immediately.
2. **PVS1 is not automatic.** Check the gene's disease mechanism, the exon position, and the transcript.
3. **Do not double-count.** PS1, PM5, and PP5 often rely on the same ClinVar evidence.
4. **Computational tools are supporting evidence only.** PP3/BP4 should never decide a call alone.
5. **Strength can be adjusted.** ClinGen SVI recommendations allow upgrading or downgrading a criterion based on the evidence.
6. **Hunt for the strong evidence.** Functional data, segregation, and de novo status carry the most weight, so always ask whether they exist.
7. **Match the inheritance model.** PM3, BP2, and PP1 only make sense when you know the expected inheritance pattern.
8. **Re-classify over time.** Databases and literature change. A VUS today may be Likely Pathogenic next year.

---

## 🧠 TL;DR

> **Rare? Broken? Predicted bad? Seen before? Proven in the lab? Follows the family? Arose new? Enriched in patients?**
>
> Answer the 13 attributes, then combine the evidence using the ACMG/AMP rules. That is variant classification.

---

## 🧰 Useful resources

| Resource | Use |
|----------|-----|
| [gnomAD](https://gnomad.broadinstitute.org/) | Population allele frequencies |
| [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/) | Submitted variant classifications |
| [Ensembl VEP](https://www.ensembl.org/vep) | Variant annotation |
| [ClinGen](https://clinicalgenome.org/) | Gene-disease validity, SVI recommendations |
| [VarSome](https://varsome.com/) | Automated ACMG classification support |
| [InterVar](https://wintervar.wglab.org/) | Semi-automated ACMG interpretation |

---

## 📚 Reference

Richards S, et al. **Standards and guidelines for the interpretation of sequence variants: a joint consensus recommendation of the American College of Medical Genetics and Genomics and the Association for Molecular Pathology.** *Genetics in Medicine*, 2015;17(5):405-424.

---

## ⚠️ Disclaimer

This repository is for **educational purposes only**. It is a simplified summary of the ACMG/AMP guidelines and is **not** a substitute for the original guidelines, expert review, or clinical judgment. Clinical variant classification should be performed and reviewed by qualified professionals.

---

## 🤝 Contributing

Found an error or want to add something (examples, flowcharts, a Python tally script)? Open an issue or submit a pull request.

## ⭐ Support

If this helped you, **star the repo** and share it with a fellow bioinformatician!

`#exome` `#bioinformatics` `#ACMG` `#variant-interpretation` `#genomics` `#clinical-genetics`
