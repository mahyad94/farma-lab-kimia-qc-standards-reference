# Pharmaceutical QC Procurement & Documentation Standard (2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25680423.svg)](https://doi.org/10.5281/zenodo.25680423)

**Open-Access Technical Reference for Analytical & Pharmaceutical Laboratories**  
**Author & Technical Reviewer:** [Mahyad Rouyintan](https://www.linkedin.com/in/mahyad-rouyintan) — Founder & Scientific Procurement Lead, [Farma Lab Kimia (Pishgaman Shimi Azma Darou Co.)](https://farmalabkimia.com/about#editorial-team)  
**Canonical Web Portal:** [https://farmalabkimia.com](https://farmalabkimia.com) · **Zenodo DOI:** [`10.5281/zenodo.25680423`](https://doi.org/10.5281/zenodo.25680423) ([Record](https://zenodo.org/records/25680423)) · **License:** CC BY 4.0 · **Release:** `v1.0.0` (December 2026)

---

## Overview (English)

Pharmaceutical Quality Control (QC), Quality Assurance (QA), `ISO/IEC 17025` accredited laboratories, and university analytical research centers regularly face batch-release delays and false Out-of-Specification (`OOS`) findings caused not by instrument failure, but by **unverified lot documentation, repackaged reagents, expired USP Previous Lots, or missing audit certificates**.

This open-access repository provides:
1. **A practical GMP / `ISO/IEC 17025` documentation matrix** clarifying **COA**, **SDS**, and **Official Manufacturer COO (Certificate of Origin)**.
2. **A verified CSV reference dataset** ([`data/verified-pharma-qc-chemicals-2026.csv`](data/verified-pharma-qc-chemicals-2026.csv)) of 30 high-demand analytical solvents, USP primary reference standards, Karl Fischer reagents, microbiology media, and aseptic process components with exact manufacturer catalog codes (`SKU`) and `CAS` numbers.
3. **A downloadable print-ready A4 Technical Guide PDF** ([`docs/Farma-Lab-Kimia-QC-COA-SDS-COO-Verification-Guide-2026.pdf`](docs/Farma-Lab-Kimia-QC-COA-SDS-COO-Verification-Guide-2026.pdf)) prepared for Zenodo DOI archiving and laboratory SOP training.

---

## 1. Documentation Audit Matrix: COA vs. SDS vs. Official Manufacturer COO

| Document | Primary Role in QC / GMP Audits | Online Verification Method | Standard Commercial Practice |
| :--- | :--- | :--- | :--- |
| **COA (Certificate of Analysis)** | Confirms lot-specific assay, purity, water content, UV absorbance, and trace-metal limits against manufacturer specification. | Base Catalog Number + Lot/Batch ID lookup on official manufacturer portal (`Merck`, `Sigma-Aldrich`, `Thermo Fisher`, `USP`). | Included **free of charge** as standard with every factory-sealed unit. |
| **SDS (Safety Data Sheet — GHS)** | Mandatory 16-section hazard, PPE, storage temperature (`≥ 0 °C`), incompatibility, and transport compliance sheet. | Official manufacturer SDS library matching exact catalog SKU & region. | Included **free of charge** as standard. |
| **Official COO (Certificate of Origin)** | Certifies country of manufacture/origin for pharmaceutical CTD/regulatory dossiers, GMP audits, and formal institutional tenders. | Official manufacturer / Chamber of Commerce legalized document tied to commercial invoice & batch. | **Optional upon pre-order request**; official manufacturer/chamber issuance fee is transparently itemized on the proforma invoice (never misrepresented as "free"). |

> Full bilingual guide: [Certificate of Origin (COO) vs. COA & SDS — Pharma Procurement Audit Guide](https://farmalabkimia.com/articles?slug=certificate-of-origin-coo-vs-coa-pharma-procurement-guide)

---

## 2. Analytical Grade & Direct-from-Manufacturer Verification Checklist

Before accepting laboratory chemicals into QC quarantine, technical officers should verify five non-negotiable checkpoints:

1. **Zero Intermediary Degradation:** Direct procurement from global manufacturers eliminates secondary broker warehouses, preserving fresh production/expiry dates and factory seals.
2. **Exact Catalog SKU + CAS Match:** Distinguish chromatographic grades (`Merck LiChrosolv® Hypergrade LC-MS 1.00029` vs `Gradient HPLC 1.00030` vs `Thermo Fisher Optima™ LC/MS A955-4`) to prevent baseline drift and ion suppression.
3. **USP Current-Lot Check (`USP <11>`):** Confirm the lot is still a valid Current Lot (or within its Valid Use Date / `VUD`) before running compendial potency or dissolution assays.
4. **Karl Fischer & Titration Traceability (`USP <921>` / `USP <541>`):** Store one-component volumetric reagents (`Merck Aquastar® CombiTitrant 5`, `1.88005`) sealed against atmospheric moisture and verify titer against `Certipur®` NIST-traceable standards (`1.02400`).
5. **Storage Discipline (`≥ 0 °C`):** Verify ambient (`15–25 °C`) or refrigerated (`2–8 °C`) storage compliance from manufacturer dispatch to laboratory receipt.

---

## 3. Sample Verified Flagship SKUs (Full 30-SKU Dataset in `data/`)

| Brand | Catalog SKU | Verified Product Reference | CAS |
| :--- | :--- | :--- | :--- |
| Gibco | `228830` | [Gibco™ Difco™ Casamino Acids, Vitamin Assay (228830 · 500 g)](https://farmalabkimia.com/product?id=flk-gibco-228830) | `65072-00-6` |
| Gibco | `A1287301` | [Gibco™ Water for Injection (WFI) for Cell Culture (A1287301 · 500 mL)](https://farmalabkimia.com/product?id=flk-gibco-a1287301) | `7732-18-5` |
| Merck | `1.00029` | [Acetonitrile hypergrade for LC-MS LiChrosolv®](https://farmalabkimia.com/product?id=flk-merck-100029) | `75-05-8` |
| Merck | `1.00030` | [Acetonitrile gradient grade for liquid chromatography LiChrosolv® Reag. Ph Eur](https://farmalabkimia.com/product?id=flk-merck-100030) | `75-05-8` |
| Merck | `1.00063` | [Acetic acid (glacial) 100% anhydrous for analysis EMSURE® ACS, ISO, Reag. Ph Eur](https://farmalabkimia.com/product?id=flk-merck-100063) | `64-19-7` |
| Merck | `1.00983` | [Ethanol absolute for analysis EMSURE® ACS, ISO, Reag. Ph Eur](https://farmalabkimia.com/product?id=flk-merck-100983) | `64-17-5` |
| Merck | `1.02400` | [Potassium hydrogen phthalate (KHP) volumetric standard, secondary reference material for alkalimetry, Certipur®](https://farmalabkimia.com/product?id=flk-merck-102400) | `877-24-7` |
| Merck | `1.06007` | [Methanol gradient grade for liquid chromatography LiChrosolv® Reag. Ph Eur](https://farmalabkimia.com/product?id=flk-merck-106007) | `67-56-1` |
| Merck | `1.09385` | [Silica gel 60 (0.040–0.063 mm) for column chromatography (230–400 mesh ASTM)](https://farmalabkimia.com/product?id=flk-merck-109385) | `7631-86-9` |
| Merck | `1.88005` | [CombiTitrant 5 one-component reagent for volumetric Karl Fischer titration Aquastar®](https://farmalabkimia.com/product?id=flk-merck-188005) | `—` |
| SED | `KMA 395` | [SED KMA Type 395 Pneumatic Aseptic Diaphragm Valve (DN 15–50, Thermoplastic Piston Actuator), SAMSON Group](https://farmalabkimia.com/product?id=flk-sed-kma-395) | `—` |
| Sigma-Aldrich | `205699` | [Palladium on carbon, 10 wt. % loading](https://farmalabkimia.com/product?id=pyramid-aldrich-205699) | `7440-05-3` |
| Sigma-Aldrich | `77161-100G` | [Pepsin from porcine gastric mucosa, tested according to Ph. Eur. (77161-100G), Sigma-Aldrich](https://farmalabkimia.com/product?id=flk-sigma-77161-100g) | `9001-75-6` |
| Sigma-Aldrich | `D2650` | [Dimethyl sulfoxide, Hybri-Max™, sterile-filtered](https://farmalabkimia.com/product?id=pyramid-sigma-d2650) | `67-68-5` |
| Sigma-Aldrich | `P4417` | [Phosphate buffered saline (PBS), tablet (1 tablet / 200 mL, pH 7.4 at 25 °C)](https://farmalabkimia.com/product?id=flk-sigma-p4417) | `—` |

Browse the full 396+ verified catalog by manufacturer hub:
- [Merck KGaA (LiChrosolv®, EMSURE®, Suprapur®, Certipur®, Aquastar®)](https://farmalabkimia.com/catalog?brand=Merck)
- [Sigma-Aldrich (Reagents, Biochemicals, Catalysts, BioReagents)](https://farmalabkimia.com/catalog?brand=Sigma-Aldrich)
- [Thermo Fisher Scientific (Optima™ LC/MS, TraceMetal™, Fisher BioReagents, Oxoid™)](https://farmalabkimia.com/catalog?brand=Thermo%20Fisher)
- [Supelco (HPLC Columns, Spectroquant®, MQuant®, Analytical Standards)](https://farmalabkimia.com/catalog?brand=Supelco)
- [Millipore (Sterile Filtration, Ultrapure Water, Filter Integrity Testing)](https://farmalabkimia.com/catalog?brand=Millipore)
- [USP Reference Standards (Primary Compendial Current-Lot Standards)](https://farmalabkimia.com/catalog?brand=USP)
- [Gibco™ (Cell Culture Media, Buffers, WFI, Difco™)](https://farmalabkimia.com/catalog?brand=Gibco)
- [SED Flow Control / SAMSON Group (ASME BPE Aseptic Diaphragm Valves)](https://farmalabkimia.com/catalog?brand=SED)

---

## 4. Technical Pillar Articles (Persian `fa-IR`)

- [استانداردهای مرجع دارویی (USP، BP، ISO 17034 CRM)](https://farmalabkimia.com/articles?slug=pharmaceutical-reference-standards-usp-crm-iso17034-guide)
- [تفاوت فنی گواهی مبدأ رسمی (COO)، برگه آنالیز (COA) و برگه ایمنی (SDS)](https://farmalabkimia.com/articles?slug=certificate-of-origin-coo-vs-coa-pharma-procurement-guide)
- [راهنمای انتخاب حلال‌های LC-MS/MS و جلوگیری از Ion Suppression (سری Optima™)](https://farmalabkimia.com/articles?slug=lc-ms-ms-mobile-phase-ion-suppression-optima-solvents-guide)
- [اسیدهای TraceMetal™ برای آنالیز ناخالصی‌های عنصری ICH Q3D و ICP-MS](https://farmalabkimia.com/articles?slug=thermo-fisher-tracemetal-acids-icp-ms-elemental-impurities-guide)
- [تیتراسیون کارل فیشر (USP <921>) و انتخاب معرف‌های Aquastar®](https://farmalabkimia.com/articles?slug=karl-fischer-titration-water-determination-guide)
- [اخبار رسمی فارماکوپه و صنعت دارو (Merck، Thermo Fisher و USP-NF)](https://farmalabkimia.com/news)

---

## خلاصه فارسی (`fa-IR`)

این مخزن مرجع آزاد علمی توسط **[فارما لب کیمیا (شرکت پیشگامان شیمی آزما دارو)](https://farmalabkimia.com)** برای مدیران کنترل کیفیت (`QC`)، تضمین کیفیت (`QA`)، آزمایشگاه‌های همکار `ISO/IEC 17025` و مراکز پژوهشی ایران تهیه شده است. فایل راهنمای PDF و جدول داده‌های راستی‌آزمایی‌شده (`CAS` / `SKU`) شامل چک‌لیست تطبیق **COA**، **SDS**، شرایط درخواست **گواهی مبدأ رسمی سازنده (COO)** (پیش از ثبت سفارش و با درج شفاف هزینه رسمی صدور در پیش‌فاکتور)، استعلام `Current Lot` فارماکوپه `USP` و انتخاب گریدهای `HPLC / LC-MS` است.

- **وب‌سایت رسمی:** [https://farmalabkimia.com](https://farmalabkimia.com)
- **درباره تیم فنی و استاندارد راستی‌آزمایی:** [https://farmalabkimia.com/about#editorial-team](https://farmalabkimia.com/about#editorial-team)
- **ثبت استعلام فنی و پیش‌فاکتور ۲۴ ساعته:** [https://farmalabkimia.com/contact](https://farmalabkimia.com/contact)
- **لینکدین رسمی:** [Farma Lab Kimia](https://www.linkedin.com/company/farmalabkimia) · [Mahyad Rouyintan](https://www.linkedin.com/in/mahyad-rouyintan)
- **یوتیوب و آپارات:** [@farmalabkimia (YouTube)](https://www.youtube.com/@farmalabkimia) · [Aparat](https://www.aparat.com/farmalabkimia)
