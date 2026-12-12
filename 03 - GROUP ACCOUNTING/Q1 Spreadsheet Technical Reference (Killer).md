# **ACCA SBR — Group Accounting Spreadsheet Technical Reference**

**[[spread sheet work 2.0 sbr|Spreadsheet convention:** “Adjustment” below]] means the movement from the pre-populated figure to the corrected consolidated figure. A [[intangible asset - borrowing costs|positive or negative movement]] is not necessarily the same as the debit or credit in the consolidation journal. Consolidation adjustments are normally worksheet entries; they do not amend the parent’s or subsidiary’s own ledgers.

## **1. Acquisition accounting — IFRS 3**

### **1.1 Consideration transferred**

**Recognition:** The question gives the purchase price, shares issued, deferred instalments, earn-outs, contingent payments, or an asset transferred to acquire control.

**Calculation:**

$$
\text{Consideration}= \text{cash}+\text{FV of shares}+\text{FV of deferred/contingent consideration}
$$

Example:

|Component|Calculation|$m|
|---|---|---|
|Cash paid|Given|40.0|
|Shares issued|2m shares × $8 FV|16.0|
|Deferred cash|$12m payable in 2 years, discounted at 10%|9.9|
|Contingent consideration|Acquisition-date fair value|5.0|
|**Total consideration**||**70.9**|

Deferred consideration: $12/1.1^2=9.9$.

**Treatment:**

- Shares: measure at acquisition-date fair value, not nominal value.
    
- Deferred consideration: initially recognise at present value; unwind discount using the effective interest method as finance cost.
    
- Contingent consideration: recognise at acquisition-date fair value even if payment is not probable.
    
- Contingent consideration classified as a financial liability: subsequent fair-value changes generally go to P&L. If classified as equity, do not remeasure; settlement is within equity.
    
- Acquisition-related professional fees: expense in P&L when incurred, except costs of issuing debt/equity instruments, which follow IFRS 9/IAS 32.
    
- Payments to selling shareholders conditional on continued employment are generally post-combination remuneration, not consideration, if forfeited on termination (assess the detailed contractual indicators).
    
- Settlement of a pre-existing relationship between acquirer and acquiree is accounted for separately from the business combination.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Goodwill|Increase by consideration included|Acquisition cost|
|Borrowings/payables|Increase by unpaid deferred/contingent liability|Recognise obligation|
|Share capital/share premium|Increase for shares issued, if not already recorded|Equity consideration|
|Finance costs|Increase for discount unwind after acquisition|Time-value expense|
|Acquisition expenses|Deduct from P&L|Not goodwill|

**Trap:** Do not include acquisition fees in goodwill. Do not include the full future deferred cash amount instead of its acquisition-date present value.

IFRS 3 Business Combinations+1

### **1.2 Identifiable net assets at acquisition**

**Recognition:** The question gives acquisition-date fair values different from the subsidiary's carrying amounts: land, buildings, plant, brands, customer relationships, inventory, financial assets, provisions, contract liabilities or contingent liabilities.

**Calculation:**

$$
\text{FV net assets}=\text{FV identifiable assets}-\text{FV liabilities}-\text{related DTL}+\text{related DTA}
$$

Example:

|Acquisition-date item|Carrying amount|FV adjustment|
|---|---|---|
|PPE|500|+100|
|Inventory|100|+20|
|Brand not previously recognised|–|+40|
|Contingent liability|–|(10)|
|**Gross net FV uplift**||**+150**|
|DTL: 30% × taxable temporary differences of 160||**(48)**|
|**Net increase in identifiable net assets**||**+102**|

Assume the contingent liability is a present obligation with reliably measurable fair value. IFRS 3 can require recognition at acquisition even when an outflow is not probable under the ordinary IAS 37 test.

**Treatment:**

- Recognise identifiable assets and liabilities separately from goodwill if they meet the acquisition-date recognition criteria.
    
- Recognise qualifying identifiable intangible assets separately from goodwill even if the acquiree did not recognise them in its own accounts.
    
- Recognise acquisition-date deferred [[IAS 12 - Income Taxes]] on relevant fair-value temporary differences.
    
- Acquisition-date inventory uplift is charged to cost of sales when that inventory is sold.
    
- PPE uplift produces additional depreciation over the remaining useful life.
    
- An acquired finite-life intangible is amortised over its useful life; an indefinite-life intangible is not amortised but is tested annually for impairment.
    
- A contingent liability recognised at acquisition is subsequently measured at the higher of the amount that would be recognised under IAS 37 and the amount initially recognised less, where appropriate, cumulative income recognised under IFRS 15.
    

**Journal (worksheet):**

- Dr PPE/intangible/inventory — FV uplift.
    
- Dr/Cr relevant liability — acquisition-date FV.
    
- Dr goodwill / Cr DTL as required by the net acquisition calculation.
    
- The net fair-value adjustment increases identifiable net assets and therefore reduces goodwill; the DTL reduces net identifiable assets and therefore increases goodwill.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|PPE/intangibles/inventory|Increase to acquisition-date FV|Recognise FV uplift|
|Provisions/contract liabilities|Increase where acquisition-date liability exists|Recognise obligation|
|Deferred tax liability|Increase|Tax base differs from FV carrying amount|
|Goodwill|Decrease for net FV uplift|Higher identifiable net assets|
|Later depreciation/amortisation/COGS|Increase|Consume uplift after acquisition|

**Allocation:** Acquisition-date net assets enter the goodwill calculation at 100%; NCI is measured separately using one of the permitted methods.

**Trap:** Do not add an acquisition-date FV uplift to closing net assets and also treat the same uplift as a post-acquisition profit movement. Separate the acquisition-date amount from subsequent consumption or remeasurement.

### **1.3 Deferred tax on acquisition fair-value adjustments — IAS 12**

**Recognition:** An acquired asset is recognised at fair value, but its tax base remains at the acquiree's previous tax value. The same analysis applies to acquired liabilities.

**Calculation:**

$$
\text{DTL}=(\text{carrying amount}-\text{tax base})\times\text{tax rate}
$$

Example: PPE tax base $500m; acquisition FV $600m; tax rate 25%.

$$
DTL=(600-500)\times25\%=25
$$

Net identifiable assets increase by $100-25=75$, not $100m. Goodwill is therefore $25m higher than it would have been if the tax effect were ignored.

**Treatment:**

- Dr goodwill $25m; Cr DTL $25m as part of the acquisition worksheet.
    
- If the uplift is depreciated over five years, annual additional depreciation is $20m.
    
- If tax depreciation is unavailable and tax base remains $500m, the remaining temporary difference after one year is $80m and closing DTL is $20m.
    
- The $5m DTL decrease is a deferred tax credit in P&L, matching the reversal of the temporary difference.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|PPE at acquisition|+100|FV uplift|
|DTL at acquisition|+25|Taxable temporary difference|
|Goodwill|+25 relative to calculation omitting DTL|Net assets reduced by DTL|
|Later depreciation expense|+20|Extra depreciation|
|Later tax expense|−5|DTL reversal/tax credit|
|Closing PPE|+80 versus no uplift|Net remaining uplift|
|Closing DTL|+20|Remaining temporary difference|

**Variations:** A fair-value uplift with a corresponding tax base uplift may create no temporary difference. A deductible temporary difference may create a DTA only if the recognition criteria are met. A DTA/DTL arising in a business combination affects goodwill, subject to the specific IAS 12 exceptions.

**Trap:** Do not leave the DTL at its original acquisition-date amount after the related asset has been depreciated, sold or consumed. Recalculate the closing temporary difference.

### **1.4 Goodwill — IFRS 3**

**Recognition:** Control is obtained through acquiring shares or otherwise obtaining power over the investee. Calculate goodwill on the date control is achieved, not the date negotiations begin or cash is paid if those dates differ.

**Calculation:**

$$
\text{Goodwill}= \text{consideration} +\text{NCI at acquisition} +\text{FV of previously held interest} -\text{FV identifiable net assets}
$$

Example: Parent acquires 80%; consideration $700m; NCI FV $180m; FV identifiable net assets $800m.

$$
700+180-800=\boxed{80m}
$$

If NCI is measured proportionately and its share of net assets is $160m:

$$
700+160-800=\boxed{60m}
$$

|NCI method|Goodwill recognised|NCI recognised|
|---|---|---|
|Fair value (full goodwill)|80|180|
|Proportionate share (partial goodwill)|60|160|

**Treatment:**

- Recognise goodwill as an asset in consolidated SOFP.
    
- Goodwill is not amortised.
    
- Goodwill is tested annually for impairment and whenever impairment indicators arise.
    
- Goodwill is allocated to the CGU(s) expected to benefit from the combination.
    
- A bargain purchase is recognised in P&L after reassessing identification and measurement of all relevant amounts.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Goodwill|Replace with acquisition goodwill less impairment|Parent's investment is eliminated|
|Investment in subsidiary|Eliminate in full|Replaced by consolidated net assets and goodwill|
|NCI|Recognise acquisition NCI plus subsequent movements|External ownership|
|[[Group Accounting|Group]] RE|Include parent share of post-acquisition adjusted profits|Not pre-acquisition profits|

**Variations:**

- **Full goodwill:** NCI at fair value; goodwill includes parent and NCI portions.
    
- **Partial goodwill:** NCI at proportionate share of identifiable net assets; goodwill represents parent portion only.
    
- **Bargain purchase:** reassess all measurements, then recognise remaining excess in P&L.
    
- **Common-control combination:** IFRS 3 acquisition method does not apply to a business combination under common control; the applicable accounting policy must be determined under IAS 8 because IFRS 3 excludes it.
    
- **Measurement period:** provisional acquisition-date amounts can be retrospectively adjusted for new information about facts and circumstances existing at acquisition, for up to one year after acquisition.
    

**Trap:** Do not recalculate goodwill when the parent later buys or sells shares but retains control. The original acquisition goodwill remains, subject to impairment and any relevant foreign exchange translation.

IFRS 3 Business Combinations+1

### **1.5 Bargain purchase — IFRS 3**

**Recognition:** The acquirer’s interest in net identifiable assets exceeds consideration, NCI and any previously held interest.

**Calculation:**

$$
\text{Bargain gain}=\text{FV net assets}- (\text{consideration}+\text{NCI}+\text{previous interest})
$$

Example: net assets $500m; consideration $350m; NCI $100m; no previous interest.

$$
500-(350+100)=50m
$$

**Treatment:** Reassess acquisition-date identification and measurement, including consideration, NCI, previous interest and identifiable net assets. Recognise any remaining $50m gain immediately in P&L.

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Goodwill|Nil|No positive goodwill|
|P&L gain|+50|Bargain purchase gain|
|Group RE|Increase through current-year profit|Gain attributable to parent, subject to acquisition facts|

**Trap:** Do not automatically recognise a bargain gain merely because the first calculation is negative. IFRS 3 requires reassessment first.

### **1.6 Step acquisition — IFRS 3 / IFRS 10**

**Recognition:** An existing investment becomes a subsidiary because further shares are acquired or other rights give the investor control. Kaplan's step-acquisition questions include associate-to-subsidiary and financial-asset-to-subsidiary transitions.

study text.pdf

AF SBR Kaplan Kit 2027.pdf

**Calculation:**

Example: existing 30% associate carrying amount $120m; its acquisition-date FV is $150m. Further 50% acquired for $300m. NCI FV $120m. Net identifiable assets FV $500m.

1. Remeasure previous 30% interest: $150-120=30m$ gain.
    
2. Goodwill: $150+300+120-500=70m$.
    

**Treatment:**

- Remeasure previously held interest to acquisition-date fair value.
    
- Recognise gain/loss in P&L, subject to applicable recycling of amounts previously recognised in OCI.
    
- Derecognise the old associate/financial-asset carrying amount.
    
- Include FV of old holding and new consideration in goodwill.
    
