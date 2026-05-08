Welcome back. If Percentage is the heartbeat of Quant, **Profit & Loss is its central nervous system.**

Every single commercial arithmetic question stems from here. Examiners absolutely love this topic because it tests your ability to juggle three parallel realities simultaneously: what a product *actually* costs, what the tag *claims* it costs, and what it *finally* sells for.

Master this, and you never miss a Data Interpretation (DI) question on business revenue again. Let's dismantle the marketplace.

---

## 1. The Core Concept (Ground Zero)

### The Layman's Definition

Imagine you are a shopkeeper.

* You buy a t-shirt from a factory for Rs. 100. This is your **Cost Price (CP)**. Your hidden reality.
* You put a shiny sticker on it that says Rs. 150. This is the **Marked Price (MP)**. Your bluff to the customer.
* A customer bargains, and you sell it to them for Rs. 120. This is the **Selling Price (SP)**. The final handshake.
* You made Rs. 20 extra. That is your **Profit**.
* You reduced the sticker price by Rs. 30. That is the **Discount**.

### The Strict Mathematical Definitions

* **Profit ($P$)**: Occurs when $SP > CP$. $P = SP - CP$.
* **Loss ($L$)**: Occurs when $CP > SP$. $L = CP - SP$.
* **Discount ($D$)**: The reduction offered on the Marked Price. $D = MP - SP$.

### Why Examiners Test This

They are testing your **baseline anchoring.** Can you remember that Profit is ALWAYS calculated on CP, but Discount is ALWAYS calculated on MP? Examiners will deliberately give you data that crosses these streams to see if your logical anchors hold up under pressure.

---

## 2. Master Formulas & Properties

* **The Baseline Rules (Crucial):**

$$Profit\% = \left(\frac{Profit}{CP}\right) \times 100$$


$$Loss\% = \left(\frac{Loss}{CP}\right) \times 100$$


$$Discount\% = \left(\frac{Discount}{MP}\right) \times 100$$


* **The Direct SP Equations:**

$$SP = CP \times \left(1 + \frac{P\%}{100}\right) \quad \text{or} \quad SP = CP \times \left(1 - \frac{L\%}{100}\right)$$


$$SP = MP \times \left(1 - \frac{D\%}{100}\right)$$


* **The Golden Ratio Formula (The Ultimate Equator):**
Because both $CP$ and $MP$ connect to $SP$, we can equate them to find the most powerful formula in this chapter:

$$\frac{CP}{MP} = \frac{100 - D\%}{100 + P\%}$$



---

## 3. Ninja Techniques, Shortcuts, & Hacks

### Hack 1: The Ratio Method (The Fraction Engine)

Never use $100$ as a base if the percentage is an ugly fraction (e.g., $16.66\%$, $12.5\%$). Convert to ratios immediately.

* If Profit = $16.66\% = \frac{1}{6}$.
* Denominator is CP ($6$ units). Numerator is Profit ($1$ unit).
* Therefore, SP = $6 + 1 = 7$ units.
* Ratio of $CP : SP = 6 : 7$.



### Hack 2: The "Same SP" Net Loss Theorem

If a man sells two articles for the **exact same Selling Price**, and makes a Profit of $x\%$ on one and a Loss of $x\%$ on the other:

* He will **ALWAYS** suffer a net loss on the whole transaction.
* $$\text{Net Loss } \% = \frac{x^2}{100}\%$$



### Hack 3: The Dishonest Dealer Multiplier

Instead of writing complex equations for shopkeepers who cheat with false weights, use successive multipliers.

* *Multiplier* = $\frac{\text{What the dealer charges for}}{\text{What the dealer actually gives}}$
* *Example:* He uses an 800g weight instead of 1000g. He charges for 1000g, but parts with only 800g of goods.
Multiplier = $\frac{1000}{800} = \frac{5}{4}$. Profit is $25\%$.

---

## 4. The Exhaustive Typology (ALL Types of Problems)

### 📌 Index of Problem Types

1. **Basic Margin Navigation** (CP, SP, MP interplay)
2. **Article Equivalence** (Cost of $X$ items = Selling price of $Y$ items)
3. **The Dishonest Dealer** (Faulty weights & adulteration)
4. **Successive Discounts & Freebies** (Buy 3 Get 2 Free)
5. **The "Same Selling Price" Model** (Profit on A, Loss on B)

