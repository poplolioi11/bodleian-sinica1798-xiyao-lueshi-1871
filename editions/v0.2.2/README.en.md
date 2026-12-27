# 西藥略釋(1871;Bodleian Sinica 1798) / Xi yao lue shi [Brief explanation of Western medicines]: Transcription dataset

**v0.2.2** · [GitHub](https://github.com/poplolioi11/bodleian-sinica1798-xiyao-lueshi-1871/releases/tag/v0.2.2) · [前版 v0.2.1](https://doi.org/10.5281/zenodo.24157446) · [系列 DOI](https://doi.org/10.5281/zenodo.23973592) · [定點校記](ERRATA.md) · [逐項資料](errata.json)

曲宸宇（Chu, Chen-Yu，GitHub 帳號 poplolioi11）整理。本版由 AI 在已知舊讀與候選字的情況下，對照底本原圖覆核 5 處，改錄 3 字。前版校記保留當時的判讀。本輪未重校全書，未經真人或專家審定。

This targeted AI review examined 5 positions with prior proposals visible and revised 3 readings. The scope of transcription is unchanged. Earlier logs document their own editions. Human and expert verification remain outstanding.

本版於第 17、41 幅比對五個字位，改錄三字，另有一處保留及一處待判。詳見[定點校記](ERRATA.md)。TEI 疑讀註記改依本版主檔及疑讀表重建，移出 62 筆舊註記並補入 5 筆現行註記，未變更 437 筆疑讀表內容。

The five reviewed positions and three changes appear in [the errata](ERRATA.md). TEI notes now match all 437 current uncertainty records. This corrects a format discrepancy in the prior edition. No additional readings were inferred from those notes.

Xi yao lue shi [Brief explanation of Western medicines] is an 1871 Chinese materia medica by John Glasgow Kerr (嘉約翰), published by the Canton Hospital (博濟醫局) in Canton. The Bodleian Libraries witness, Sinica 1798, includes Chinese and English prefaces, medicine entries and bilingual name tables, supporting research on late-Qing medical translation, pharmaceutical terminology, medical missions and print culture. The dataset provides source-linked TXT, JSON, TEI XML, uncertainties and layout parts for 197 declared physical faces across 104 images. This is a provisional AI transcription; version 0.2.2 revises three readings in images 17 and 41. Full human double collation and expert review have not been performed.


Version 0.2.1 applied 112 local replacements in102 units. The five core question groups,96 reference tokens across f093–f100 (eight images,16 physical faces), and18 companion characters in the same table are recorded separately. Of those96 token occurrences,62 have source-supported encodings and34 retain their stable IDs. Three source glyphs with stone+弟 components retain new reference IDs because no exact encoding was adopted. This is targeted nonblind review, not a newly completed independent full-book collation.

The current transcription has3240 stable units,59178 Unicode codepoints including reference tokens,437 current uncertainty records and435 current reference anchors. These are not counts of original Chinese characters or accuracy measures. The previous946 regional doubts and544 initial anchor positions are historical records, distinct from current counts. Small attached numerals retain their placement; source-parts are parallel representations of the same marks and must not be concatenated as extra prose.

[TXT](book.txt) · [JSON](book.json) · [TEI XML](book.tei.xml) · [來源](source-pages.json) · [疑讀](uncertainties.json) · [方法](METHODS.md) · [品質](QUALITY.md) · [權利](RIGHTS.md) · [引用](CITATION.cff)

[官方原件](https://digital.bodleian.ox.ac.uk/objects/e170f96f-116e-4d20-84f9-33d9eb0e7325/) · [IIIF](https://iiif.bodleian.ox.ac.uk/iiif/manifest/e170f96f-116e-4d20-84f9-33d9eb0e7325.json) · [固定館目](https://github.com/bodleian/east-asian-mss/blob/c177d5a6db8585168b744d38a6bff02186d1968f/collections/chinese/Sinica%201798.xml)

[Earlier v0.2.0](https://doi.org/10.5281/zenodo.23980206) · [Initial v0.1.0](https://doi.org/10.5281/zenodo.23973593) · [Version series](https://doi.org/10.5281/zenodo.23973592). These identify existing versions or the series, not this new revision.

Historical text, original editorial material and source-image terms remain separate; source scans and crops are excluded. METADATA-PROPOSAL.json is a previous-version metadata/preparation snapshot; COLLATION.md records the earlier comparison stage. Use the current CITATION.cff, README and platform records for this version. VALIDATION.json is a package-preparation check, not a live publication attestation or accuracy measurement.

Local markers and the earlier uncertainties recorded by region describe different layers; the same passage may recur across versions. The earlier uncertainties are not all resolved. Counts must not be added, and their difference does not measure corrections or accuracy.
