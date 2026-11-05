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