---

### Type 1: Basic Margin Navigation

**Logic:** Use the Golden Ratio formula to bypass finding the exact SP.

* **Basic Example (SSC CHSL):** A shopkeeper marks his goods 20% above the cost price and allows a discount of 10%. Find his profit percentage.
* *Step-by-step:* Let CP = 100. Markup = 20%, so MP = 120.
Discount = 10% of MP = 10% of 120 = 12.
SP = $120 - 12 = 108$. Profit = $108 - 100 = 8\%$.


* **Advanced Example (SBI PO):** A trader allows a 25% discount on the marked price of an article and still makes a profit of 20%. If he gains Rs. 450 over the sale, find the Marked Price.
* *60-second approach:* Use $\frac{CP}{MP} = \frac{100 - D\%}{100 + P\%} = \frac{100 - 25}{100 + 20} = \frac{75}{120} = \frac{5}{8}$.
Let CP = 5x, MP = 8x.
Profit is 20% on CP. $20\%$ of $5x = 1x$.
We are given Profit = 450. Therefore, $1x = 450$.
MP = $8x = 8 \times 450 = \mathbf{Rs. 3600}$.



### Type 2: Article Equivalence

**Logic:** Equate the quantities and build a ratio between CP and SP of a *single* article.

* **Basic Example (Railways):** The cost price of 15 articles is equal to the selling price of 12 articles. Find the profit or loss percentage.
* *Step-by-step:* $15 \times CP = 12 \times SP \implies \frac{CP}{SP} = \frac{12}{15} = \frac{4}{5}$.
CP is 4, SP is 5. Profit = 1 unit on a base of 4.
Profit % = $\frac{1}{4} \times 100 = \mathbf{25\%}$.


* **Advanced Example (CAT):** By selling 33 meters of cloth, a merchant gains a profit equal to the selling price of 11 meters. Find his profit percentage.
* *60-second approach:* Write the fundamental equation: $SP - CP = Profit$.
For 33 meters: $33SP - 33CP = 11SP$.
Rearrange: $22SP = 33CP \implies \frac{SP}{CP} = \frac{33}{22} = \frac{3}{2}$.
CP = 2, SP = 3. Profit = 1 unit.
Profit % = $\frac{1}{2} \times 100 = \mathbf{50\%}$.



### Type 3: The Dishonest Dealer

**Logic:** Profit is made on what the dealer *physically gives away*, not what he promised.

* **Basic Example (State Exams):** A dishonest dealer promises to sell his goods at cost price, but uses a 900g weight instead of 1 kg. Find his profit percentage.
* *Step-by-step:* He charges money for 1000g, but his actual cost is only for the 900g he gave away.
Profit = $1000 - 900 = 100$g. Base (CP) is what left the shop = 900g.
Profit % = $\frac{100}{900} \times 100 = \mathbf{11.11\%}$.


* **Advanced Example (CGL Mains):** A dealer marks his goods 20% above CP and allows a 10% discount. Furthermore, he uses an 800g weight for 1 kg. Find his net profit %.
* *60-second approach:* Use successive multipliers.
Markup Multiplier ($+20\%$) = $\frac{120}{100} = \frac{6}{5}$.
Discount Multiplier ($-10\%$) = $\frac{90}{100} = \frac{9}{10}$.
Faulty Weight Multiplier (charges 1000, gives 800) = $\frac{1000}{800} = \frac{5}{4}$.
Net Multiplier = $\frac{6}{5} \times \frac{9}{10} \times \frac{5}{4} = \frac{270}{200} = \frac{27}{20}$.
CP = 20, SP = 27. Profit = 7.
Profit % = $\frac{7}{20} \times 100 = \mathbf{35\%}$.



### Type 4: Successive Discounts & Freebies

**Logic:** A "Buy X Get Y Free" offer is just a disguised discount. Discount = Free Items / TOTAL Items given.

