# v0.2.2 定點補校

本版於第 17、41 幅比對五個字位，改錄三字，另有一處保留及一處待判。詳見[定點校記](ERRATA.md)。TEI 疑讀註記改依本版主檔及疑讀表重建，移出 62 筆舊註記並補入 5 筆現行註記，未變更 437 筆疑讀表內容。

The five reviewed positions and three changes appear in [the errata](ERRATA.md). TEI notes now match all 437 current uncertainty records. This corrects a format discrepancy in the prior edition. No additional readings were inferred from those notes.

## 歷史紀錄 / Earlier editions through v0.2.1

# 底本與來源

Bodleian Libraries, Sinica 1798；https://digital.bodleian.ox.ac.uk/objects/e170f96f-116e-4d20-84f9-33d9eb0e7325/

IIIF：https://iiif.bodleian.ox.ac.uk/iiif/manifest/e170f96f-116e-4d20-84f9-33d9eb0e7325.json

官方固定書目：https://github.com/bodleian/east-asian-mss/blob/c177d5a6db8585168b744d38a6bff02186d1968f/collections/chinese/Sinica%201798.xml

題頁初錄見「同治十年新鐫」「羊城博濟醫局藏板」。書目年代1871／羊城[Canton]與此相應；後印、個別印次及掃描年月未知。104幅3000px寬來源影像與實際SHA-256列source-pages.json。197目標物理面與9排除面分開；f060-R為原框正文空白但頁邊仍有資料。另有f023同一官方影像服務實際取得3455×4000輔助影像作微記核視，不是新的物理頁；基準3000px圖與頁序未置換。

查重曾查到後來《新增西藥略釋》的可讀文字；本資料是特定1871館藏本的補充轉錄，不宣稱此前不存在電子文字或首次數位化。原文、影像與現代整理的權利分開。

## 0.2.0處理狀態

本版完成獨立來源稿與逐面AI非盲原圖裁定；疑讀及未定碼位保留，未經人類全文雙校或專家審定，詳見Methods。

同一固定底本與104幅來源影像沿用；source-only獨立稿封存後逐面比對，AI非盲原圖裁定採用有來源支持的局部修訂，並保留原0.1.0版。原946筆疑義與舊token位置另列歷史；本版現行字串位置重新建立，不把影像序補作原頁碼。本包製備於DOI封存前；現行DOI與發布狀態見儲存庫主頁／版本頁。
 Some initial-reading contexts were reused. The separately sealed source-only pass is recorded as not exposed to the initial transcription before sealing; hidden model context is unknown. Adjudicators then saw both drafts and are explicitly nonblind.


## 0.2.1 局部覆核

本版只核對本次讀者提案及 f093–f100 表中字形。逐處依可見筆畫採改、保留或留疑，不以現代藥名／英文對照替換原刻。112 個局部替換涉及102個單元；96處表中gaiji有62處採有據字碼、34處保留ID，3個石弟來源字未採確切碼位。

已知讀者候選、英文對照與同書字形提示後回圖，因此是非盲原圖覆核。CHISE IDS 僅作字形編碼參照，未作化學推理或現代式重建。實際模型、推理強度與token計數未取得，保持unknown。舊版獨立讀稿及逐面裁定狀態屬歷史紀錄，不能當成本輪全文二校。

2026-11-12 起點封存讀回附記：root 以匿名方式讀回 GitHub 與 Zenodo23980206 的前版ZIP，兩份均1495670 bytes、SHA-256 15d7f94e869e5d7069e165eb577cf74e080a65940ea3fc32c9a7456ba95713ec、MD5 cc328367addbef97a382da37bb156233；其book.json SHA-256為526f4177a3eb1a254f483bade11f5cba0bb5415ff0fb04ae71c426b522b07816。此證明起點檔案一致，不證明讀字正確。