- Consolidate subsidiary from the date control is obtained; do not consolidate it line by line before that date.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Associate/financial asset|Eliminate old carrying amount|Previous classification ends|
|Investment/remeasurement gain|Replace with FV|Remeasure at control date|
|Goodwill|+70|New acquisition calculation|
|P&L gain|+30|Remeasurement gain|
|Subsidiary assets/liabilities|Consolidate from control date|Control begins|
|Pre-control results|Equity-account only if associate|No line-by-line consolidation|

**Trap:** Use the fair value of the previously held interest, not its old carrying amount, in goodwill. Do not consolidate the pre-control period as if it were already a subsidiary.

### **1.7 Acquisition date and post-acquisition period**

**Recognition:** The subsidiary is acquired part-way through the reporting period.

**Calculation:** If control begins on 1 October and the reporting year ends 31 March, consolidate six months of income and expenses. For time-based profit allocation, use actual monthly results where provided; otherwise time-apportion only if reasonable.

Example: subsidiary profit for year $120m; acquired 1 October; year-end 31 March; post-acquisition period six months.

$$
\text{Post-acquisition profit}=120\times6/12=60m
$$

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|[[IFRS 15 - Revenue from Contracts with Customers]]/expenses|Include post-acquisition period only|Consolidation starts on control date|
|Group RE|Include parent share of post-acquisition adjusted profit|Acquisition-date profits excluded|
|NCI|Include NCI share of post-acquisition adjusted profit|NCI only participates during ownership period|

**Trap:** Do not time-apportion automatically where profit is seasonal, uneven, or actual monthly figures are available.

### **1.8 Goodwill impairment — IAS 36**

**Recognition:** Annual impairment test, impairment indicator, adverse trading results, loss of major customer, restructuring or decline in recoverable amount.

**Calculation:**

$$
\text{Impairment}=\text{CGU carrying amount}-\text{recoverable amount}
$$

Recoverable amount is the higher of value in use and fair value less costs of disposal.

Example: CGU carrying amount $1,000m; recoverable amount $900m; goodwill $150m.

$$
\text{Impairment}=100m
$$

Allocate first to goodwill: goodwill becomes $50m.

**NCI variation:**

If NCI was measured at fair value, recognised goodwill is full goodwill. The $100m impairment is allocated between parent and NCI according to their interests, subject to the CGU allocation facts.

If NCI was measured proportionately, goodwill is partial. Gross up recognised goodwill for impairment testing:

$$
\text{Notional full goodwill}= \frac{\text{recognised goodwill}}{\text{parent ownership}}
$$

Example: parent 80%; partial goodwill $80m; notional full goodwill $80/80\%=100m$. If full notional goodwill impairment is $20m, only the recognised parent goodwill impairment is recognised in the consolidated accounts: $20\times80\%=16m$.

**Treatment:**

- Dr impairment expense; Cr goodwill.
    
- Goodwill impairment is not reversed.
    
- Once goodwill is reduced to zero, remaining CGU impairment is allocated pro rata to other assets, subject to individual asset floors and IAS 36 limits.
    
- Impairment of a revalued asset is treated as a revaluation decrease to the extent required by the relevant revaluation standard.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Goodwill|− impairment|Reduce asset|
|Operating expenses/impairment|− impairment|P&L charge|
|Group RE|− parent share|Parent allocation|
|NCI|− NCI share, where recognised|NCI allocation|
|Future depreciation|Recalculate|Lower asset carrying amount|

**Trap:** Partial goodwill is grossed up for the impairment test, but the NCI portion of goodwill impairment is not recognised as a reduction of NCI because that goodwill was never recognised.

IAS 36 Impairment of Assets+1

## **2. Consolidation and ownership — IFRS 10**

### **2.1 Line-by-line consolidation**

**Recognition:** The parent controls the investee. Control requires power over relevant activities, exposure or rights to variable returns, and ability to use power to affect those returns.

**Treatment:**

- Add 100% of the subsidiary's assets, liabilities, income and expenses from the control date, even if the parent owns less than 100%.
    
- Eliminate the parent’s investment in the subsidiary against the parent’s share of the subsidiary's acquisition-date equity, applying the goodwill calculation.
    
- Present NCI separately within consolidated equity.
    
- Eliminate intragroup transactions and balances in full.
    
- Consolidate only until the date control is lost.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Assets and liabilities|Add 100% of subsidiary balances|Control, not ownership percentage, determines consolidation|
|Revenue and expenses|Add 100% post-acquisition results|Line-by-line consolidation|
|Investment in subsidiary|Eliminate 100%|Replaced by underlying net assets and goodwill|
|Subsidiary share capital|Eliminate 100%|Only parent share capital appears|
|Subsidiary pre-acquisition reserves|Eliminate 100%|Included in acquisition net assets|
|NCI|Recognise separately|External equity interest|

**Trap:** Never multiply a subsidiary's assets and liabilities by the parent’s ownership percentage. Ownership percentage is used for profit attribution and NCI, not for proportionate consolidation of a controlled subsidiary.

### **2.2 Group retained earnings**

**Recognition:** The question requires consolidated reserves or group retained earnings at the reporting date.

**Calculation:**

$$
\begin{aligned} \text{Group RE}={}&\text{Parent RE}\\ &+\text{Parent share of subsidiary post-acquisition adjusted RE}\\ &+\text{Parent share of associate post-acquisition adjusted profit}\\ &-\text{parent-attributable impairments and adjustments}\\ &\pm\text{other parent-attributable consolidation movements} \end{aligned}
$$

Example: parent RE $500m; subsidiary post-acquisition adjusted profits $100m; parent owns 80%; associate post-acquisition adjusted profits $40m; parent owns 30%; parent share of goodwill impairment $12m.

$$
500+(100\times80\%)+(40\times30\%)-12 =\boxed{580m}
$$

**Treatment:** Exclude subsidiary pre-acquisition profits because they are reflected in acquisition-date net assets and goodwill. Include only post-acquisition movements attributable to the parent. Include relevant OCI reserve movements in the appropriate reserve, not automatically in retained earnings.

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Group RE|Replace draft figure with calculated amount|Parent RE plus group share of post-acquisition movements|
|Subsidiary pre-acquisition reserves|Eliminate|Included in goodwill|
|Subsidiary post-acquisition reserves|Add parent share|Group's share of earned profits/reserves|
|Associate investment/profit|Add parent share of associate movement|Equity method|
|OCI reserves|Separate calculation|Do not mix with retained earnings|

**Trap:** Adjust subsidiary post-acquisition profits for acquisition FV depreciation, amortisation, impairment and upstream/downstream PURP before applying ownership percentages.

### **2.3 Non-controlling interest**

**Recognition:** A subsidiary is not wholly owned, or ownership percentages change during the year.

**Calculation:**

$$
\begin{aligned} \text{Closing NCI}={}&\text{NCI at acquisition}\\ &+\text{NCI share of post-acquisition profit}\\ &+\text{NCI share of post-acquisition OCI}\\ &-\text{NCI share of dividends}\\ &-\text{NCI share of impairment}\\ &\pm\text{ownership changes without loss of control} \end{aligned}
$$

Example: acquisition NCI $150m; post-acquisition profit $80m; OCI gain $10m; dividends $5m; impairment allocated to NCI $8m.

$$
150+(80\times20\%)+(10\times20\%)-5-8 =\boxed{155m}
$$

**Treatment:**

- NCI share of subsidiary profit and total comprehensive income is allocated even if it produces a deficit NCI balance.
    
- NCI share of subsidiary OCI goes to NCI, not group retained earnings.
    
- NCI dividends reduce NCI and cash, not group P&L.
    
- Under full goodwill, NCI includes goodwill at acquisition; under partial goodwill, it does not.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|NCI|Replace with closing NCI calculation|Acquisition amount plus subsequent movements|
|Profit attributable to NCI|Deduct from group profit attribution|External shareholders' share|
|OCI attributable to NCI|Allocate separately|NCI share of comprehensive income|
|Cash/dividends payable|Reduce for dividends paid|Distribution to NCI|

**Trap:** NCI is not simply the NCI percentage multiplied by closing net assets if goodwill, acquisition FV adjustments, impairment, OCI, ownership changes or dividends are present.

### **2.4 Changes in ownership without loss of control**

**Recognition:** Parent buys or sells shares in a subsidiary but retains control.

**Calculation:** Compare consideration paid/received with the adjustment to NCI. The difference is recognised directly in equity attributable to owners of the parent.

Example: parent sells 10% but retains control. Cash proceeds $50m; NCI carrying amount increases by $42m.

$$
\text{Equity gain}=50-42=8m
$$

**Treatment:**

- No gain or loss in consolidated P&L.
    
- Do not remeasure subsidiary assets/liabilities or goodwill.
    
- Adjust NCI to reflect its revised ownership.
    
- Record the balancing amount directly in parent equity.
    
- If cash is received/paid, IAS 7 classifies the cash flow as financing.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|NCI|Increase/decrease|Revised ownership share|
|Parent equity|Balancing adjustment|Equity transaction|
|Cash|+/− consideration|Actual cash received/paid|
|P&L disposal gain|Nil|Control retained|
|Goodwill|No recalculation|Original acquisition goodwill remains|

**Trap:** A sale of shares does not automatically create a disposal gain. First establish whether control has been lost.

### **2.5 Loss of control — disposal of subsidiary**

**Recognition:** Parent sells shares or otherwise loses control. A retained interest may become an associate, joint venture or financial asset.

**Calculation:**

$$
\begin{aligned} \text{Disposal gain/loss}={}&\text{consideration received}\\ &+\text{FV of retained interest}\\ &+\text{carrying amount of NCI}\\ &-\text{carrying amount of subsidiary net assets}\\ &-\text{goodwill} \end{aligned}
$$

Example: cash proceeds $140m; retained interest FV $60m; NCI $40m; net assets $180m; goodwill $20m.

$$
140+60+40-180-20=\boxed{40m\ gain}
$$

**Treatment:**

- Derecognise all subsidiary assets and liabilities, including goodwill.
    
- Derecognise NCI.
    
- Recognise consideration received.
    
- Remeasure retained investment to fair value at loss-of-control date.
    
- Recognise gain/loss in P&L.
    
- Reclassify or transfer accumulated OCI as if the related assets/liabilities had been disposed of, applying the relevant standard. Foreign-operation CTA is generally recycled on loss of control.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Subsidiary assets/liabilities|Eliminate 100%|Entity leaves group|
|Goodwill|Eliminate|No longer a subsidiary|
|NCI|Eliminate|No longer an external interest in a consolidated subsidiary|
|Cash/receivable|+ consideration|Disposal proceeds|
|Retained investment|Recognise at FV|New classification|
|P&L gain/loss|Recognise balancing amount|Loss of control|
|OCI reserves|Reclassify/transfer as required|Disposal accounting|

**Variations:** If the retained interest gives significant influence, apply IAS 28 from the loss-of-control date. If it does not, apply IFRS 9. If the disposal is a partial disposal of a foreign operation but control is retained, do not recycle the entire cumulative CTA; reattribute the appropriate portion to NCI.

**Trap:** Use the fair value of the retained investment, not its old carrying amount. Include NCI in the disposal calculation with the correct sign.

accaglobal.com+1

## **3. Intra-group adjustments — IFRS 10 / IAS 12**

### **3.1 Eliminate intra-group sales and purchases**

**Recognition:** Parent and subsidiary, or two subsidiaries, traded during the period.

**Calculation:** Eliminate the full internal sale regardless of whether the goods remain in inventory.

Example: parent sells goods to subsidiary for $100m. The subsidiary has sold $70m externally and holds $30m at year-end.

**Treatment:**

- Dr revenue $100m.
    
- Cr cost of sales $100m.
    
- This eliminates the internal sale/purchase.
    
