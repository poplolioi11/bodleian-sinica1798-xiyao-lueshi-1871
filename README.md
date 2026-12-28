# 西藥略釋 · Xi yao lue shi（1871）

一百多年前，醫書怎麼寫「咖啡」？

> 架　啡  
> Coffee.

[看原頁，頁 186–187](https://iiif.bodleian.ox.ac.uk/iiif/image/018c34b6-606e-42e8-8bcf-f9103f7b27e7/full/3000,/0/default.jpg) · [對照轉錄稿](https://github.com/poplolioi11/bodleian-sinica1798-xiyao-lueshi-1871/blob/a3db20b42a317cb55e42132d7aa31a1bfb892367/book.txt#L8091-L8095) · [English](README.en.md)

我想讓讀者查到一個藥名時，也能回到書裡看它原來的寫法。上面兩行出自中英藥名表，位置是 `f095-L-u017` 和 `u018`。這份 AI 輔助轉錄只核對了部分內容，存疑的字另有標記。

The bilingual table pairs 架啡 with *Coffee*. Compare the scan with the provisional transcription, or read the [English edition notes](README.en.md).

## 版本與底本

西藥略釋(1871;Bodleian Sinica 1798) / Xi yao lue shi [Brief explanation of Western medicines]: Transcription dataset

《西藥略釋》（Xi yao lue shi）是嘉約翰（John Glasgow Kerr）編寫、1871年由羊城博濟醫局刊行的西藥學漢文著作；本底本為牛津 Bodleian Libraries 館藏 Sinica 1798。全書含中英文序、藥物條目及中英藥名對照表，可供晚清醫學翻譯、藥名形成、傳教醫療與印刷史研究。本資料集依104幅影像的197個宣告範圍物理面，提供可對照來源的 TXT、JSON、TEI XML、疑讀與版面部件。文字為 AI 暫定轉錄；本版僅對列明提問及表格子集回圖修訂，未經人類全文雙校或專家審定。

Xi yao lue shi [Brief explanation of Western medicines] is an 1871 Chinese materia medica by John Glasgow Kerr (嘉約翰), published by the Canton Hospital (博濟醫局) in Canton. The Bodleian Libraries witness, Sinica 1798, includes Chinese and English prefaces, medicine entries and bilingual name tables, supporting research on late-Qing medical translation, pharmaceutical terminology, medical missions and print culture. The dataset provides source-linked TXT, JSON, TEI XML, uncertainties and layout parts for 197 declared physical faces across 104 images. This is a provisional AI transcription; version 0.2.1 revises only the listed reader questions and table subset. Full human double collation and expert review have not been performed.

v0.2.1 固定發布製備包；2026-11-12。整理：曲宸宇／Chu, Chen-Yu（[ORCID](https://orcid.org/0009-0003-9738-6914)；帳號 poplolioi11）。本版 DOI：[10.5281/zenodo.24157446](https://doi.org/10.5281/zenodo.24157446)。製備時 DOI 尚在預留階段。[Zenodo 正式紀錄](https://zenodo.org/records/24157446)現已列出 v0.2.1。

[TXT](book.txt) · [JSON](book.json) · [TEI XML](book.tei.xml) · [來源](source-pages.json) · [疑讀](uncertainties.json) · [方法](METHODS.md) · [品質](QUALITY.md) · [權利](RIGHTS.md) · [引用](CITATION.cff)

## 本版範圍與資料量

本版在 102 個單元中做了 112 處局部替換。核心5組提問、f093–f100的8幅影像（16個物理面）中96個字形代號，以及同表18個相鄰字的覆核範圍分開記錄；96處中62處採用有據字碼、34處保留原代號。另3個「石旁加弟」字形未採確切碼位，以新代號保存原字形。候選已在回圖前曝光，屬局部非盲覆核，本輪未新增全文獨立二校。詳[逐項訂正](TARGETED-CORRECTIONS.json)及[訂正說明](CORRECTIONS.md)。

本版有 3,240 個穩定單元、59,178 個 Unicode 碼點（含字形代號）、437筆現行疑讀記錄及435個現行參照錨點。這些不是原刻漢字數或準確率。前版946筆區域疑義與544個初始代號位置以歷史記錄保留，不能當作本版現行疑讀總數。小字附碼的位置保留；source-parts是同來源印字的平行部件表示，不可接成額外原文。

## 來源、權利與版本

[官方原件](https://digital.bodleian.ox.ac.uk/objects/e170f96f-116e-4d20-84f9-33d9eb0e7325/) · [IIIF](https://iiif.bodleian.ox.ac.uk/iiif/manifest/e170f96f-116e-4d20-84f9-33d9eb0e7325.json) · [固定館目](https://github.com/bodleian/east-asian-mss/blob/c177d5a6db8585168b744d38a6bff02186d1968f/collections/chinese/Sinica%201798.xml)

[前版 v0.2.0](https://doi.org/10.5281/zenodo.23980206) · [初錄版 v0.1.0](https://doi.org/10.5281/zenodo.23973593) · [所有版本](https://doi.org/10.5281/zenodo.23973592) · [醫學史社群](https://zenodo.org/communities/late-qing-medical-history/)。這些是既有版本／系列連結，不是本次新版本 DOI。

歷史原文不新增排他權利；CC BY 4.0僅適用具著作權的自有說明與編排。館方影像另依其條款，本包不含掃描或裁片；詳RIGHTS.md／LICENSE.md。

METADATA-PROPOSAL.json保留前版中介資料提案／製備快照；COLLATION.md保存前版AI比對階段記錄。本版逐項清單見TARGETED-CORRECTIONS.json，現行題名、版號與引用以本版CITATION.cff、README及正式平台紀錄為準。

VALIDATION.json記錄封裝時的工程檢查，不能代替即時上架狀態或文字準確率量測。

本包的局部標記與前版區域性疑義屬不同層次，同一處可能跨版本重複記錄；前版疑義並未全數解決，數量不可直接相加，亦不可用差值代表訂正數或準確率。
