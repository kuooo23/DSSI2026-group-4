# Project Context

這份文件保存本組專案脈絡、教師設定的預設值與學生已確認的偏好。除明列的預設值外，未填項目不代表已確認；AI 應詢問當前任務需要的資訊。

## Repository Context

學生先自行建立小組 repo，再於 VS Code clone 並開啟，把完整工作包內容放在 repo 根目錄。正式學生產出前核對設定；AI 可唯讀檢查與提供說明，stage、commit、push、pull／sync 由學生親自操作。此空白範本不代表學生已經建好 repo；教師維護範本時不代填學生的 URL 或狀態。

| Field | Details |
| --- | --- |
| Remote repository | 待學生提供或唯讀核對，不記錄帳密或 token |
| Target branch | 待學生確認或唯讀核對 |
| Setup status | 待確認學生的 repo、remote 與開啟的專案根目錄 |
| Last push verification | 待核對；記錄核對對象、分支、commit、依據及時間 |

## Research Question

- 待本組先用自己的話填寫：關心的現象或初步疑問，以及為什麼想研究。不必已有正式題目；AI 依本組想法協助釐清，教師範例不代表本組構想。

## Team

**每組預設 3–4 位學生（教師預設）**，以學生已確認的實際名單為準。AI 在學生開始使用時，主動確認全組成員姓名、各自已確認的實際工作，以及目前對話的學生是哪位。先沿用對話或本文件中已確認的資訊，只補問缺少的部分，不只是留下待填。尚未分配的工作由組員決定，未確認的欄位保留「待確認」。已確認的人數不同時依實際名單記錄，不為符合預設補造或刪除成員。

AI 只整理學生提供或明確確認的姓名與工作，不自行指派 PM／DE／DA，也不從 Git 作者、電腦帳號、檔名、範本示例或檔案提供者推定作者或責任；保留有依據的既有作者，不自動改成本次提供檔案的學生。等待回答時可先進行不依賴歸屬的檢查或討論。保留下列既有欄位，按已確認名單一人一列；尚無名單時保持空表，不先填入 3 或 4 位假成員。`Role` 記錄學生提供的角色與實際工作，確認姓名與工作不需額外要求學號或 GitHub 帳號。

目前對話的學生：待確認（依本次對話更新，不自動沿用上一次的對話者）。

| Name | Student ID | GitHub Account | Role |
| 楊捷睎 | B12104043 | --- | --- |
| 郭千翠 | B13303122 | --- | --- |
| 張亭婕 | B13303085 | --- | --- |

## Student Preferences

- Tool / artifact format: 2026-11-17 使用者明確選擇沿用 Python／Jupyter Notebook（本次種族 logistic regression）。
- Report language: 繁體中文（台灣用語，zh-TW；教師預設，學生明確指定其他語言時優先沿用）
- Other explicit preferences: 尚未提供

## 本次分析設定（2026-11-17）

- 使用者問題：尚未控制收入、州別及其他貸款條件時，不同種族的房貸核准機率是否存在顯著差異？
- 已確認：四份既有州群申請檔合併跑一個 Python logistic regression；白人為參考組，只納入黑人與亞洲人指標。
- 核准為 `action_taken` 1／2，拒絕為 3；其他結果不納入；只分析既有三種族。
- 合併 10 州與 DC；兩份 DC 來源逐列及重複次數一致，僅保留 MA–CO–DC 檔中的 DC；收入缺失不作為本模型排除條件。
- 分析文件：[pooled_race_logistic_regression.ipynb](finding/pooled_race_logistic_regression.ipynb)。 2026-11-17 已從乾淨 kernel 執行並核對；N=1,068,027，黑人／亞洲人相對白人 OR=0.4461／1.0206，HC1 p<1e-300／0.002557，整體 Wald p<1e-300。模型採 HC1，未控制固定效果或調整機構／州內相關性；資料年份及申請唯一鍵尚未確認。
- 作者與本次貢獻歸屬已詢問、尚待回答；不從電腦帳號或既有檔案作者推定。成果提交由學生自行操作。

