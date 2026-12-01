# Elevator Data Analytics | Project 001

**Portfolio author:** Oleksandr Umanets (Олександр Уманець)  
**Tools:** Microsoft Excel, formula-based data modeling, KPI design, data quality checks.  
**Data:** Independently generated synthetic transactions; no real company records or results are published.

## Business problem
A grain elevator needs a consistent view of inventory movement, grain quality and accounting risks. Multiple ledgers, incomplete document IDs and differing net-weight methods can make accounting balances unreliable. The goal is to build a transparent, reproducible model for management review and identify the checks needed before an investment or operational decision.

## Analytical questions
1. How much grain was received, dispatched and written off? Do total and silo balances reconcile?
2. How do moisture and impurities compare with the assumed acceptance baselines? What share of calculated write-offs comes from drying and cleaning?
3. Which ledger discrepancies, negative balances and missing document IDs require attention?

## Approach
- Standardized three transaction ledgers: receipts, shipments and transfers. One row represents one operation.
- Built a mass-balance model, weighted quality indicators, monthly stock snapshots and silo-level reconciliation.
- Compared two clean-weight methods and computed an alternative accounting scenario.
- Built three dashboards and eight automated model consistency checks.
- Documented assumptions, risks, decision recommendations and limitations.

## Key findings (synthetic scenario)
| Metric | Result |
|---|---:|
| Transactions | 108 |
| Received | 1,488.710 t |
| Dispatched | 1,019.090 t |
| Calculated write-offs, including transfer losses | 111.837 t |
| Main accounting balance | 357.783 t |
| Alternative accounting balance | 265.927 t |
| Difference between clean-weight methods | 91.856 t |
| Negative silo balance | −44.227 t |
| Missing shipment IDs | 28 of 42 |
| Missing transfer IDs | 4 of 6 |
| Model QA checks | 8/8 PASS |

The key recommendations are to reconcile the clean-weight methodology, verify silo movements and document IDs, and obtain a physical inventory measurement before making decisions. Drying and cleaning represent approximately 95.9% of modeled write-offs; these are not necessarily financial losses. No savings, actual shortage, real inventory or ROI is claimed.

## Dashboard previews
### 1. Inventory and investor overview
![Inventory dashboard](previews/01_investor.png)

### 2. Operations and grain quality
![Operations dashboard](previews/02_operations.png)

### 3. Data quality and audit priorities
![Audit dashboard](previews/03_risks.png)

## Reproduce the analysis
Open `Elevator_Data_Analytics_Portfolio_v3.xlsx` in desktop Excel and start with **00 Портфоліо**. Six presentation sheets are visible: the case overview, three dashboards, methodology and findings. The overview displays the live QA summary. Eight technical sheets (QA, model parameters, source ledgers and calculation helpers) are hidden, not deleted. In desktop Excel, right-click a sheet tab and select Unhide to inspect the synthetic transactions, assumptions and detailed tests. The model covers one crop, eight simulated silos and January–July 2024. Expand monthly ranges and formulas before adding months or silos. The workbook is primarily in Ukrainian.

## Limitations and data provenance
The two inventory values are model scenarios, not a confidence interval or physical measurement. Quality streams are not matched by individual lot. Capacity, baselines, losses and risk thresholds are scenario assumptions, not verified technical or contractual norms. Financial inputs and physical inventory confirmation are absent. This case is based on the structure of a grain accounting workbook; public transactions and figures were generated independently.

---

## Українською: короткий опис кейсу
**Мета:** створити систему контролю руху та залишків зерна, оцінити якість сировини, перевірити облікові розбіжності й визначити пріоритети управлінських дій.

**Що досліджено:** приймання, відвантаження, переміщення, списання, середньозважені показники якості, розрахункові залишки силосів, дві методики чистої маси, повнота документів.

**Результат:** три дашборди, методологія, висновки, план дій та 8/8 успішних математичних перевірок. У демонстрації встановлено розбіжність методик 91,856 т, від’ємний обліковий баланс силосу −44,227 т і пропуски ідентифікаторів документів. Це сигнали для звірки, а не докази фізичної нестачі.

**Навігація:** шість презентаційних аркушів доступні одразу; вісім технічних приховано, а не видалено. Для аудиту відкрийте їх через праву кнопку миші на вкладці → «Показати».

**Конфіденційність:** усі операції, дати, суми та ідентифікатори синтетичні. Це публічний кейс для демонстрації методики, а не звіт реального підприємства.
