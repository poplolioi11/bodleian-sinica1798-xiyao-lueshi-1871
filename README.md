# 西藥略釋（1871；Bodleian Sinica 1798） / Xi yao lue shi [Brief explanation of Western medicines]: Transcription dataset

《西藥略釋》（Xi yao lue shi）是嘉約翰（John Glasgow Kerr）編寫、1871年由羊城博濟醫局刊行的西藥學漢文著作；本底本為牛津Bodleian Libraries館藏Sinica 1798。全書含中英文序、藥物條目及中英藥名對照表，可供晚清醫學翻譯、藥名形成、傳教醫療與印刷史研究。本資料集以館方104幅影像為底本，初錄197個宣告範圍物理面，提供逐面可定位的TXT、JSON、TEI XML、疑讀與版面部件資料。這是AI輔助初錄，疑讀及未定碼位已標記；未經人類全文雙校或專家審定，詳細範圍與方法見Methods。

[TXT](book.txt)／[JSON](book.json)／[TEI XML](book.tei.xml)／[原件](https://digital.bodleian.ox.ac.uk/objects/e170f96f-116e-4d20-84f9-33d9eb0e7325/)／[IIIF](https://iiif.bodleian.ox.ac.uk/iiif/manifest/e170f96f-116e-4d20-84f9-33d9eb0e7325.json)／[官方固定書目](https://github.com/bodleian/east-asian-mss/blob/c177d5a6db8585168b744d38a6bff02186d1968f/collections/chinese/Sinica%201798.xml)

版本0.1.0；整理者曲宸宇（Chu, Chen-Yu），[ORCID](https://orcid.org/0009-0003-9738-6914)；帳號poplolioi11。資料庫入口：[GitHub](https://github.com/poplolioi11/bodleian-sinica1798-xiyao-lueshi-1871)，固定版本：[v0.1.0](https://github.com/poplolioi11/bodleian-sinica1798-xiyao-lueshi-1871/releases/tag/v0.1.0)。DOI 尚未取得，本版文件不預填 DOI。

主本book.json的pages依104官方影像排序，unit ID含物理面與原初錄單位；角色、右／左側、精確字串保留。methods.physical_faces列197目標面的版式；source-pages.json提供原件、IIIF、來源hash與尺寸。unit-layout.json保留表格列欄、配對ID、空格及已量測座標；未知單字座標為null。source-parts.json／txt保存小字、微記與括合等平行部件，book.json及TEI declared-methods亦完整攜帶同資料；它們不應接成額外正文。gaiji.json以物理面＋id定位穩定標記，不把token長度當原字數。uncertainties.json是正文anchor字串位置；完整頁級疑讀、版面與歸屬未定另在source-regions.json。TEI是P5交換投影及JSON方法快照，未製作完整校勘app、ODD或Schematron。

[方法](METHODS.md)／[品質](QUALITY.md)／[權利](RIGHTS.md)／[訂正](CORRECTIONS.md)。


本包保留946筆初錄疑讀觀察於source-regions.json；uncertainties.json另有544筆正文標記字串的位置記錄，兩者互有對應、不是可相加的錯字或缺字數。早期未處理／未編碼觀察保存在明示historical_observation的歷史欄位；頂層record_status與current_status指向當前實存gaiji、來源部件及原有量測位置。已建立來源表示不等於讀字、原字數或精確碼位已解決。
