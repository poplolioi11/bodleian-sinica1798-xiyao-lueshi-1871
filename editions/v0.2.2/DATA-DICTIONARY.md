# v0.2.2 定點補校

本版於第 17、41 幅比對五個字位，改錄三字，另有一處保留及一處待判。詳見[定點校記](ERRATA.md)。TEI 疑讀註記改依本版主檔及疑讀表重建，移出 62 筆舊註記並補入 5 筆現行註記，未變更 437 筆疑讀表內容。

The five reviewed positions and three changes appear in [the errata](ERRATA.md). TEI notes now match all 437 current uncertainty records. This corrects a format discrepancy in the prior edition. No additional readings were inferred from those notes.

## 歷史紀錄 / Earlier editions through v0.2.1

# 資料字典

主本book.json的pages依104官方影像排序，unit ID含物理面與原初錄單位；角色、右／左側、精確字串保留。methods.physical_faces列197目標面的版式；source-pages.json提供原件、IIIF、來源hash與尺寸。unit-layout.json保留表格列欄、配對ID、空格及已量測座標；未知單字座標為null。source-parts.json／txt保存小字、微記與括合等平行部件，book.json及TEI declared-methods亦完整攜帶同資料；它們不應接成額外正文。gaiji.json以物理面＋id定位穩定標記，不把token長度當原字數。uncertainties.json是正文anchor字串位置；完整頁級疑讀、版面與歸屬未定另在source-regions.json。TEI是P5交換投影及JSON方法快照，未製作完整校勘app、ODD或Schematron。


本包保留946筆初錄疑讀觀察於source-regions.json；uncertainties.json另有544筆正文標記字串的位置記錄，兩者互有對應、不是可相加的錯字或缺字數。早期未處理／未編碼觀察保存在明示historical_observation的歷史欄位；頂層record_status與current_status指向當前實存gaiji、來源部件及原有量測位置。已建立來源表示不等於讀字、原字數或精確碼位已解決。


0.2.1新增：TARGETED-CORRECTIONS.json為固定v0.2.0字串上的局部變更；GAIJI-REVIEW.json記96處表中參照的採改／未解。resolved gaiji保留initial_record及stable ID歷史；3個新石弟字未採確切碼位。unit-layout.json的historical_small_attachments及TEI hi rend="small lower-right"保留18處小字附碼。f098 T/r間的零長文字錨點只是定位，不表示缺字數0或已確定1字。
