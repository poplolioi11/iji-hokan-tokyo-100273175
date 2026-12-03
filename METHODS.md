# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 2 冊、56 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。依底本書面與直欄順序保留原文。正文等大的假名留在正文，小旁訓依字詞附在標記層。原序句圈、編次、題籤、藏印與刊記分項記錄，透背淡字按位置註明。

本機古籍 OCR 在 54 幅產出候選。第 26、56 幅封底無候選，直接依原圖確認。逐幅核讀連綿假名、欄側旁音和版心。逐幅評估正面印文、刻本的連綿假名、附訓及原書句讀及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 56 canvases were inspected against the source images with AI assistance. Local historical OCR supplied candidates for 54 canvases. The two back covers at 26 and 56 were checked directly. Running kana, smaller readings and foliation were reviewed against the images.The edition preserves the order of the printed columns, including full-size kana. Smaller readings remain anchored to the adjacent word. Original punctuation, headings, ownership stamps, foliation and colophons are retained as distinct elements. Faint show-through is recorded separately from face text. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://kokusho.nijl.ac.jp/biblio/100273175) · [IIIF 1](https://kokusho.nijl.ac.jp/biblio/100273175/manifest)