## AI Agent Context

依 `AGENTS.md` 的 `Model and Agent Selection`，記錄每位已確認學生目前使用的 AI 工具、模型與選用入口。同組成員可以使用不同模型；不要將前一位學生或教師的設定當作全組預設。姓名確認後按學生一人一列，換工具或模型時更新該列；尚無學生資訊時保持空表。

`Model` 保留學生提供或目前執行環境可靠顯示的名稱；只知道工具或模型家族時註明「完整型號未確認」，不自行猜版本。`Source` 記錄「學生本次提供」或「目前執行環境」等實際依據。先確認選用入口即可，不為填滿模型版本而打斷工作。

| Student | AI tool / client | Model | Agent entrypoint | Source |
| --- | --- | --- | --- | --- |

## Data and Current Focus

| Field | Details |
| --- | --- |
| Data sources / documentation | 待填 |
| Unit of observation | 待填 |
| Current task / target variables | 待填 |
| Assignment constraints | 待填 |


2026-12-10 使用者改指定全國 HMDA 整理檔、2024 ACS 白人比例與 state_quadrants 所得後，另完成 [全國共同樣本模型與圖表](finding/logistic_2024_national_user_sources.ipynb)，作為本次指定來源的分析。五個規格 N=3,499,338；所得來源為 2024 CPS ASEC。乾淨 kernel 順序執行並檢視圖表；稀疏最大概似及 HC1 程式另以 statsmodels 模擬資料核對。成果待學生提交。

2026-12-10 使用同一共同樣本完成 [非線性 Oaxaca／Fairlie 類型分解](finding/oaxaca_2024_national.ipynb)：M1–M4 總體分解及 M3 特徵細項，均以白人為參考；總體信賴區間未處理州或機構群聚，細項為 100 次隨機配對與排序的點估計。Notebook 乾淨 kernel 執行，細項合計與整體核對，成果待學生提交。

2026-12-10 依使用者指定以 70%／30% 分層切分共同樣本，完成 [隨機森林預測](finding/random_forest_2024.ipynb)；測試 Accuracy 0.90033、AUC 0.82883、核准 Recall 0.99478、拒絕 Recall 0.28145；資料列不重疊，但申請者／機構獨立性及預測時點欄位可用性未驗證。模型固定規格、未調參；成果待學生提交。

2026-12-10 [改善版隨機森林](finding/random_forest_improved.ipynb) 保留原 70%／30% 切分，在訓練集中另按州及核准狀態抽 20% 驗證並選定 0.8 門檻；比較原始森林、balanced 森林、驗證門檻森林、Logistic M3、無收入森林和全部核准基準。使用者確認以訓練集全國申請收入四分位數替代不涵蓋全國的舊州群門檻。乾淨 kernel 執行並核對 CSV、10 張圖及測試集組別筆數；特徵在決策時點是否可用及申請人／機構獨立性未驗證；成果待學生提交。

## Data Artifacts