- Separately calculate PURP on the $30m closing inventory.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Revenue|−100|Remove internal revenue|
|Cost of sales|−100|Remove internal purchase|
|Inventory|Separate PURP adjustment|Remove unrealised margin|
|Cash/receivables/payables|Eliminate outstanding balances|Group cannot owe itself|

**Trap:** Elimination of internal sales is required even if all goods have been sold externally. PURP is a separate adjustment and only applies to goods/assets still held within the group or otherwise not realised externally.

### **3.2 Inventory PURP — downstream and upstream**

**Recognition:** Inventory sold within the group remains unsold outside the group at the reporting date.

**Calculation:**

If profit is a percentage of selling price:

$$
PURP=\text{closing inventory at transfer price}\times\text{profit margin}
$$

If markup is a percentage of cost:

$$
PURP=\text{closing inventory at transfer price}\times \frac{\text{markup}}{100+\text{markup}}
$$

Example: seller transfers goods for $120m; original cost $90m; all goods remain in inventory.

$$
PURP=120-90=\boxed{30m}
$$

If closing inventory is only $48m at transfer price:

$$
PURP=48\times\frac{30}{120}=12m
$$

**Treatment:**

- Dr cost of sales; Cr inventory for PURP.
    
- Eliminate the seller's unrealised profit.
    
- Recognise a DTA if the tax base of the buyer's inventory exceeds the reduced consolidated carrying amount and DTA recognition criteria are met.
    

**Downstream:** Parent sells to subsidiary. Reduce group retained earnings for the parent's unrealised profit. NCI is not adjusted for the PURP itself because the seller is the parent.

**Upstream:** Subsidiary sells to parent. Reduce the subsidiary's adjusted post-acquisition profit before calculating parent/NCI shares. The PURP therefore affects both group retained earnings and NCI in their respective ownership proportions.

Example: subsidiary (80%-owned) sells goods to parent for $120m; cost $90m; all remain unsold; tax rate 25%.

- PURP = $30m.
    
- DTA = $30m × 25% = $7.5m.
    
- Net reduction in consolidated profit = $22.5m.
    
- Parent share = $18m; NCI share = $4.5m.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Inventory|−30|Remove unrealised profit|
|Cost of sales|+30 expense|Reduce group profit|
|DTA|+7.5|Deductible temporary difference|
|Group RE|−18|Parent share of net adjustment|
|NCI|−4.5|Subsidiary seller's NCI share|

**Variations:**

- If goods are fully sold externally before year-end, no closing inventory PURP remains.
    
- If only some goods remain, calculate PURP only on closing unsold goods.
    
- If goods are sold at a loss, assess whether the loss indicates impairment; do not automatically eliminate a genuine impairment loss.
    
- If the inventory is held by the seller rather than buyer, identify which entity's tax base and tax rate apply to the consolidation difference.
    
- If the transfer price is not stated, derive profit from cost/markup or selling margin.
    

**Trap:** Do not apply the seller's markup percentage directly to the transfer price. A 25% markup on cost is a 20% margin on selling price.

### **3.3 Inventory PURP with tax — IAS 12**

**Recognition:** Consolidation eliminates profit, reducing inventory carrying amount below the buyer's tax base.

**Calculation:**

$$
DTA=(\text{tax base}-\text{consolidated carrying amount})\times\text{buyer tax rate}
$$

Example: inventory tax base $120m; consolidated carrying amount after PURP $90m; buyer's tax rate 25%.

$$
DTA=(120-90)\times25\%=7.5m
$$

**Treatment:** Dr DTA $7.5m; Cr tax expense/tax benefit $7.5m, subject to the specific circumstances and recoverability.

**Allocation:** Tax benefit is recognised in the same statement component as the related transaction. If the PURP adjustment reduces P&L, its tax effect normally affects tax expense in P&L.

**Trap:** The DTA is based on the tax base in the entity holding the inventory, not automatically the seller's tax rate.

### **3.4 Non-current asset PURP**

**Recognition:** A group entity sells PPE or an intangible asset to another group entity at a profit and the asset remains within the group.

**Calculation:**

Example: parent sells machinery to subsidiary for $150m. Carrying amount immediately before sale $100m. Remaining useful life five years. No residual value.

- Unrealised gain = $50m.
    
- Excess annual depreciation charged by buyer = $150/5-100/5=10m$.
    
- After one year, remaining unrealised gain = $50-10=40m$.
    

**Treatment:**

At transfer date:

- Dr gain on disposal/retained earnings $50m.
    
- Cr PPE $50m.
    

For subsequent excess depreciation:

- Dr PPE $10m.
    
- Cr depreciation expense $10m.
    

This restores the asset and depreciation to the amount that would have been recognised had the group never sold the asset.

**Spreadsheet impact after one year:**

|Line item|Adjustment|Reason|
|---|---|---|
|PPE|−40 net|Eliminate remaining unrealised gain|
|Depreciation expense|−10|Reverse excess depreciation|
|Group RE|−40 before tax and allocation|Remaining unrealised gain|
|Tax|Calculate temporary difference|Tax base may differ from group carrying amount|

**Variations:**

- If the subsidiary sells to the parent, the adjustment is upstream and affects subsidiary post-acquisition profit/NCI.
    
- If the parent sells to the subsidiary, it is downstream and affects parent group RE only.
    
- If asset is sold externally, the remaining PURP is realised; reverse the remaining consolidation adjustment.
    
- If the transfer produces a loss, assess impairment. Do not restore the asset above recoverable amount.
    

**Trap:** Do not eliminate the original gain and forget to reverse excess depreciation in later years.

### **3.5 Intra-group balances and cash in transit**

**Recognition:** Parent receivables do not equal subsidiary payables, or the question identifies cash/goods in transit, timing differences or unpresented cheques.

**Calculation:** Reconcile balances before eliminating them.

Example: parent records receivable $50m; subsidiary records payable $45m; $5m cash in transit was sent by subsidiary but not received by parent.

- Increase consolidated cash by $5m.
    
- Reduce receivables by $5m.
    
- Payables and receivables then agree at $45m and can be eliminated.
    

**Treatment:**

- Eliminate matching receivable/payable in full.
    
- Recognise cash in transit in cash and reduce the corresponding intercompany balance.
    
- For goods in transit, include inventory and eliminate the matching payable/receivable; consider any internal profit included in the inventory.
    
- Unpresented cheques are treated consistently with the actual cash position and corresponding intercompany balance.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Receivables|−45 after reconciliation|Eliminate internal balance|
|Payables|−45|Eliminate internal balance|
|Cash|+5|Recognise cash in transit|
|Inventory|+ goods in transit, if omitted|Recognise goods controlled by group|
|PURP|− internal profit in transit|Remove unrealised profit|

**Trap:** Never eliminate mismatched balances without first identifying the reason for the difference.

### **3.6 Intra-group loans and interest**

**Recognition:** One group company has lent to another or charged interest/management fees.

**Treatment:**

- Eliminate intercompany loan receivable against loan payable.
    
- Eliminate accrued interest receivable against interest payable.
    
- Eliminate interest income against finance costs.
    
- Eliminate internal management fees against the corresponding expense/income.
    
- External bank interest remains in group P&L.
    
- Foreign-currency monetary balances may create exchange differences even though the intercompany balances are eliminated.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Loan receivable|− full internal balance|Eliminate|
|Loan payable|− full internal balance|Eliminate|
|Interest income|− internal amount|Eliminate internal income|
|Finance costs|+ internal amount|Remove internal expense|
|Accrued interest receivable/payable|Eliminate matching balances|Internal balance|
|FX gain/loss|Retain where applicable|Currency exposure may remain|

**Trap:** An intercompany monetary balance is eliminated, but a foreign exchange difference on a monetary item forming part of a net investment in a foreign operation may be recognised in consolidated OCI rather than simply eliminated.

Issued IFRS Standards+1

### **3.7 Intra-group dividends**

**Recognition:** Subsidiary declares or pays dividends to the parent or NCI.

**Treatment:**

- Eliminate dividend income recognised by parent from subsidiary against the subsidiary's distribution.
    
- Parent's share of subsidiary dividend is not group income.
    
- Dividend paid to NCI is an external distribution: reduce cash and NCI.
    
- Unpaid dividends create intercompany receivable/payable balances that are eliminated.
    
- Dividends received from an associate reduce the associate investment under the equity method, not equity-accounted profit.
    

**Trap:** Do not add a subsidiary dividend to group profit after already including the subsidiary's post-acquisition profit.

## **4. Associates — IAS 28**

### **4.1 Initial recognition and goodwill within associate investment**

**Recognition:** Significant influence exists, commonly indicated by 20% or more voting power, board representation, participation in policy decisions or material transactions. The 20% presumption can be rebutted by evidence.

**Calculation:**

$$
\text{Investment at acquisition}=\text{cost}
$$

The investor's share of identifiable net assets is compared with cost. Any goodwill is included within the investment carrying amount and is not shown separately.

Example: cost $100m; investor's 30% share of identifiable net assets FV $90m.

$$
\text{Embedded goodwill}=100-90=10m
$$

**Treatment:** Apply the equity method from the date significant influence begins. Do not consolidate the associate's individual assets, liabilities, revenue or expenses line by line.

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Investment in associate|Recognise cost|Single-line asset|
|Goodwill|No separate line|Embedded in investment|
|Associate assets/liabilities|No line-by-line addition|Equity method, not consolidation|

**Trap:** Do not calculate or present associate goodwill as a separate consolidated SOFP asset.

### **4.2 Share of post-acquisition profit**

**Recognition:** Associate reports profit after the investor acquired significant influence.

**Calculation:**

$$
\text{Share of profit}= \text{associate adjusted post-acquisition profit}\times\text{ownership \%}
$$

Example: associate profit after acquisition $40m; investor owns 30%.

$$
40\times30\%=12m
$$

If the associate's profit includes an acquisition-date FV uplift requiring extra depreciation of $4m, adjusted profit is $36m:

$$
36\times30\%=10.8m
$$

**Treatment:**

- Dr investment in associate.
    
- Cr share of profit of associate in consolidated P&L.
    
- Adjust for acquisition-date FV depreciation/amortisation, impairment and uniform accounting policies before applying the ownership percentage.
    
- Use the group's share of profit after tax as the single-line equity-accounted result, unless the question's presentation requires otherwise.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Investment in associate|+10.8|Share of adjusted profit|
|Share of associate profit|+10.8|Equity-accounted result|
|Group RE|+10.8 through profit|Investor's share|

**Trap:** Do not consolidate the associate's revenue or expenses line by line. Do not use the full-year profit if significant influence began part-way through the year.

### **4.3 Dividends from associate**

**Recognition:** Associate pays or declares a dividend to the investor.

**Calculation:** Dividend received is not additional equity-method profit.

Example: associate pays $5m dividend; investor owns 30%.

$$
\text{Reduction in investment}=5\times30\%=1.5m
$$

**Treatment:** Dr cash/receivable $1.5m; Cr investment in associate $1.5m.

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Investment in associate|−1.5|Return of investment under equity method|
|Cash/receivable|+1.5|Dividend received/receivable|
|Share of associate profit|Nil|Already recognised through equity method|

**Trap:** Do not recognise dividends as investment income in consolidated P&L while also applying the equity method.

### **4.4 Associate investment carrying amount**

**Recognition:** Closing consolidated SOFP requires the investment balance.

**Calculation:**

$$
\begin{aligned} \text{Closing investment}={}&\text{cost}\\ &+\text{share of post-acquisition profit}\\ &+\text{share of post-acquisition OCI}\\ &-\text{dividends received}\\ &-\text{impairment}\\ &-\text{unrealised profit elimination} \end{aligned}
$$

Example: cost $100m; share of profit $12m; share of OCI $3m; dividends $2m; impairment $5m.

$$
100+12+3-2-5=\boxed{108m}
$$

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Investment in associate|Replace with 108|Equity-method carrying amount|
|Share of associate profit|+12|P&L|
|OCI reserve|+3|Investor's share of associate OCI|
|Cash/receivable|+2|Dividend|
|Group RE|−5|Impairment, subject to allocation|