* **Basic Example (Bank Prelims):** A shop offers "Buy 3, Get 2 Free". What is the discount percentage?
* *Step-by-step:* The customer walks out with 5 items. The shopkeeper gave away 2 for free.
Discount % = $\left(\frac{\text{Free}}{\text{Total}}\right) \times 100 = \frac{2}{5} \times 100 = \mathbf{40\%}$.


* **Advanced Example (CSAT):** Which offer is better for a customer? A single discount of 40%, or successive discounts of 20%, 15%, and 5%?
* *60-second approach:* Successive discount trick: The sum of $20+15+5$ is 40. Whenever the sum of successive discounts equals a single flat discount, the **flat discount is ALWAYS larger and better for the customer.**
*(Why? Because successive discounts are applied on a shrinking base. 20% + 15% + 5% actually equals roughly 35.4%).*
Answer: **Single discount of 40%**.



### Type 5: The "Same Selling Price" Model

**Logic:** If percentages are identical, use Hack 2. If they are different, equate the SP ratios.

* **Basic Example (SSC):** Two horses are sold for Rs. 9900 each. On one, the seller gains 10% and on the other, he loses 10%. Find his overall profit or loss percentage.
* *Step-by-step:* Use Hack 2. Net Loss = $\frac{10^2}{100} = \frac{100}{100} = \mathbf{1\% \text{ Loss}}$. (The Rs. 9900 is useless data designed to waste your time).


* **Advanced Example (CAT):** A man sells two articles for Rs. 1710 each. He gains 14.28% on the first and loses 10% on the second. Find his overall profit or loss value in Rupees.
* *60-second approach:* Use Ratios.
Article 1 (+14.28% or +1/7): CP = 7, SP = 8.
Article 2 (-10% or -1/10): CP = 10, SP = 9.
Make SPs identical! LCM of 8 and 9 is 72.
Multiply A1 by 9 $\implies$ CP = 63, SP = 72.
Multiply A2 by 8 $\implies$ CP = 80, SP = 72.
Total CP = $63 + 80 = 143$ units. Total SP = $72 + 72 = 144$ units.
Overall Profit = 1 unit.
We know SP = 1710. So, 72 units = Rs. 1710.
1 unit = $\frac{1710}{72} = \mathbf{Rs. 23.75}$.



---

## 5. Common Pitfalls & Traps (Examiner's Mindset)

1. **The "Profit on Selling Price" Trap:**
* *Trap:* "A man makes a profit of 20% on the selling price. Find his actual profit %." Students assume actual is also 20%.
* *Reality:* If Profit is 20% ($1/5$) ON SP, it means SP = 5, Profit = 1. Therefore, CP = $5 - 1 = 4$. Actual Profit % (always on CP) = $\frac{1}{4} = \mathbf{25\%}$.


2. **The False Weight Base Error:**
* *Trap:* If a dealer gives 800g instead of 1000g, students calculate profit as $\frac{200}{1000} = 20\%$.
* *Reality:* The profit is calculated on his *cost*. His cost was only 800g. Profit is $\frac{200}{800} = \mathbf{25\%}$.


3. **Adding Successive Discounts:**
* *Trap:* Two successive discounts of 30% and 20% equal a 50% discount.
* *Reality:* You apply $a + b - \frac{ab}{100}$. Net discount is $30 + 20 - \frac{600}{100} = 50 - 6 = \mathbf{44\%}$.



---

## 6. High-Yield Practice Drill

**Q1 (Basic):** A merchant sells an item at a 15% loss. If he had sold it for Rs. 120 more, he would have gained 9%. Find the cost price of the item.
**Q2 (Moderate):** A shopkeeper marked his goods 40% above the cost price. He sold half the goods at marked price, one-quarter at a 20% discount on MP, and the rest at a 40% discount on MP. What is his total profit %?
**Q3 (Moderate-High):** By selling 12 oranges for Rs. 60, a man loses 25%. How many oranges must he sell for Rs. 100 to gain 25%?
**Q4 (High):** A dishonest dealer defrauds to the extent of 10% in buying as well as selling his goods by using faulty weights. What is his actual profit percentage?
**Q5 (Elite / CAT):** A manufacturer sells an article to a wholesaler at a profit of 18%. The wholesaler sells it to a retailer at a profit of 20%. The retailer sells it to a customer for Rs. 15,045, earning a profit of 25%. What is the cost price for the manufacturer?