資料建立或核對後，由 AI 依 [資料銜接規則](FINDING-RULES.md#資料銜接與檔案驗證) 填入實際紀錄，一個資料檔一列。尚無資料時保持空表，不把範例當成已完成結果。

| Dataset | Role | Data file | Documentation | Processing notebook | Verification | SHA-256 |
| --- | --- | --- | --- | --- | --- | --- |
| 2024 HMDA 隨機森林共同樣本 70% | train | [train_70.csv.gz](data/processed/random_forest_2024/train_70.csv.gz) | [資料文件](data/processed/random_forest_2024/split_documentation.ipynb) | [分層切分](data/code/build_random_forest_split.ipynb) | 2026-12-10：2,449,536 筆；重讀、欄位及資料列序號檢查通過；同借款人或機構跨集合無法排除 | `d62343ac31855bdbec52e2ea2b6616f18ced1c716c2be82feffeda45970ebe24` |
| 2024 HMDA 隨機森林共同樣本 30% | test | [test_30.csv.gz](data/processed/random_forest_2024/test_30.csv.gz) | [資料文件](data/processed/random_forest_2024/split_documentation.ipynb) | [分層切分](data/code/build_random_forest_split.ipynb) | 2026-12-10：1,049,802 筆；重讀、欄位及資料列序號檢查通過；與訓練資料列序號交集 0 | `f8e51c18221f71a23815ead0514a36a11589b7c5a5e35472866ced245832f354` |
| 2024 HMDA 全國整理檔 | analysis | [hmda_2024_cleaned.csv](data/processed/final/hmda_2024_cleaned/hmda_2024_cleaned.csv) | [既有選樣流程](data/processed/final/hmda_2024_cleaned/sample_flow.csv)；[共同樣本摘要](data/processed/final/hmda_2024_cleaned/complete_case_summary.csv) | not available（上游程式未找到） | 2026-12-10 核對 3,743,851 筆、模型欄位及 action；含 GU／VI，使用時依 51 州與 DC 過濾；申請唯一鍵未確認 | `82bec329ce2efd24c12470b3ca24cf04a526a95b1f4fdf771bf6aa415d70358d` |
| 2024 ACS 州白人比例 | analysis | [white_percentage_by_state.csv](data/processed/original/white_percentage_by_state.csv) | [計算程式](data/code/calculate_white_percentage.py)；White alone 含西裔白人 | [calculate_white_percentage.py](data/code/calculate_white_percentage.py) | 2026-12-10 核對州名稱唯一、人口欄位；本次用白人人數除總人口，不使用已四捨五入百分比 | `9d5f613008a638b3f9f30b72a1a85f286f59311a171aa93a88c1181cd637d26a` |
| 州所得與象限（指定來源） | analysis-source | [state_quadrants.csv](finding/assets/state_income_white_quadrants/state_quadrants.csv) | [所得來源與象限紀錄](finding/state_income_white_quadrants.ipynb) | [state_income_white_quadrants.ipynb](finding/state_income_white_quadrants.ipynb) | 2026-12-10 核對 51 筆、州名及縮寫唯一；本次只使用 2024 所得與州代碼，白人比例使用指定 2024 ACS 來源 | `3c406e243d4bc38e4bcff10f9eba03d8c04c352301ae284317f0bbfd63e8d774` |
| 指定來源州環境指標 | analysis | [state_context_user_sources_2024.csv](data/processed/state_context_user_sources_2024.csv) | [來源及處理說明](data/code/build_state_context_user_sources.ipynb) | [build_state_context_user_sources.ipynb](data/code/build_state_context_user_sources.ipynb) | 2026-12-10：51 筆，州名及縮寫唯一，序列化後重讀無缺失；州等權，標準差 ddof=1 | `59ed74e73856f142b8e4fecd0a1646c03b49f48f740de7a98a2d54e47d3eeb56` |
| Model 1–4 共同樣本（目前檔案位置） | analysis | [pooled_race_models_common_sample.csv](data/processed/original/pooled_race_models_common_sample.csv) | [樣本定義與排除紀錄](data/code/build_pooled_race_models_common_sample.ipynb) | [共同樣本處理](data/code/build_pooled_race_models_common_sample.ipynb) | 2026-12-10 核對 917,181 筆、11 州與地區、hash 與原登記一致；無申請唯一鍵；上游 notebook 中舊路徑已移動 | `f2a35db71462ee795086192810ecc2f67aed8ea2c01a28bbd9cd656b8a9d00d4` |
| 2024 ACS PUMS Housing - MA | raw | [psam_h25.csv](data/raw/csv_hma/psam_h25.csv) | [ACS2024_PUMS_README.pdf](data/raw/csv_hma/ACS2024_PUMS_README.pdf); [2024 PUMS Data Dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2024.txt) | 不適用（原始資料） | 36,522 筆；必要欄位存在；STATE 全為 25；核對日期 2026-11-06 | `f705f7384bd4fa2b9e16ea75987bea879ffc32ec2ae21dbe001fa74be1a39240` |
| 2024 ACS PUMS Housing - MS | raw | [psam_h28.csv](data/raw/csv_hms/psam_h28.csv) | [ACS2024_PUMS_README.pdf](data/raw/csv_hms/ACS2024_PUMS_README.pdf); [2024 PUMS Data Dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2024.txt) | 不適用（原始資料） | 15,361 筆；必要欄位存在；STATE 全為 28；核對日期 2026-11-06 | `6086aaad1fd1e7c7a7b6889b470910f72ea140d911dc0ecb716929f817952243` |
| 2024 ACS PUMS Housing - HI | raw | [psam_h15.csv](data/raw/csv_hhi/psam_h15.csv) | [ACS2024_PUMS_README.pdf](data/raw/csv_hhi/ACS2024_PUMS_README.pdf); [2024 PUMS Data Dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2024.txt) | 不適用（原始資料） | 6,498 筆；必要欄位存在；STATE 全為 15；核對日期 2026-11-08；使用者確認以 psam_h15.csv 對應 HI | `8b1f493afaa2f6abef8460bfa3638958dd26f3be7a2373d6ebe4554dd62bf5d7` |
| 2024 ACS PUMS Housing - VT | raw | [psam_h50.csv](data/raw/csv_hvt/psam_h50.csv) | [ACS2024_PUMS_README.pdf](data/raw/csv_hvt/ACS2024_PUMS_README.pdf); [2024 PUMS Data Dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2024.txt) | 不適用（原始資料） | 3,875 筆；必要欄位存在；STATE 全為 50；核對日期 2026-11-08 | `a2817884910d3d0b5080c8503586253d411584e6d1256b15dca1cd2a3d45a357` |
| 2024 ACS MA/MS/HI/VT 加權家庭收入四分位數 | analysis | [income_quartiles_2024.csv](data/processed/income_quartiles_2024.csv) | 未另建（本次交付為 CSV 摘要） | [calculate_income_quartiles.py](data/code/calculate_income_quartiles.py)（MA/MS 原程式）；[calculate_income_quartiles_by_race.py](data/code/calculate_income_quartiles_by_race.py)（本次追加 HI/VT） | 重新讀取驗證 4 列（MA、MS、HI、VT）、欄位順序及數值；既有 MA/MS 資料列保留；HI/VT 清理後樣本數 5,181 與 2,959；核對日期 2026-11-08 | `3b47360827eb8bf7fc0997a3f7fe4712093e64620ee48cfdc04ccbba22375c96` |
| 2024 ACS PUMS Housing - CO | raw | [psam_h08.csv](data/raw/csv_hco/psam_h08.csv) | [ACS2024_PUMS_README.pdf](data/raw/csv_hco/ACS2024_PUMS_README.pdf); [2024 PUMS Data Dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2024.txt) | 不適用（原始資料） | 30,303 筆；必要欄位存在；STATE 全為 08；SERIALNO 均為 2024；核對日期 2026-11-09 | `515b87c9c8d697afcc8d210821773c02b52672f3967fa24013df2faea8448b02` |
| 2024 ACS PUMS Housing - DC | raw | [psam_h11.csv](data/raw/csv_hdc/psam_h11.csv) | [ACS2024_PUMS_README.pdf](data/raw/csv_hdc/ACS2024_PUMS_README.pdf); [2024 PUMS Data Dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2024.txt) | 不適用（原始資料） | 3,914 筆；必要欄位存在；STATE 全為 11；SERIALNO 均為 2024；核對日期 2026-11-09 | `9cf40696496ce3abad416ec02d1d839a97291c5ad3d442b52f20e48e4589ec42` |
| 2024 ACS PUMS Housing - NM | raw | [psam_h35.csv](data/raw/csv_hnm/psam_h35.csv) | [ACS2024_PUMS_README.pdf](data/raw/csv_hnm/ACS2024_PUMS_README.pdf); [2024 PUMS Data Dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2024.txt) | 不適用（原始資料） | 10,741 筆；必要欄位存在；STATE 全為 35；SERIALNO 均為 2024；核對日期 2026-11-09 | `b7ae2f4dcd639c78ed06952ec900f93a27d4e56b37ce4894eff7d7d73315c824` |
| 2024 ACS PUMS Housing - LA | raw | [psam_h22.csv](data/raw/csv_hla/psam_h22.csv) | [ACS2024_PUMS_README.pdf](data/raw/csv_hla/ACS2024_PUMS_README.pdf); [2024 PUMS Data Dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2024.txt) | 不適用（原始資料） | 23,719 筆；必要欄位存在；STATE 全為 22；SERIALNO 均為 2024；核對日期 2026-11-09 | `d8367ac9ccab4ace8d49b36220a6577f035c0bea7fb133c2066f8157838c1642` |
| 2024 ACS PUMS 高收入組／低收入組加權家庭收入四分位數 | analysis | [income_quartiles_by_income_group_2024.csv](data/processed/income_quartiles_by_income_group_2024.csv) | 本次交付的結果 CSV；方法依 [2024 PUMS Data Dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2024.txt) | [calculate_income_quartiles_by_income_group.py](data/code/calculate_income_quartiles_by_income_group.py) | 重新讀取驗證 2 列（High、Low）、數值有限、四分位數順序及 IQR；兩組各自合併後以 WGTP 計算；核對日期 2026-11-09 | `71e82046bd121e36ea947fd2c32c80843c787819471000f51ec1f6145cd33e1f` |
| 2024 ACS PUMS 六州／地區逐步清理品質報告 | quality-control | [income_quartiles_data_quality_report_2024.csv](data/processed/income_quartiles_data_quality_report_2024.csv) | 本次交付的品質報告 CSV；HINCP 的 N/A 代碼依 [2024 PUMS Data Dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2024.txt) 為 -60000 | [calculate_income_quartiles_by_income_group.py](data/code/calculate_income_quartiles_by_income_group.py) | 重新讀取驗證 6 列；各州清理前後筆數及互斥排除原因加總一致；核對日期 2026-11-09 | `f76ac389270fbd7e8ea42899839afe720262f2d47fa4ffea21e59118e2e87cc2` |
| 2024 ACS PUMS Housing - ME | raw | [psam_h23.csv](data/raw/csv_hme/psam_h23.csv) | [ACS2024_PUMS_README.pdf](data/raw/csv_hme/ACS2024_PUMS_README.pdf); [2024 PUMS Data Dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2024.txt) | 不適用（原始資料） | 8,796 筆；必要欄位存在；STATE 全為 23；SERIALNO 均為 2024；核對日期 2026-11-09 | `b1b1b8ca7d87e279b8560ca18ef2e2f79aba57d240112b6a85bc9ed0674c60be` |
| 2024 ACS PUMS Housing - WV | raw | [psam_h54.csv](data/raw/csv_hwv/psam_h54.csv) | [ACS2024_PUMS_README.pdf](data/raw/csv_hwv/ACS2024_PUMS_README.pdf); [2024 PUMS Data Dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2024.txt) | 不適用（原始資料） | 9,598 筆；必要欄位存在；STATE 全為 54；SERIALNO 均為 2024；核對日期 2026-11-09 | `3c4d704c36a5506923977bd3de3f80279e2bcb85c4155587b37a65f9dd48618f` |
| 2024 ACS PUMS Housing - CA | raw | [psam_h06.csv](data/raw/csv_hca/psam_h06.csv) | [ACS2024_PUMS_README.pdf](data/raw/csv_hca/ACS2024_PUMS_README.pdf); [2024 PUMS Data Dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2024.txt) | 不適用（原始資料） | 168,133 筆；必要欄位存在；STATE 全為 06；SERIALNO 均為 2024；核對日期 2026-11-09 | `5fe1de62e12e356a2be9be237d3b9e3ea4f8c5e04e9969b4d9efa4a61b7098a4` |
| 2024 ACS PUMS 白人人口比例高／低組加權家庭收入四分位數 | analysis | [income_quartiles_by_race_2024.csv](data/processed/income_quartiles_by_race_2024.csv) | 選樣依據：[white_percentage_by_state.csv](data/processed/white_percentage_by_state.csv)；收入定義依 [2024 PUMS Data Dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2024.txt) | [calculate_income_quartiles_by_race.py](data/code/calculate_income_quartiles_by_race.py) | 重新讀取驗證 2 列（High White Population Share、Low White Population Share）；四分位數次序及 IQR 正確；各組分別合併並使用 WGTP；核對日期 2026-11-09 | `1f548f96289d381d9fd8434f5c6d385630998ad86b347c30f87986292ad624c9` |
| 2024 ACS PUMS 白人人口比例研究六州／地區資料品質報告 | quality-control | [income_quartiles_race_data_quality_report_2024.csv](data/processed/income_quartiles_race_data_quality_report_2024.csv) | [2024 PUMS Data Dictionary](https://www2.census.gov/programs-surveys/acs/tech_docs/pums/data_dict/PUMS_Data_Dictionary_2024.txt)；HINCP N/A 為 -60000 | [calculate_income_quartiles_by_race.py](data/code/calculate_income_quartiles_by_race.py) | 重新讀取驗證 6 列；逐州排除原因互斥，清理前後筆數及總排除數相符；核對日期 2026-11-09 | `e85597f19fcb3ee5ab4692e97a12ad838b55cd08c9513a52a60e77e1726b02c2` |

| HI／VT 房貸申請整理檔（使用者指定） | analysis | [state_HI-VT_white_percentage_15_columns.csv](data/processed/state_HI-VT_white_percentage_15_columns.csv) | [state_HI-VT_income_documentation.ipynb](data/processed/state_HI-VT_income_documentation.ipynb) | not available（外部整理檔，未提供上游程式） | 2026-11-08：乾淨 Jupyter kernel 核對 39,292 列、15 欄、HI／VT、action_taken 1／2／3；income 缺失 2,323 筆；年份及唯一性未驗證。依指定的 2024 ACS 州整體收入門檻（美元換算千美元），三種族分析樣本 25,267 筆；[已執行分析](finding/hi_vt_mortgage_approval.ipynb) | `962fb1339dbc92effc07c0d793089307d05f22fc78e01d6daf63741ffd7d9da6` |

路徑與連結相對於本專案根目錄。Role 記錄 raw／analysis／train／test 或已確認用途；Verification 說明實際執行的檢查、日期與限制，未完成時明列 pending／failed。SHA-256 由實際檔案計算。外部整理檔沒有產生程式可記 not available；原始來源可記 not applicable (source)。
| 白人比例高州群房貸申請 | analysis | [state_VT-ME-WV_white_high_15_columns.csv](data/processed/state_VT-ME-WV_white_high_15_columns.csv) | [樣本與讀取驗證](finding/white_groups_mortgage_approval.ipynb) | not available（使用者指定既有檔案；上游產生程式未確認） | 2026-11-09：81,303 列、15 欄；州別 VT／ME／WV；種族僅白人／亞洲人／黑人；action_taken 僅 1／2／3；收入缺失 2,265 筆，繪圖排除；申請紀錄無唯一鍵，未去重；房貸年份未確認 | `eb1f7f550eb397ead2f900c142f1521cb4da04a892111b494b9a9d8f2eabbf51` |
| 白人比例低州群房貸申請 | analysis | [state_HI-DC-CA_white_low_15_columns.csv](data/processed/state_HI-DC-CA_white_low_15_columns.csv) | [樣本與讀取驗證](finding/white_groups_mortgage_approval.ipynb) | not available（使用者指定既有檔案；上游產生程式未確認） | 2026-11-09：524,988 列、15 欄；州別 HI／DC／CA；種族僅白人／亞洲人／黑人；action_taken 僅 1／2／3；收入缺失 22,464 筆，繪圖排除；申請紀錄無唯一鍵，未去重；房貸年份未確認 | `7bc8724fa2db17f65d8a77bb91929be14ae8f063ede116317d24598e49ca1554` |
| 高收入州群房貸申請 | analysis | [state_MA-CO-DC_income_high_15_columns.csv](data/processed/state_MA-CO-DC_income_high_15_columns.csv) | [樣本與讀取驗證](finding/income_groups_mortgage_approval.ipynb) | not available（使用者指定既有檔案；上游產生程式未確認） | 2026-11-09：287,517 列、15 欄；州別 MA／CO／DC；種族僅白人／亞洲人／黑人；action_taken 僅 1／2／3；收入缺失 8,404 筆，繪圖排除；申請紀錄無唯一鍵，未去重；房貸年份未確認 | `bd7902271c1d3efa36bdd0d19d2f456753f4117db9a55fab9f434709ac904c8b` |
| 低收入州群房貸申請 | analysis | [state_NM-LA-MS_income_low_15_columns.csv](data/processed/state_NM-LA-MS_income_low_15_columns.csv) | [樣本與讀取驗證](finding/income_groups_mortgage_approval.ipynb) | not available（使用者指定既有檔案；上游產生程式未確認） | 2026-11-09：182,606 列、15 欄；州別 NM／LA／MS；種族僅白人／亞洲人／黑人；action_taken 僅 1／2／3；收入缺失 6,573 筆，繪圖排除；申請紀錄無唯一鍵，未去重；房貸年份未確認 | `e8ff73e6c26ce0189345feed4972863f3f91696249bc4a7c8fed37b0a0ccc7a4` |
| final 個人收入四分位門檻（四州群） | analysis | [[final]individual_income_quartiles_by_group.csv](<data/processed/[final]individual_income_quartiles_by_group.csv>) | [白人比例州群分析](finding/white_groups_mortgage_approval.ipynb)；[收入州群分析](finding/income_groups_mortgage_approval.ipynb) | not available（使用者指定既有 final 檔） | 2026-11-15：4 列、8 欄；Group A–D 唯一；州群名單與四份房貸檔對應；收入門檻有限、遞增，以美元套用；個人收入口徑與房貸 income 的差異列於分析限制；兩套分析已改用此檔，舊門檻檔保留來源紀錄 | `9aec1cde45d1b069b71564e3f01228591aa18c302fa9c76b584f90378d4b1651` |

## Key Contributions

**課程原則：所有 contribution 都必須由學生在 VS Code 自行 commit 並 push。** 各成員隨成果更新下表，每項貢獻一列，記錄誰、做了什麼，以及實際包含該成果的 commit 連結或 SHA。AI 可整理待提交紀錄，在學生操作後唯讀核對再回填。程式、資料處理、文件、提案及專案紀錄的修改都適用；外部成果須有已 commit 的說明或連結紀錄可追溯。

尚未 commit 的工作標示「待提交」，已有 reference 但尚未核對者標示「待核對」；兩者均不視為完成貢獻紀錄。檔案連結不能取代 commit reference。不要以 commit 次數或程式行數替代成果評估。

已核對的本地 commit 不等於已 push；在 reference 後註明「推送待核對」或經證實的「待 push」，遠端目標分支包含該 commit 的證據核對完成後才記「已推送並核對」。學生自行回報但未核對時註明來源。貢獻表回填後，由學生在下一次 commit／push 納入；reference 指向先前的成果 commit，不要求填該表更新自身的未來 hash。

姓名與貢獻歸屬須由學生提供或確認；資訊缺少時先詢問，未回答前保留待填，不以 commit 作者直接認定實際負責人。commit 用來核對成果紀錄，不取代學生確認的分工。

| Name | Contribution | Commit reference |
| 楊捷睎 | DA | --- |
| 待確認（已詢問） | 合併 10 州與 DC、建立僅種族 logistic regression 與 HC1 推論；作者與實際負責工作待確認 | 待提交 |
| 待確認（已詢問） | HI／VT 房貸資料驗證及收入四分位組三種族核准率分析；作者與實際負責工作待學生確認 | 待提交 |

本次版本提示（2026-11-08）：`finding/ma_ms_mortgage_approval.ipynb` 仍綁定追加 HI／VT 前的收入門檻檔 hash，因此直接重跑將因版本不符而停止。其 MA／MS 結果未在本次 HI／VT 任務中重分析；本次 HI／VT 文件已綁定四州版檔案。