### **4.5 Associate losses and impairment**

**Recognition:** Associate reports losses, or impairment indicators exist.

**Treatment:**

- Recognise investor's share of losses until the investor's interest is reduced to zero.
    
- The interest includes the equity-accounted investment and long-term interests that, in substance, form part of the net investment.
    
- Recognise further losses only where the investor has legal/constructive obligations or has made payments on behalf of the associate.
    
- Resume recognising profits only after the investor's share of profits equals the unrecognised share of losses.
    
- After applying the equity method, assess the entire net investment for impairment under IAS 36; embedded goodwill is not tested separately.
    

**Trap:** Do not recognise unlimited associate losses by simply multiplying every future loss by the ownership percentage.

### **4.6 Unrealised profits with associates**

**Recognition:** Investor and associate trade assets with one another, and the asset remains within either entity at reporting date.

**Calculation:**

$$
\text{Elimination}=\text{unrealised profit}\times\text{investor's ownership \%}
$$

Example: investor owns 30%; associate sells inventory to investor at a profit of $20m; all inventory remains unsold externally.

$$
20\times30\%=6m
$$

**Treatment:**

- Eliminate only the investor's share of the unrealised profit.
    
- For upstream transactions (associate sells to investor), reduce share of associate profit and investment.
    
- For downstream transactions (investor sells to associate), reduce investor's own profit and the relevant asset.
    
- The elimination is not a 100% subsidiary-style elimination.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Investment in associate/share of profit|−6 for upstream|Remove investor's share of unrealised associate profit|
|Inventory|−6|Remove unrealised profit|
|Investor's own profit/asset|−6 for downstream|Remove investor's share|
|NCI|No automatic subsidiary-style allocation|Associate is not consolidated line by line|

**Trap:** Do not eliminate 100% of an associate transaction's unrealised profit.

mca.gov.in+2

## **5. Foreign subsidiaries — IAS 21**

### **5.1 Identify functional currency and translate the subsidiary**

**Recognition:** Subsidiary's functional currency differs from the group's presentation currency.

**Calculation and rates:**

|Item|Exchange rate|
|---|---|
|Assets and liabilities|Closing rate|
|Income and expenses|Transaction-date rates; average rate only if it reasonably approximates actual rates|
|Share capital and acquisition-date equity|Historical rate|
|Acquisition-date net assets|Acquisition-date rate|
|Goodwill and acquisition FV adjustments|Treat as assets/liabilities of foreign operation; closing rate at reporting date|
|Exchange difference|OCI and foreign currency translation reserve (FCTR)|

Example: foreign subsidiary reports PPE 1,000 FC; closing rate is 2 FC per $1.

$$
PPE=1,000/2=\$500
$$

If the rate changes to 2.5 FC per $1 at year-end, the same foreign PPE translates to $400. The translation effect forms part of the overall foreign-operation exchange difference, not an isolated P&L loss on the PPE.

**Treatment:**

- Translate the foreign operation's assets/liabilities at closing rate.
    
- Translate income/expenses at transaction rates or a reasonable average.
    
- Recognise resulting translation differences in OCI.
    
- Accumulate parent-attributable translation differences in FCTR.
    
- Allocate NCI-attributable translation differences to NCI.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Foreign subsidiary assets/liabilities|Replace with closing-rate translated amounts|IAS 21|
|Foreign subsidiary income/expenses|Replace with transaction/average-rate amounts|IAS 21|
|OCI|Translation gain/loss|Balancing translation difference|
|FCTR|Accumulate parent share|Group equity reserve|
|NCI|Include NCI share of CTA|External ownership|

**Trap:** An average rate is a practical approximation, not a mandatory rate. Do not use it if exchange rates fluctuate significantly.

### **5.2 Foreign subsidiary FCTR calculation**

**Recognition:** Opening net assets, current-year profit and closing net assets translate at different rates.

**Calculation:**

$$
\begin{aligned} \text{Closing net assets at closing rate}\\ -\text{Opening net assets at opening rate}\\ -\text{Current-year profit at average/actual rate}\\ -\text{dividends and other movements at relevant rates}\\ =\text{current-year translation difference} \end{aligned}
$$

Example (foreign currency units):

|Item|FC|Rate FC/$|$|
|---|---|---|---|
|Opening net assets|500|5|100|
|Current-year profit|100|4|25|
|Closing net assets|650|3.5|185.7|

Assume no dividends or other movements.

$$
FCTR=185.7-100-25=\boxed{60.7\ gain}
$$

**Allocation:** If parent owns 80%, parent FCTR gain = $48.6m; NCI share = $12.1m.

**Trap:** Calculate the translation difference after translating each movement at its appropriate rate. Do not translate the entire movement in net assets at one closing rate.

### **5.3 Foreign goodwill and acquisition FV adjustments**

**Recognition:** A foreign subsidiary has goodwill or acquisition FV adjustments.

**Calculation:**

Example: goodwill at acquisition FC 100; acquisition rate 5 FC/$; impairment during year FC 10 at rate 4 FC/$; closing rate 3.5 FC/$.

1. Acquisition goodwill in presentation currency: $100/5=20$.
    
2. Impairment translated at date/average rate: $10/4=2.5$.
    
3. Closing goodwill in foreign currency: $90$.
    
4. Closing goodwill in presentation currency: $90/3.5=25.7$.
    
5. Translation gain: $25.7-(20-2.5)=8.2$.
    

**Treatment:**

- Goodwill is initially calculated in the foreign subsidiary's functional currency.
    
- Translate acquisition goodwill at acquisition-date rate for initial recognition.
    
- Translate impairment at the rate on the impairment date or a reasonable average.
    
- Translate closing goodwill at the closing rate.
    
- The balancing exchange difference goes to OCI/FCTR.
    
- Acquisition FV adjustments are treated in the same way as assets/liabilities of the foreign operation.
    

**Allocation:**

- Full goodwill (NCI FV method): translation differences allocated between parent and NCI.
    
- Partial goodwill (proportionate NCI method): goodwill is recognised only for parent; goodwill translation difference is attributable to parent.
    
- Translation differences on the subsidiary's net assets are still allocated between parent and NCI.
    

**Trap:** Do not translate foreign goodwill only at the acquisition rate and leave it unchanged at year-end.

AF SBR Kaplan Kit 2027.pdf

AF SBR Kaplan Kit 2027.pdf

study text.pdf

Issued IFRS Standards+1

### **5.4 Foreign-currency monetary items and intragroup loans**

**Recognition:** A foreign-currency receivable, payable or loan exists in an entity's functional currency.

**Treatment:**

- Initially recognise using spot rate on transaction date.
    
- Retranslate monetary items at closing rate.
    
- Exchange differences generally go to P&L.
    
- A monetary item forming part of the reporting entity's net investment in a foreign operation: exchange differences go to OCI in consolidated financial statements and are recycled on disposal of the net investment.
    
- Non-monetary historical-cost items remain at historical rate; non-monetary fair-value items use the rate at the date fair value was measured.
    

**Trap:** Eliminating an intragroup loan does not eliminate the currency risk represented by a monetary item that forms part of the net investment.

### **5.5 Disposal of foreign subsidiary and recycling**

**Recognition:** Control over a foreign operation is lost.

**Treatment:**

- Reclassify cumulative FCTR relating to the foreign operation from equity to P&L on disposal, subject to IAS 21's rules.
    
- Allocate the cumulative reserve between parent and NCI before disposal.
    
- On partial disposal without loss of control, reattribute the relevant proportion to NCI; do not recycle it to P&L.
    
- A disposal of an associate/foreign operation requires applying the relevant partial-disposal rules; do not automatically recycle the entire reserve if only a portion of the interest is disposed of.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|FCTR|Remove/reclassify relevant cumulative balance|Disposal|
|P&L disposal gain/loss|Include recycled amount where required|OCI recycling|
|NCI|Derecognise on loss of control|Subsidiary leaves group|
|Retained interest|Recognise at FV|New classification|

**Trap:** Held-for-sale classification alone is not a disposal and does not trigger recycling. Kaplan's foreign-operation material explicitly distinguishes held-for-sale classification from actual disposal.

AF SBR Kaplan Kit 2027.pdf

Issued IFRS Standards+1

## **6. Financial instruments — IFRS 9**

### **6.1 Classification of financial assets**

**Recognition:** Question describes contractual cash flows, business model, investment in bonds, shares, derivatives or trading instruments.

|Classification|Conditions|Subsequent measurement|
|---|---|---|
|Amortised cost|Hold to collect + SPPI|EIR less impairment|
|Debt FVOCI|Hold to collect and sell + SPPI|FV; EIR and ECL in P&L; FV movements in OCI|
|FVTPL|Fails AC/FVOCI tests, trading, derivative, or valid fair-value designation|FV movements in P&L|
|Equity FVOCI|Irrevocable election at initial recognition for eligible non-trading equity investment|FV movements in OCI; no recycling to P&L|

SPPI means contractual cash flows are solely payments of principal and interest on the principal outstanding.

**Trap:** Equity investments do not qualify for amortised cost or debt FVOCI. The equity FVOCI election is not available for an equity investment held for trading.

### **6.2 Amortised cost and effective interest rate**

**Recognition:** Bond/loan is held to collect and meets SPPI.

**Calculation:**

$$
\text{Closing gross carrying amount}= \text{opening gross amount} +\text{EIR interest} -\text{cash received}
$$

Example: bond purchased for $960 including directly attributable transaction costs; coupon 5%; EIR 7%; year-end coupon received $50.

$$
\text{EIR interest}=960\times7\%=67.2
$$

$$
\text{Closing gross carrying amount}=960+67.2-50=\boxed{977.2}
$$

**Treatment:**

- Initial recognition at fair value plus directly attributable transaction costs for an asset not at FVTPL.
    
- Recognise EIR interest in P&L.
    
- Reduce carrying amount by cash coupon received.
    
- Recognise ECL separately as loss allowance.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Financial asset|+17.2 before ECL|EIR exceeds coupon|
|Finance/investment income|+67.2|Effective interest|
|Cash|+50|Coupon received|
|Impairment expense|− ECL|Expected credit loss|
|Loss allowance|+ ECL|Reduce net asset|

**Trap:** Use EIR, not coupon rate, to calculate finance income.

### **6.3 Expected credit losses — ECL**

**Recognition:** Debt asset at amortised cost or debt FVOCI; credit risk has increased, or the instrument is newly recognised and subject to 12-month ECL.

**Calculation:**

$$
ECL=\text{present value of contractual cash shortfalls, probability-weighted}
$$

- Stage 1: 12-month ECL if credit risk has not increased significantly since initial recognition.
    
- Stage 2: lifetime ECL if credit risk has increased significantly.
    
- Stage 3: lifetime ECL for credit-impaired assets; interest calculated on net carrying amount.
    
- Trade receivables and contract assets under the simplified approach generally use lifetime ECL.
    

Example: gross receivable $100m; expected cash shortfall $20m; probability 50%; no material discounting.

$$
ECL=20\times50\%=\boxed{10m}
$$

**Treatment:**

- Dr impairment loss $10m; Cr loss allowance $10m.
    
- For amortised-cost assets, loss allowance reduces the net carrying amount.
    
- For debt FVOCI, asset remains at fair value; ECL is recognised in P&L with the corresponding amount in OCI, rather than deducting the allowance from the FV asset.
    
- No ECL allowance on equity FVOCI investments.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Receivables/AC asset|−10 net|Loss allowance|
|Impairment expense|−10|P&L|
|Debt FVOCI asset|No deduction for ECL from FV carrying amount|Remains at fair value|
|OCI|ECL-related offset for debt FVOCI|Preserve FV measurement|

**Trap:** Do not deduct an ECL allowance from a debt FVOCI asset's fair-value carrying amount.

AF SBR Kaplan Kit 2027.pdf

EUR-Lex+1

### **6.4 FVTPL and debt FVOCI**

**FVTPL recognition:** Financial asset is held for trading, fails SPPI/business-model criteria, is a derivative, or is validly designated at FVTPL.

- Initial transaction costs are expensed.
    
- All subsequent fair-value changes go to P&L.
    
- No separate ECL allowance.
    

**Debt FVOCI recognition:** Debt asset meets hold-to-collect-and-sell and SPPI.

- Initial fair value plus transaction costs.
    
- EIR interest and ECL in P&L.
    
- Fair-value movement in OCI.
    
- On derecognition, accumulated OCI is recycled to P&L.
    

Example: debt FVOCI asset carrying value before remeasurement $100m; closing FV $94m; loss $6m; ECL $2m.

- P&L impairment expense $2m.
    
- Remaining FV loss effect in OCI is adjusted so the asset is presented at $94m.
    
- On sale, recycle cumulative debt FVOCI reserve to P&L.
    

**Trap:** Do not treat debt FVOCI like equity FVOCI. Debt FVOCI reserve is recycled on disposal; equity FVOCI reserve is not.

### **6.5 Equity FVOCI**

**Recognition:** Eligible equity investment not held for trading; irrevocable FVOCI election made at initial recognition.

**Treatment:**

- Fair-value changes go to OCI.
    
- Dividends go to P&L unless they clearly represent recovery of part of the investment cost.
    
- No ECL.
    
- No recycling of cumulative gains/losses to P&L on disposal; transfer within equity is permitted.
    

**Trap:** Do not recycle equity FVOCI gains into disposal profit.

### **6.6 Financial liabilities and EIR**

**Recognition:** Borrowing, loan note or other contractual obligation to transfer cash.

**Treatment:**

- Most financial liabilities are initially measured at fair value less transaction costs and subsequently at amortised cost using EIR.
    
- Interest expense uses EIR.
    
- Financial liabilities at FVTPL are remeasured through P&L.
    
- A liability extinguished or modified is derecognised or modified under IFRS 9's applicable tests.
    

**Spreadsheet impact:** Increase finance costs by EIR expense; increase liability by EIR less cash paid; recognise any modification/extinguishment gain or loss as required.

### **6.7 Hedge accounting — cash flow hedge**

**Recognition:** A derivative or qualifying financial instrument hedges variability in cash flows of a highly probable forecast transaction or recognised exposure, and formal designation/documentation and effectiveness requirements are met.

**Calculation:**

- Effective portion of hedge gain/loss → OCI/cash flow hedge reserve.
    
- Ineffective portion → P&L.
    
- Reclassification/transfer depends on what the hedged cash flow produces.
    

Example: derivative gain $12m; effective portion $10m; ineffective portion $2m.

**Treatment:**

- Dr derivative asset $12m.
    
- Cr OCI/cash flow hedge reserve $10m.
    
- Cr P&L gain $2m.
    

When forecast transaction affects P&L, recycle reserve to P&L. If it creates a non-financial asset/liability, remove reserve and include it directly in initial cost/carrying amount (basis adjustment), not as OCI recycling. If forecast transaction is no longer expected to occur, immediately reclassify the accumulated reserve to P&L. If still expected to occur, reserve remains until the cash flows occur, subject to the impairment/loss rule.

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Derivative asset/liability|+/− FV movement|Recognise hedge instrument|
|OCI hedge reserve|Effective portion|Cash flow hedge|
|P&L|Ineffective portion|Ineffectiveness|
|Inventory/PPE|Basis adjustment where applicable|Non-financial asset created|
|Finance costs/revenue|Recycle when hedged cash flows affect P&L|Matching|

**Trap:** A cash flow hedge does not automatically adjust the carrying amount of the hedged item before the forecast cash flow occurs.

AF SBR Kaplan Kit 2027.pdf

GOV.UK+1

## **7. Deferred tax across consolidation — IAS 12**

### **7.1 Core temporary-difference calculation**

**Recognition:** Consolidated carrying amount differs from tax base.

$$
\text{Temporary difference}=\text{carrying amount}-\text{tax base}
$$

- Taxable temporary difference → DTL.
    
- Deductible temporary difference → DTA, if recognition criteria are satisfied.
    

Example: consolidated PPE $600m; tax base $500m; rate 25%.

$$
DTL=(600-500)\times25\%=25m
$$

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Deferred tax liability|+25|Taxable temporary difference|
|Tax expense|+25|Deferred tax charge, unless related item is in OCI/equity|
|Goodwill|Acquisition-date tax effect only|Business-combination accounting|

### **7.2 Deferred tax on consolidation adjustments**

|Consolidation adjustment|Tax consequence|
|---|---|
|Acquisition FV uplift, tax base unchanged|DTL|
|Acquisition FV reduction, tax base unchanged|Usually DTA if recoverable|
|Inventory PURP elimination|Usually DTA where tax base exceeds reduced group carrying amount|
|PPE PURP elimination|Assess tax base against group carrying amount; often DTA|
|Additional depreciation on FV uplift|DTL reverses over asset's remaining life|
|Goodwill itself|No DTL on initial recognition of goodwill under the initial recognition exception|
|Associate investment|Assess outside-basis temporary differences and IAS 12 exceptions|
|Revaluation recognised in OCI|Related deferred tax generally recognised in OCI|
|Business combination|Acquisition-date DTA/DTL affects goodwill or bargain gain, subject to IAS 12|

**Treatment:** Recognise the tax effect in the same statement component as the underlying transaction: P&L tax for P&L adjustments; OCI tax for OCI adjustments; business-combination tax effect in acquisition accounting.

**Trap:** Do not put every deferred tax movement through P&L. Follow the underlying transaction's recognition location.

### **7.3 DTA recognition**

**Recognition:** Deductible temporary differences, unused tax losses or credits exist.

**Treatment:** Recognise only to the extent it is probable that taxable profit will be available against which the deductible difference/loss can be utilised. Reassess at each reporting date.

**Trap:** Do not recognise a DTA merely because a deductible difference exists.

## **8. Impairment — IAS 36**

### **8.1 Individual assets and CGUs**

**Recognition:** Indicators of impairment exist; goodwill and indefinite-life/intangible assets not yet available for use are tested annually.

**Calculation:**

$$
\text{Recoverable amount}= \max(\text{value in use},\text{fair value less costs of disposal})
$$

$$
\text{Impairment}=\max(0,\text{carrying amount}-\text{recoverable amount})
$$

Example: carrying amount $200m; VIU $170m; FV less disposal costs $180m.

$$
\text{Recoverable amount}=180;\quad\text{impairment}=20m
$$

**Treatment:**

- Recognise impairment in P&L unless the asset is carried at revalued amount, in which case treat it as a revaluation decrease to the extent applicable.
    
- For a CGU, allocate impairment first to goodwill, then pro rata to other assets.
    
- Do not reduce an asset below the highest of its fair value less costs of disposal, value in use (if determinable) and zero.
    
- Recalculate future depreciation/amortisation.
    
- Goodwill impairment cannot be reversed; other asset impairment can be reversed subject to the no-impairment counterfactual ceiling.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Goodwill/asset|− impairment|Reduce carrying amount|
|Operating expenses|− impairment charge|P&L|
|OCI/revaluation reserve|Decrease where revalued asset rules apply|Revaluation treatment|
|Future depreciation|Recalculate|Lower carrying amount|

**Trap:** Do not use the lower of VIU and fair value less disposal costs; recoverable amount is the higher.

## **9. Consolidated statement of cash flows — IAS 7**

### **9.1 Indirect operating cash flow: non-cash adjustments**

**Recognition:** The draft SOCF starts from profit and contains non-cash expenses/income, disposal gains, impairment or depreciation.

**Calculation and direction:**

|Item in profit|SOCF adjustment|
|---|---|
|Depreciation/amortisation|Add back|
|Goodwill/asset impairment|Add back|
|ECL charge|Add back if non-cash|
|Loss on disposal of PPE/subsidiary|Add back|
|Gain on disposal of PPE/subsidiary|Deduct|
|Share of associate profit|Deduct; not operating cash received|
|Foreign exchange loss|Add back if non-cash|
|Foreign exchange gain|Deduct if non-cash|
|Increase in inventory|Deduct|
|Decrease in inventory|Add|
|Increase in receivables|Deduct|
|Decrease in receivables|Add|
|Increase in payables|Add|
|Decrease in payables|Deduct|

Example: operating profit $500m; depreciation $40m; impairment $10m; gain on disposal $5m; inventory increases $20m; receivables decrease $8m; payables increase $12m.

$$
500+40+10-5-20+8+12=\boxed{545m}
$$

This is cash generated from operations before interest/tax classification and tax paid.

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Operating profit|Starting figure|Profit basis|
|Depreciation/impairment|Add|Non-cash expense|
|Disposal gain|Deduct|Investing gain, not operating cash|
|Working capital|Adjust|Convert accrual profit to cash|
|Tax paid|Deduct|Actual cash tax|

**Trap:** Do not add back a cash expense. Add back non-cash charges and remove non-operating gains included in profit.

### **9.2 Working capital — exclude acquisition and disposal effects**

**Recognition:** A subsidiary is acquired/disposed of during the year and its inventory, receivables and payables are included in opening/closing SOFP balances.

**Calculation:**

$$
\text{Operational movement}= \text{closing balance} -\text{opening balance} -\text{acquired balance} +\text{disposed balance}
$$

This is a balance movement formula; apply the cash flow sign after calculating the true operational movement.

Example: inventory opening $100m; closing $150m; inventory acquired with subsidiary $30m; no disposal.

$$
\text{Operational increase}=150-100-30=20m
$$

Deduct $20m in operating cash flows, not $50m.

**Treatment:** Remove acquired balances from working-capital movements because the acquisition cash flow already includes the acquired business. Remove disposed balances from the movement because the disposal cash flow already includes the business leaving the group.

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Inventory movement|Exclude $30 acquired inventory|Avoid double counting acquisition|
|Receivables movement|Exclude acquired/disposed balances|Avoid double counting|
|Payables movement|Exclude acquired/disposed balances|Avoid double counting|

**Trap:** Do not use the simple closing-minus-opening movement when the group perimeter changed.

### **9.3 Acquisition of a subsidiary — investing activities**

**Recognition:** Parent obtains control and pays cash consideration.

**Calculation:**

$$
\text{Net acquisition cash flow}= \text{cash consideration paid} -\text{cash and cash equivalents acquired}
$$

Example: cash consideration $400m; subsidiary cash $25m.

$$
400-25=\boxed{375m\ net\ outflow}
$$

**Treatment:**

- Present as investing cash outflow.
    
- Include cash and cash equivalents acquired in the net calculation.
    
- Non-cash share consideration is excluded from SOCF and disclosed separately.
    
- Unpaid deferred consideration is not a cash flow until paid.
    
- Acquisition fees paid are generally operating cash flows, not purchase consideration in the investing acquisition line.
    
- Cash overdrafts are included in cash and cash equivalents only where they are repayable on demand and form an integral part of cash management; otherwise treat according to their classification.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Acquisition cash outflow|−375|Cash paid less cash acquired|
|Cash acquired|Net against purchase price|Cash comes into group|
|Share consideration|Exclude|Non-cash transaction|
|Deferred consideration unpaid|Exclude|No current cash flow|

**Trap:** Do not deduct the subsidiary's cash twice: once in net acquisition cost and again as an operating cash flow.

### **9.4 Disposal of a subsidiary — investing activities**

**Recognition:** Parent loses control and receives cash proceeds.

**Calculation:**

$$
\text{Net disposal cash flow}= \text{cash proceeds received} -\text{cash and cash equivalents disposed}
$$

Example: cash proceeds $140m; cash disposed $18m.

$$
140-18=\boxed{122m\ net\ inflow}
$$

**Treatment:** Present as investing inflow. Remove the disposed subsidiary's assets/liabilities from the relevant movement reconciliations so that working-capital and PPE movements are not distorted.

**Trap:** Do not include the accounting disposal gain as cash received. Cash proceeds, not the P&L gain, determine the investing cash flow.

### **9.5 PPE additions and disposals**

**Recognition:** Draft SOCF gives opening and closing PPE, depreciation, acquired/disposed PPE, FV adjustments, revaluation, impairment or non-cash additions.

**Calculation:**

$$
\begin{aligned} \text{Cash PPE additions}={}&\text{closing PPE}-\text{opening PPE}\\ &-\text{PPE acquired in subsidiary}\\ &-\text{FV/revaluation increases}\\ &+\text{depreciation}\\ &+\text{impairment}\\ &+\text{carrying amount of PPE disposed}\\ &\pm\text{other non-cash movements} \end{aligned}
$$

Example: opening PPE $500m; closing PPE $620m; acquired PPE $50m; depreciation $40m; PPE disposal carrying amount $10m; no other movements.

$$
\text{Cash additions}=620-500-50+40+10=\boxed{120m}
$$

Cash purchase is an investing outflow of $120m.

**Treatment:** Exclude PPE acquired through share consideration, lease commencement or other non-cash exchange from investing cash flows. Include only cash additions.

**Trap:** Do not treat the total PPE increase as cash purchases.

### **9.6 Tax paid**

**Recognition:** Tax expense differs from tax paid because of opening/closing tax payable, tax receivable, deferred tax and acquired/disposed tax balances.

**Calculation (simplified current tax payable approach):**

$$
\text{Tax paid}= \text{opening current tax payable} +\text{current tax charge} -\text{closing current tax payable}
$$

Adjust for tax balances acquired/disposed and other movements.

Example: opening payable $20m; current tax charge $60m; closing payable $15m.

$$
20+60-15=\boxed{65m\ paid}
$$

**Trap:** Do not use total tax expense if it includes deferred tax. Tax paid is cash, so isolate current tax and relevant balance movements.

### **9.7 Interest and dividends**

**Recognition:** Interest or dividends received/paid appear in the SOCF.

**Treatment under IAS 7 before the IFRS 18 consequential amendments become effective:**

- Interest and dividends received and paid are separately disclosed and classified consistently from period to period as operating, investing or financing, subject to the applicable IAS 7 policy options and the nature of the entity.
    
- For financial institutions, interest paid and received are usually operating.
    
- Dividends paid may be financing; dividends received may be operating or investing, depending on consistent policy.
    
- Dividends paid to NCI are financing cash flows.
    
- Dividends received from associates are actual cash receipts and generally investing in an SBR group cash flow presentation.
    

**IFRS 18 timing:** The consequential IAS 7 amendments change the indirect method starting point to operating profit and change interest/dividend classification for entities applying IFRS 18. IFRS 18 is effective for annual reporting periods beginning on or after 1 January 2027, subject to early application. Use the standard version applicable to the exam's examinable period and any stated early adoption.

**Trap:** Do not mix policy options from the pre-IFRS 18 IAS 7 requirements with the amended requirements.

### **9.8 Dividends paid to NCI — derive from NCI movement**

**Recognition:** SOCF requires dividends paid to NCI but the cash payment is not directly stated.

**Calculation:**

$$
\begin{aligned} \text{NCI dividends}={}&\text{opening NCI}\\ &+\text{NCI acquired}\\ &+\text{NCI share of profit/OCI}\\ &-\text{NCI disposed}\\ &\pm\text{ownership changes}\\ &-\text{closing NCI} \end{aligned}
$$

Adjust for any other NCI movements. The balancing figure is dividends paid only if no other unrecorded movement exists.

**Treatment:** Financing cash outflow; reduce cash and NCI.

**Trap:** Do not use total subsidiary dividends if only the NCI portion is required.

### **9.9 Associate cash flows**

**Recognition:** Associate's profit is included in consolidated P&L under equity accounting, but the investor receives dividends in cash.

**Calculation:**

$$
\text{Dividend cash received}= \text{opening investment} +\text{share of profit} +\text{share of OCI} -\text{impairment} -\text{closing investment}
$$

Include other movements and acquisition/disposal effects if relevant.

**Treatment:**

- Deduct share of associate profit from operating profit in the indirect reconciliation because it is non-cash.
    
- Include actual dividends received in the appropriate cash flow category under the applicable IAS 7 policy.
    
- Purchase of an associate is an investing cash outflow.
    

**Trap:** Do not show the equity-accounted profit as cash received.

### **9.10 Foreign exchange effect on cash**

**Recognition:** Foreign subsidiary cash balances or foreign-currency cash flows exist.

**Treatment:**

- Translate foreign cash flows at exchange rates on transaction dates; average rate can be used where reasonable.
    
- Present the effect of exchange-rate changes on cash and cash equivalents separately to reconcile opening and closing cash.
    
- Do not treat this exchange effect as an operating/investing/financing cash flow.
    

**Trap:** The SOCF's exchange effect on cash is not the same as the full FCTR on the foreign subsidiary's net assets.

### **9.11 Leases and other non-cash transactions**

**Recognition:** Lease commencement, lease principal/interest payments, or acquisition of assets through lease arrangements.

**Treatment:**

- Lessee recognises ROU asset and lease liability at commencement; this is non-cash and excluded from SOCF.
    
- Lease principal repayment is financing cash flow.
    
- Interest classification follows applicable IAS 7 requirements/policy for the period.
    
- Depreciation of ROU asset is added back in indirect operating cash flow.
    
- Lease interest is dealt with consistently with the chosen permitted classification.
    
- Short-term and low-value lease exemptions: payments are generally operating expenses/cash flows.
    

**Trap:** Do not show the initial ROU asset/lease liability recognition as a cash purchase of PPE.

study text.pdf

AF SBR Kaplan Kit 2027.pdf

ifrs.org+2

## **10. Additional adjustments appearing in group spreadsheet questions**

### **10.1 Defined benefit pension — IAS 19**

**Recognition:** The question identifies a defined benefit scheme, actuarial remeasurement, service cost, past service cost, settlement, employer contributions, pension asset ceiling or a pension liability acquired with a subsidiary.

**Calculation:**

$$
\text{Net defined benefit liability}= \text{PV of obligation}-\text{FV of plan assets}
$$

Example: obligation $500m; plan assets $420m.

$$
\text{Net liability}=80m
$$

If current service cost $20m; net interest $4m; contributions $15m; remeasurement loss $10m:

$$
\text{Closing liability}=80+20+4-15+10=99m
$$

**Treatment:**

|Component|Recognition|
|---|---|
|Current service cost|P&L expense|
|Past service cost|P&L immediately when plan amendment/curtailment occurs|
|Net interest|P&L|
|Remeasurement gain/loss|OCI; never recycled to P&L|
|Employer contributions|Reduce net liability/increase plan assets; cash outflow|
|Settlement gain/loss|P&L|
|Asset ceiling effect|Recognise only recoverable net pension asset; changes follow IAS 19 rules|

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Pension liability/asset|Replace with net obligation|Defined benefit measurement|
|Staff costs|− service cost|P&L|
|Finance costs|− net interest|P&L|
|OCI reserve|Remeasurement gain/loss|OCI|
|Cash|− contributions|Actual payment|
|NCI/group RE|Allocate subsidiary post-acquisition P&L/OCI appropriately|Ownership attribution|

**Group acquisition variation:** An acquired defined benefit liability/asset is recognised at acquisition-date measurement in identifiable net assets. A plan amendment triggered by the acquisition may create past service cost in P&L when the amendment occurs, not automatically goodwill.

**Trap:** Do not put actuarial remeasurement through P&L or treat employer contributions as the pension expense.

### **10.2 Revenue and contract liabilities — IFRS 15**

**Recognition:** The question identifies performance obligations, advance receipts, unearned revenue, contract liabilities, variable consideration, customer options or acquired contracts.

**Calculation:** For a contract liability acquired in a business combination, use acquisition-date fair value under IFRS 3, not automatically the acquiree's pre-acquisition contract liability carrying amount. After acquisition, recognise revenue as the performance obligation is satisfied.

Example: acquired contract liability FV $30m; post-acquisition services satisfying the obligation are performed for 40% of the remaining obligation.

$$
\text{Revenue recognised}=30\times40\%=12m
$$

**Treatment:**

- Acquisition-date contract liability reduces identifiable net assets and increases goodwill.
    
- Post-acquisition revenue is recognised when/as performance obligations are satisfied.
    
- If the parent and subsidiary have an internal service contract, eliminate the internal revenue and expense on consolidation.
    
- Variable consideration is constrained to the amount for which it is highly probable that a significant reversal will not occur.
    

**Spreadsheet impact:**

|Line item|Adjustment|Reason|
|---|---|---|
|Contract liability at acquisition|Recognise at FV|Acquisition accounting|
|Goodwill|Increase for liability recognised|Lower net assets|
|Revenue|+ amount earned post-acquisition|Performance obligation satisfied|
|Contract liability|− amount earned|Release liability|
|Internal revenue/expense|Eliminate|Intragroup service|

**Trap:** Do not recognise all cash received as revenue. Do not use the acquiree's historical contract liability without considering acquisition-date IFRS 3 measurement.

### **10.3 Investment property — IAS 40**

**Recognition:** Subsidiary or parent holds property to earn rentals or for capital appreciation, rather than owner occupation or ordinary-course sale.

**Treatment:**

- Under the fair value model, remeasure to fair value at reporting date; fair-value gains/losses go to P&L.
    
- Under the cost model, apply IAS 16 cost model requirements, including depreciation and impairment.
    
- A transfer between owner-occupied property and investment property requires a change in use, not merely management intention.
    
- In a group, property occupied by another group entity is owner-occupied from the group's perspective, not investment property.
    

**Spreadsheet impact:** Replace investment property with reporting-date fair value under the fair value model; recognise gain/loss in operating profit. Under cost model, recognise depreciation/impairment.

**Trap:** Do not classify property as investment property in consolidated accounts merely because the subsidiary rents it to the parent.

### **10.4 Provisions and contingent liabilities — IAS 37 / IFRS 3**

**Recognition:** Present obligation from past event, probable outflow and reliable estimate.

**Calculation:** Best estimate of expenditure required to settle the obligation at reporting date; discount where time value of money is material.

**Treatment:**

- Recognise provision if all IAS 37 criteria are met.
    
- Do not provide for future operating losses.
    
- Restructuring provision requires a detailed formal plan and valid expectation created in affected parties.
    
- Contingent liability is generally disclosed, not recognised, under IAS 37 unless outflow is remote.
    
- At acquisition, IFRS 3 can require recognition of an acquiree's contingent liability at fair value if it is a present obligation and fair value can be measured reliably, even if an outflow is not probable.
    

**Trap:** Do not confuse ordinary IAS 37 recognition with the specific acquisition-date IFRS 3 contingent-liability rule.

### **10.5 Leases — IFRS 16**

**Recognition:** Subsidiary or parent enters into a lease as lessee.

**Calculation:** Initial lease liability = PV of lease payments not paid at commencement, using implicit rate if readily determinable, otherwise incremental borrowing rate. ROU asset is adjusted for initial direct costs, prepayments, incentives and restoration obligations.

**Treatment:**

- Recognise ROU asset and lease liability.
    
- Depreciate ROU asset; recognise lease interest using effective interest method.
    
- Repayments reduce lease liability.
    
- Acquisition of a subsidiary includes recognised ROU assets and lease liabilities in acquisition-date identifiable net assets, subject to IFRS 3 measurement rules.
    
- Intercompany leases: assess whether they are external leases at group level or internal arrangements that must be eliminated/reassessed.
    

**Trap:** Do not include lease commencement as a cash acquisition in SOCF.

### **10.6 Share-based payments — IFRS 2**

**Recognition:** Acquisition or post-acquisition arrangements include replacement awards or employee share options.

**Treatment:**

- Replacement awards: acquisition-date fair value allocated between consideration transferred and post-combination remuneration based on the IFRS 3/IFRS 2 rules.
    
- Post-combination service condition: remuneration expense over the vesting period.
    
- Equity-settled awards: credit equity; cash-settled awards: recognise liability and remeasure at each reporting date.
    
- Do not automatically include all employee awards in consideration transferred.
    

**Trap:** Determine whether the award compensates for the acquiree's pre-combination service or requires post-combination service.

### **10.7 Assets held for sale — IFRS 5**

**Recognition:** Disposal group meets held-for-sale criteria: available for immediate sale in present condition and sale highly probable, with management commitment and active programme.

**Treatment:**

- Measure at lower of carrying amount and fair value less costs to sell after applying relevant measurement standards immediately before classification.
    
- Stop depreciation of qualifying non-current assets from classification date.
    
- Present assets and liabilities separately.
    
- Held-for-sale classification does not itself mean control has been lost and does not itself trigger foreign currency reserve recycling.
    

**Trap:** Do not recognise a disposal gain or recycle FCTR merely because a subsidiary is classified as held for sale.

## **11. Integrated adjustment chains**

### **11.1 FV uplift → DTL → goodwill → depreciation → NCI**

**Scenario:** Parent acquires 80%; consideration $700m; NCI FV $180m; subsidiary's carrying net assets $700m. PPE FV uplift $100m, remaining life five years; tax rate 25%; no tax depreciation.

**Acquisition calculation:**

|Item|$m|
|---|---|
|Carrying net assets|700|
|PPE uplift|+100|
|DTL: 100 × 25%|−25|
|FV net assets|**775**|
|Consideration|700|
|NCI at FV|180|
|Less FV net assets|(775)|
|**Goodwill**|**105**|

**Year 1 subsequent adjustment:**

- Additional depreciation = $100/5=20m$.
    
- DTL reversal = $20\times25\%=5m$.
    
- Net reduction in subsidiary profit = $20-5=15m$.
    
- Parent share = $15\times80\%=12m$.
    
- NCI share = $15\times20\%=3m$.
    
- Closing PPE uplift = $80m.
    
- Closing DTL = $20m.
    
- Goodwill remains $105m before impairment.
    

**Spreadsheet impact:**

|Item|Pre-populated|Adjustment|Final|
|---|---|---|---|
|PPE|700|+80|780|
|DTL|0|+20|20|
|Goodwill|0|+105|105|
|Subsidiary post-acquisition profit|Draft|−15|Draft less 15|
|Group RE|Draft|−12|Draft less 12|
|NCI|Draft|−3|Draft less 3|

**Trap:** The year-one tax credit is not $25m; only $5m of DTL reverses because only $20m of the temporary difference has been consumed.

### **11.2 PURP → inventory → DTA → group RE/NCI**

**Scenario:** 80%-owned subsidiary sells inventory to parent for $120m; cost $90m; all inventory remains at year-end; buyer tax rate 25%.

|Calculation|$m|
|---|---|
|Transfer price|120|
|Group cost|(90)|
|PURP|**30**|
|DTA: 30 × 25%|**7.5**|
|Net group profit reduction|**22.5**|
|Parent share: 22.5 × 80%|**18**|
|NCI share: 22.5 × 20%|**4.5**|

**Treatment:** Dr cost of sales $30m; Cr inventory $30m. Dr DTA $7.5m; Cr tax expense $7.5m.

**Spreadsheet impact:**

|Item|Pre-populated|Adjustment|Final|
|---|---|---|---|
|Inventory|120|−30|90|
|Cost of sales|0|+30 expense|+30 expense|
|DTA|0|+7.5|7.5|
|Group RE|Draft|−18|Draft less 18|
|NCI|Draft|−4.5|Draft less 4.5|

**Alternative:** If the parent is seller, reduce group RE by the net PURP effect; do not allocate the parent's downstream profit elimination to NCI.

### **11.3 Foreign subsidiary → goodwill → FCTR → NCI**

**Scenario:** 80%-owned foreign subsidiary; goodwill at acquisition FC100; acquisition rate 5 FC/$; impairment FC10 at 4 FC/$; closing rate 3.5 FC/$.

|Calculation|$m|
|---|---|
|Acquisition goodwill|100/5 = 20.0|
|Impairment|10/4 = (2.5)|
|Goodwill before translation|17.5|
|Closing goodwill|90/3.5 = 25.7|
|**Translation gain**|**8.2**|

Allocation:

- Parent FCTR: $8.2\times80\%=6.56m$.
    
- NCI: $8.2\times20\%=1.64m$, if full goodwill method applies.
    
- Under partial goodwill, goodwill translation gain is attributable to parent; translation differences on net assets are still allocated between parent and NCI.
    

**Spreadsheet impact:**

|Item|Adjustment|Reason|
|---|---|---|
|Goodwill|+25.7 closing translated amount|Closing-rate asset|
|Impairment expense|−2.5|P&L|
|OCI/FCTR|+8.2|Translation gain|
|Group FCTR|+6.56|Parent share|
|NCI|+1.64|NCI share, full goodwill method|

**Trap:** Do not treat the $8.2m translation gain as an operating P&L gain.

### **11.4 Associate profit → equity accounting → PURP**

**Scenario:** Parent owns 30% associate. Associate reports post-acquisition profit $50m. Its profit includes $10m unrealised profit on inventory sold to parent, all remaining unsold.

$$
\text{Adjusted associate profit}=50-10=40
$$

$$
\text{Share of adjusted profit}=40\times30\%=12
$$

$$
\text{Investment increase}=12
$$

**Treatment:** Eliminate investor's share of unrealised profit, $3m, through the equity method/investment. Recognise adjusted share of profit $12m, not $15m.

**Spreadsheet impact:**

|Item|Pre-populated|Adjustment|Final|
|---|---|---|---|
|Share of associate profit|15|−3|12|
|Investment in associate|Draft|+12|Draft plus 12|
|Inventory|Draft|−3|Draft less 3|

**Trap:** Do not apply a subsidiary-style 100% elimination to associate PURP.

### **11.5 Goodwill impairment → P&L → group RE/NCI**

**Scenario:** Subsidiary goodwill $100m under full goodwill method; impairment $20m; parent owns 80%.

- P&L impairment expense: $20m.
    
- Group RE reduction: $16m.
    
- NCI reduction: $4m.
    
- Closing goodwill: $80m.
    

Under partial goodwill, if the $100m is notional full goodwill and only $80m is recognised, an equivalent $20m full-goodwill impairment results in a recognised parent goodwill reduction of $16m; NCI is not reduced for unrecognised goodwill.

**Trap:** Identify the NCI measurement method before allocating impairment.

### **11.6 Acquisition → consolidated SOFP → SOCF**

**Scenario:** Parent acquires 100% of subsidiary for cash $200m; subsidiary has cash $15m, inventory $30m, receivables $20m, PPE $100m and payables $25m.

**SOFP:** Consolidate acquired assets/liabilities at acquisition-date amounts; eliminate investment; recognise goodwill from acquisition calculation.

**SOCF:**

$$
\text{Net acquisition outflow}=200-15=185m
$$

Working-capital adjustments must exclude acquired inventory $30m, receivables $20m and payables $25m. PPE additions must exclude acquired PPE $100m.

**Trap:** Do not include acquired balances in both the investing acquisition cash flow and operating/working-capital/PPE movements.

## **12. Consolidated spreadsheet line-item reference**

### **A. SOFP — what to do with each pre-populated line**

|SOFP line|Corrected figure / adjustment logic|
|---|---|
|**Goodwill**|Replace draft with acquisition-date goodwill less accumulated impairment; include foreign goodwill at closing rate. Remove goodwill on loss of control.|
|**PPE**|Add subsidiary PPE at 100%; include acquisition FV uplift; deduct subsequent additional depreciation and impairment; eliminate remaining intra-group gain; remove PPE of subsidiary disposed.|
|**Intangibles**|Recognise identifiable acquisition-date intangibles; amortise finite-life assets; impair where required; remove balances on disposal.|
|**Investment in subsidiary**|Eliminate the parent's investment in full on consolidation. Do not leave it alongside consolidated subsidiary assets/liabilities.|
|**Investment in associate**|Replace with equity-method carrying amount: cost + share of adjusted post-acquisition profit/OCI − dividends − impairment − PURP.|
|**Inventory**|Add subsidiary inventory; eliminate intragroup balances; deduct inventory PURP; account for acquisition FV uplift and subsequent sale.|
|**Trade receivables**|Add subsidiary receivables; eliminate intercompany balances; adjust ECL; remove balances of disposed subsidiary.|
|**Cash and cash equivalents**|Add subsidiary cash; adjust cash in transit; eliminate intercompany cash balances where appropriate; remove cash disposed.|
|**Share capital**|Parent share capital only. Eliminate subsidiary share capital. Include new parent shares issued as consideration where not already reflected.|
|**Share premium/other parent reserves**|Parent balances plus applicable consolidation equity adjustments; subsidiary pre-acquisition reserves eliminated.|
|**Group retained earnings**|Parent RE + parent share of subsidiary post-acquisition adjusted profits + share of associate profits − parent-attributable adjustments.|
|**NCI**|NCI at acquisition + NCI share of post-acquisition adjusted profit and OCI − NCI dividends − allocated impairment ± ownership changes.|
|**Borrowings**|Add subsidiary external borrowings; eliminate intragroup loans; include lease liabilities and deferred consideration where applicable.|
|**Trade payables**|Add subsidiary payables; eliminate intragroup balances; reconcile cash/goods in transit; remove balances disposed.|
|**Deferred tax**|Recalculate temporary differences on FV uplifts, PURP, depreciation, impairment and other consolidation adjustments.|
|**Provisions**|Recognise acquisition-date liabilities and subsequent IAS 37 obligations; remove obligations settled or disposed where applicable.|
|**Pension asset/liability**|Recognise net defined benefit position and asset-ceiling restriction; include acquisition-date position and subsequent movements.|
|**Financial assets**|Apply IFRS 9 classification and measurement; calculate EIR, FV movements and ECL.|
|**Investment property**|Apply IAS 40 cost/fair-value model; use consolidated group perspective for owner occupation.|
|**Contract assets/liabilities**|Apply IFRS 15; acquisition-date contract liabilities at FV and subsequent revenue recognition as performance obligations are satisfied.|
|**Foreign currency reserve**|Accumulate parent share of foreign-operation translation differences; allocate NCI share to NCI; recycle/transfer on disposal as required.|
|**Cash flow hedge reserve**|Recognise effective hedge movement in OCI; recycle or basis-adjust according to the hedged transaction.|

### **B. SOPL — what to do with each pre-populated line**

|SOPL line|Corrected figure / adjustment logic|
|---|---|
|**Revenue**|Parent + 100% subsidiary post-acquisition revenue − intragroup sales − revenue corrections under IFRS 15.|
|**Cost of sales**|Parent + 100% subsidiary post-acquisition costs − intragroup purchases + inventory PURP + acquisition inventory FV uplift consumed.|
|**Gross profit**|Corrected revenue less corrected cost of sales.|
|**Operating expenses**|Add subsidiary post-acquisition expenses; add impairment, additional depreciation/amortisation and relevant provisions; eliminate internal charges.|
|**Depreciation**|Add subsidiary depreciation; add depreciation on acquisition FV uplift; reverse excess depreciation on intra-group PPE transfers.|
|**Amortisation**|Include acquired finite-life intangibles and relevant post-acquisition amortisation.|
|**Impairment**|Include goodwill, asset, associate and ECL impairment in the appropriate P&L category.|
|**Disposal gain/loss**|Recognise loss-of-control disposal gain/loss; remove gains on internal PPE disposals.|
|**Finance costs**|Include external subsidiary interest, EIR interest, lease interest and discount unwind; eliminate internal interest.|
|**Investment income**|Eliminate dividends from subsidiaries; retain qualifying external investment income.|
|**Share of associate profit**|Include adjusted post-acquisition equity-accounted profit after FV adjustments and associate PURP.|
|**Tax expense**|Include current and deferred tax, including the tax effect of consolidation adjustments.|
|**Profit for year**|Corrected P&L after tax.|
|**Profit attributable to parent**|Total profit less NCI share.|
|**Profit attributable to NCI**|NCI share of subsidiary post-acquisition adjusted profit, with time apportionment where ownership changes.|

**Profit attribution rule:** Allocate subsidiary profits after subsidiary-specific consolidation adjustments, including FV depreciation, subsidiary impairment and upstream PURP. Parent downstream adjustments are not automatically allocated to NCI. Associate profit is already the investor's share and is not allocated again to subsidiary NCI.

### **C. SOCF — what to do with each pre-populated line**

|SOCF line|Corrected figure / adjustment logic|
|---|---|
|**Operating profit / PBT starting point**|Use the starting point required by the applicable IAS 7 version and exam period.|
|**Depreciation/amortisation**|Add back non-cash charges.|
|**Goodwill/asset impairment**|Add back non-cash impairment.|
|**ECL impairment**|Add back non-cash charge in indirect operating reconciliation.|
|**Disposal gain**|Deduct from operating reconciliation.|
|**Disposal loss**|Add back to operating reconciliation.|
|**Share of associate profit**|Deduct because it is not cash received.|
|**Inventory movement**|Increase deduct; decrease add; exclude acquired/disposed inventory.|
|**Receivables movement**|Increase deduct; decrease add; exclude acquired/disposed receivables.|
|**Payables movement**|Increase add; decrease deduct; exclude acquired/disposed payables.|
|**Tax paid**|Calculate actual cash tax, excluding deferred tax and adjusting current tax balances.|
|**Interest paid/received**|Classify under applicable IAS 7 requirements and consistent policy; apply IFRS 18 amendments when effective/adopted.|
|**Dividends received**|Include cash actually received under applicable IAS 7 classification; associate profit is not the cash flow.|
|**PPE additions**|Reconstruct cash purchases, excluding acquired, disposed and non-cash PPE.|
|**PPE disposal proceeds**|Actual cash received, not accounting gain.|
|**Acquisition of subsidiary**|Cash consideration less cash acquired; investing.|
|**Disposal of subsidiary**|Cash proceeds less cash disposed; investing.|
|**Purchase of associate**|Actual cash paid; investing.|
|**Share/loan proceeds**|Actual cash proceeds; financing.|
|**Lease principal**|Financing cash outflow.|
|**Dividends paid to NCI**|Derive from NCI movement if necessary; financing.|
|**Purchase/sale of NCI without loss of control**|Financing cash flow; equity transaction.|
|**FX effect on cash**|Separate reconciliation of opening and closing cash; not an operating/investing/financing flow.|

## **13. Recognition master table**

|If the question mentions...|Calculate/do...|Adjust...|
|---|---|---|
|Parent obtains control|Acquisition method and goodwill|SOFP assets/liabilities, goodwill, NCI, group RE|
|Control achieved in stages|Remeasure previous interest to FV|P&L gain/loss, goodwill, investment|
|Shares issued as consideration|Acquisition-date FV of shares|Goodwill and parent equity|
|Deferred purchase price|Present value and discount unwind|Goodwill, liability, finance costs|
|Contingent consideration|Acquisition-date FV and classification|Goodwill, liability/equity, later P&L if liability|
|Acquisition fees|Expense costs|P&L, not goodwill|
|Net assets have FV differences|Acquisition FV adjustments|Assets/liabilities, DTL/DTA, goodwill|
|Previously unrecognised brand/customer list|Recognise identifiable intangible at FV|Intangibles, DTL, goodwill|
|Inventory FV uplift|Acquisition-date uplift and amount sold|Inventory, COGS, goodwill|
|PPE FV uplift|Uplift and extra depreciation|PPE, depreciation, DTL, group RE/NCI|
|Contingent liability acquired|Acquisition-date FV, if IFRS 3 criteria met|Provision/liability and goodwill|
|Net assets exceed acquisition cost|Reassess, then bargain gain|P&L|
|Subsidiary reports post-acquisition profits|Adjusted profit × parent/NCI percentage|Group RE, NCI|
|Subsidiary has pre-acquisition profits|Exclude from post-acquisition reserves|Goodwill/net assets working|
|NCI measured at fair value|Full goodwill|Goodwill and NCI|
|NCI measured proportionately|Partial goodwill|Goodwill and NCI|
|Goodwill impaired|CGU recoverable amount and impairment|Goodwill, P&L, group RE/NCI|
|Parent buys more shares but retains control|NCI adjustment and equity balancing figure|NCI and parent equity; no P&L|
|Parent sells shares but retains control|NCI adjustment and equity balancing figure|NCI and parent equity; no P&L|
|Parent loses control|Disposal gain/loss including FV retained interest|Assets, goodwill, NCI, retained investment, P&L|
|Subsidiary acquired part-way through year|Post-acquisition time period|SOPL, group RE, NCI|
|Subsidiary sells inventory to parent|Upstream PURP|Inventory, COGS, DTA, group RE/NCI|
|Parent sells inventory to subsidiary|Downstream PURP|Inventory, COGS, DTA, group RE|
|Intragroup sale, goods all sold externally|Eliminate internal sale only|Revenue and cost of sales|
|Intragroup sale, goods remain unsold|Eliminate sale and calculate PURP|Revenue, COGS, inventory, tax, equity|
|Profit stated as markup on cost|Convert markup to margin|PURP|
|Intragroup PPE sale|Eliminate gain and correct depreciation|PPE, depreciation, group RE/NCI|
|Intragroup receivable/payable mismatch|Reconcile timing differences|Receivables, payables, cash|
|Cash in transit|Correct cash and intercompany balance|Cash, receivables/payables|
|Goods in transit|Recognise goods controlled by group|Inventory, payables, PURP|
|Intragroup loan|Eliminate receivable/payable|Financial assets and liabilities|
|Intragroup interest|Eliminate internal interest|Investment income and finance costs|
|Subsidiary dividend paid to parent|Eliminate internal dividend|Investment income and group reserves|
|Dividend paid to NCI|Calculate NCI distribution|Cash, NCI, SOCF financing|
|Investor has significant influence|Equity method|Associate investment and share of profit|
|Associate earns post-acquisition profit|Share of adjusted profit|Investment, SOPL, group RE|
|Associate pays dividend|Reduce investment|Investment, cash; not P&L income|
|Associate reports losses|Apply loss-recognition limit|Investment, P&L, possible liability|
|Associate has unrealised profit|Eliminate investor's share only|Investment/profit or asset|
|Associate impaired|IAS 36 test on net investment|Investment and P&L|
|Foreign subsidiary|Translate assets/liabilities at closing rate and income/expenses at actual/average rate|SOFP, SOPL, OCI/FCTR|
|Foreign subsidiary goodwill|Translate goodwill as foreign-operation asset|Goodwill and FCTR|
|Foreign subsidiary FV uplift|Translate uplift as foreign asset/liability|Asset, DTL, FCTR|
|Foreign subsidiary disposal|Calculate and recycle CTA as required|FCTR and P&L|
|Foreign subsidiary held for sale|Apply IFRS 5; no disposal recycling yet|Assets/liabilities and disclosures|
|Foreign-currency loan|Closing-rate monetary retranslation|Loan, FX P&L or OCI if net investment|
|Bond held to collect|EIR and ECL|Financial asset, interest income, impairment|
|Bond held to collect and sell|FVOCI debt accounting|Financial asset, OCI, EIR income, ECL|
|Shares held for trading|FVTPL|Financial asset and P&L|
|Eligible strategic equity investment|FVOCI election|Financial asset and OCI; no recycling|
|Credit risk significantly increases|Lifetime ECL|Loss allowance and impairment expense|
|Cash flow hedge|Effective/ineffective split|Derivative, OCI, P&L, basis adjustment/recycling|
|Defined benefit pension|Obligation less plan assets|Pension liability/asset, P&L, OCI|
|Actuarial gain/loss|Remeasurement|OCI, not P&L|
|Employer pension contribution|Cash paid|Cash and pension liability|
|Acquired contract liability|Acquisition-date FV|Liability and goodwill|
|Performance obligation satisfied|Revenue recognised|Revenue and contract liability|
|Investment property|Apply IAS 40 measurement model|Property and P&L/OCI as applicable|
|Provision/restructuring|IAS 37 recognition test|Provision and expense|
|Lease commencement|ROU asset and lease liability|SOFP; non-cash SOCF|
|Lease repayment|Principal and interest split|Liability, cash, finance costs/SOCF|
|Acquisition of subsidiary in SOCF|Cash paid less cash acquired|Investing outflow|
|Disposal of subsidiary in SOCF|Cash received less cash disposed|Investing inflow|
|Subsidiary acquired during year|Remove acquired balances from working-capital movements|Operating cash flow|
|Subsidiary disposed during year|Remove disposed balances from working-capital movements|Operating cash flow|
|PPE opening and closing balances given|Reconstruct cash additions|Investing cash flow|
|Depreciation/impairment in SOCF|Add back non-cash charges|Operating cash flow|
|Disposal gain in SOCF|Deduct from operating reconciliation|Operating cash flow|
|Associate profit in SOCF|Deduct non-cash share of profit|Operating cash flow|
|Foreign cash balances|Calculate FX effect on cash separately|SOCF reconciliation|

## **14. Final spreadsheet control checks**

|Check|What must reconcile|
|---|---|
|Goodwill|Acquisition calculation less impairment, translated where foreign|
|Acquisition net assets|Carrying net assets + FV adjustments − related DTL/DTA|
|Group RE|Parent reserves + parent share of adjusted post-acquisition movements|
|NCI|Acquisition NCI + NCI share of adjusted post-acquisition movements − dividends/impairment ± ownership changes|
|Associate|Cost + adjusted share of profits/OCI − dividends − impairment/PURP|
|Disposal gain/loss|Proceeds + FV retained interest + NCI − net assets − goodwill|
|PURP|Inventory/PPE reduction agrees with the unrealised group profit|
|Deferred tax|Closing temporary difference × applicable enacted/substantively enacted tax rate|
|Foreign operation|Closing translated net assets reconcile through FCTR|
|SOCF acquisition|Cash paid less cash acquired|
|SOCF disposal|Cash proceeds less cash disposed|
|SOCF working capital|Operational movement excluding acquired/disposed balances|
|SOCF PPE|Cash additions exclude acquired, disposed and non-cash PPE|
|Profit attribution|Parent profit + NCI profit = total consolidated profit|
|Total comprehensive income attribution|Parent OCI + NCI OCI = total OCI|

**Technical source basis:** Kaplan's worked questions provide applied examples of foreign goodwill translation, NCI impairment allocation, acquisition cash flow/PPE reconstruction, intra-group inventory and associate/disposal adjustments.

AF SBR Kaplan Kit 2027.pdf

AF SBR Kaplan Kit 2027.pdf

AF SBR Kaplan Kit 2027.pdf

AF SBR Kaplan Kit 2027.pdf

AF SBR Kaplan Kit 2027.pdf

AF SBR Kaplan Kit 2027.pdf

study text.pdf

study text.pdf

For standard requirements, the main controlling sources are IFRS 3 for acquisition accounting, IAS 21 for foreign-operation translation, IAS 36 for impairment, IAS 7 for acquisition/disposal cash flows, and IAS 28 for equity accounting.

IFRS 3 Business Combinations+5

**Final technical caution:** The calculations above are the consolidation logic. In the exam spreadsheet, always first identify whether the pre-populated figure already includes an adjustment. If it does, enter only the missing movement or replacement amount; never apply the same adjustment twice.