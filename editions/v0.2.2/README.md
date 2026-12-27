# 皮膚新編：轉錄與中英醫名對照

## v0.2.2 全書補校版 / Revised transcription

本版將 v0.2.1 訂正附檔的 18 處、19 字併入 v0.2.0 全書，另依高解析影像補校 3 處夾註。合計 21 處、22 字，包含中英醫名對照表 3 格。

附檔中另有 12 處保留原讀，其中 7 處仍待細辨。這些位置的字串不變，原判讀與理由見 [v0.2.1 校記](CORRECTIONS-v0.2.1.md) 和 [原始資料](ERRATA-v0.2.1.json)。

Version 0.2.2 incorporates all 18 corrections from the v0.2.1 supplement and three further readings of interlinear notes. The 21 changes affect 22 characters, including three cells in the bilingual tables. The supplement retains 12 readings, seven of which await further review. These locations remain unchanged. The source review was AI-assisted. No human double collation, expert review or measured accuracy is claimed.

[補校表](ERRATA.md) · [全書底本 v0.2.0](https://doi.org/10.5281/zenodo.24147444) · [訂正附檔 v0.2.1](https://github.com/poplolioi11/bodleian-sinica1790-pifu-xinbian-1874/releases/tag/v0.2.1) · [逐項紀錄](errata.json)

## 原書與轉錄範圍 / Source and scope

《皮膚新編》是嘉約翰口譯、林湘東筆述，1874年由廣州博濟醫局刊行的皮膚病漢文著作，現藏牛津 Bodleian Libraries，館藏號 Sinica 1790。英文導言以 Fenwick 的 Medical Diagnosis 後部為基礎，說明廣州用名、外國名稱音譯及跨地區術語徵集。原書分八冊、128節，附方、圖號及中英醫名對照，可供晚清醫學史、翻譯史與醫療傳教史查閱。v0.2.0 在 117 個原印書面的固定初錄上，納入另行封存的獨立AI讀稿，再逐面進行非盲原圖裁定，提供 JSON、TXT、TEI、原表細格、註錨點及疑讀定位。保留原字、重複號與原空格，不含來源影像。未經人類全文雙校、專家審定或準確率量測。

Pi fu xin bian [Manual of skin diseases] was orally translated by John Glasgow Kerr and written down by Lin Xiangdong, and published by the Boji medical institution in Canton in 1874; this copy is Bodleian Sinica 1790. Its English notice identifies the latter part of Fenwick’s Medical Diagnosis as its basis and describes Canton names, transliteration and terminology collection. The work contains 128 sections in eight internal divisions, appended formulas, figure labels and bilingual names. Version 0.2.0 combines a fixed initial transcription of 117 original-print faces with a separately sealed independent AI reading, followed by full-face nonblind source-image adjudication. JSON, TXT and TEI retain source strings; table cells, original blanks and ditto marks, note anchors and uncertainty records support histories of medicine, translation and medical missions. Source images are excluded. No full human double collation, expert approval or accuracy measurement is claimed.

book.json 為主本，book.txt 與 book.tei.xml 保留相同單位字串。SOURCE-MAP.json 可回到官方原件；NOTE-ANCHORS.json 有 255 個文字插入點／接續定位；READING-MAP.json 與 TABLE-CELLS.csv 保留中英表的 660 個固定格，f062-L 第 3 行另有重複號，沿用前版定位，見 JSON、TXT 及 TEI 單元 f062-L-cell-r03-en_ditto_after。CHANGES.json 記錄 v0.1.0 至 v0.2.0 的差異，表格表示轉換與原文改讀分開。

整理者：曲宸宇／Chu, Chen-Yu，帳號 poplolioi11。引用見 CITATION.cff；底本、分層權利與限制見 PROVENANCE.md、RIGHTS.md、QUALITY.md、METHODS.md。前版見 [GitHub v0.2.0](https://github.com/poplolioi11/bodleian-sinica1790-pifu-xinbian-1874/releases/tag/v0.2.0)；前版 Zenodo DOI 為 [10.5281/zenodo.24147444](https://doi.org/10.5281/zenodo.24147444)。