---

### Detailed Logical Solutions

**Solution 1:**

* *Logic:* Difference in percentages equals difference in absolute values.
* The jump from 15% Loss ($-15\%$) to 9% Profit ($+9\%$) is a total shift of $24\%$.
* $24\%$ of CP = Rs. 120.
* $1\%$ of CP = Rs. 5.
* CP (100%) = $\mathbf{Rs. 500}$.

**Solution 2:**

* *Logic:* Assume total units and a base price.
* Let CP of 100 items = Rs. 100 each. Total CP = 10,000.
* MP of each item = 140.
* Sale 1: Half goods (50) at MP (140) = $50 \times 140 = 7000$.
* Sale 2: Quarter goods (25) at 20% discount on MP. SP = $80\%$ of $140 = 112$. Revenue = $25 \times 112 = 2800$.
* Sale 3: Rest (25) at 40% discount on MP. SP = $60\%$ of $140 = 84$. Revenue = $25 \times 84 = 2100$.
* Total Revenue = $7000 + 2800 + 2100 = 11,900$.
* Total Profit = $11,900 - 10,000 = 1900$ on a base of 10,000.
* Profit % = $\mathbf{19\%}$.

**Solution 3:**

* *Logic:* Find the SP of a *single* orange first.
* Case 1: SP of 1 orange = $\frac{60}{12} = \text{Rs. } 5$.
* This SP of 5 represents a 25% loss. This means Rs. 5 is $75\%$ of the CP.
* $0.75 \times CP = 5 \implies CP = \frac{5}{0.75} = \frac{20}{3}$.
* Case 2: We want a 25% profit. So new SP must be $125\%$ of CP.
* New SP of 1 orange = $1.25 \times \frac{20}{3} = \frac{5}{4} \times \frac{20}{3} = \frac{25}{3}$.
* Number of oranges for Rs. 100 = $\frac{\text{Total Money}}{\text{SP of 1 orange}} = \frac{100}{25/3} = 100 \times \frac{3}{25} = \mathbf{12 \text{ oranges}}$.

**Solution 4:**

* *Logic:* Fraud in buying vs selling.
* *Buying:* He pays for 1000g but secretly takes 1100g.
* *Selling:* He charges for 1000g but gives only 900g.
* Overall multiplier = $\frac{\text{Goods Acquired}}{\text{Goods Paid For}} \times \frac{\text{Money Charged}}{\text{Goods Given}}$.
* Alternatively, he acquired 1100g for the price of 1000g. He then sells 900g for the price of 1000g.
* Let's standardize. He has 1100g. He sells 900g chunks and charges for 1000g.
* If he sells all 1100g, he will charge for $\frac{1100}{900} \times 1000 = \frac{11000}{9}$ money units.
* His CP was 1000 money units.
* Profit = $\frac{11000}{9} - 1000 = \frac{2000}{9}$.
* Profit % = $\frac{2000/9}{1000} \times 100 = \frac{200}{9}\% = \mathbf{22.22\%}$. *(Note: SSC historically accepted $21\%$ using the $a+b+ab/100$ formula incorrectly, but $22.22\%$ is mathematically sound and is the standard in modern TCS-conducted exams).*

**Solution 5:**

* *Logic:* Successive percentage multiplier chain. Let CP be $x$.
* $x \times 1.18 \times 1.20 \times 1.25 = 15,045$.
* $x \times \frac{118}{100} \times \frac{6}{5} \times \frac{5}{4} = 15,045$.
* $x \times \frac{118}{100} \times \frac{6}{4} = 15,045$.
* $x \times 1.18 \times 1.5 = 15,045$.
* $x \times 1.77 = 15,045$.
* $x = \frac{15045}{1.77} = \mathbf{Rs. 8500}$.

---

### The Retail Reality: CP/MP/SP Visualizer

To truly understand how Markup and Discount fight against each other to create Profit, you must visualize the pricing flow.

Use this simulator. Set a base Cost Price. Then, artificially inflate the price using the "Markup %" slider (this generates the Marked Price). Finally, offer a "Discount %" to the customer. Watch how aggressively the discount eats into your margin, and see exactly when you cross the threshold from Profit into Loss.