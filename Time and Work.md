Welcome back to the masterclass. If Percentage was the heartbeat of Quants, **Time & Work is the scoring engine.** It is the single most predictable, rule-bound, and hackable topic in any competitive exam. Examiners love it because it tests your ability to handle multiple moving variables simultaneously. But once you shift your mindset from "fractions" to "total units," these questions will take you seconds, not minutes.

Let’s dismantle Time & Work.

---

## 1. The Core Concept (Ground Zero)

### The Layman's Definition

Imagine you need to eat 60 chocolates. If you eat 5 chocolates every day, it will take you 12 days to finish them all.

- The **Total Work** is the 60 chocolates.
    
- Your **Efficiency** (or Rate) is eating 5 chocolates per day.
    
- The **Time** is 12 days.
    
    That’s it. Time & Work is entirely about finding out how big the pile of chocolates is, and how fast people are eating them.
    

### The Strict Mathematical Definition

Work is the product of the rate of work (Efficiency) and the duration of work (Time). Efficiency is inversely proportional to Time when the Work is constant.

### Why Examiners Test This

They are testing your **resource allocation and optimization logic.** Can you look at different workers with varying speeds, moving in and out of a project, and accurately track the remaining output? This evaluates your capacity to manage dynamic systems without losing track of the final goal.

---

## 2. Master Formulas & Properties

- **The Golden Equation:**
    
    $$W = E \times T$$
    
    _(Variables: $W$ = Total Work, $E$ = Efficiency or 1-day's work, $T$ = Time taken)._
    
- **Inverse Proportionality:** If Work ($W$) is constant, then $E \propto \frac{1}{T}$.
    
    _(If A is twice as fast as B, A takes exactly half the time)._
    
- **The MDH Chain Rule (For Group Work):**
    
    $$\frac{M_1 \times D_1 \times H_1 \times E_1}{W_1} = \frac{M_2 \times D_2 \times H_2 \times E_2}{W_2}$$
    
    _(Variables: $M$ = Number of Men/Machines, $D$ = Days, $H$ = Hours/day, $E$ = Efficiency, $W$ = Work done/Wages earned)._
    
- **Pipes & Cisterns Net Rate:**
    
    $$\text{Net Efficiency} = E_{\text{inlet}} - E_{\text{outlet}}$$
    
    _(Treat filling as positive work, and leaking/emptying as negative work)._
    

---

## 3. Ninja Techniques, Shortcuts, & Hacks

### Hack 1: The LCM Method (The "Chocolate" Rule)

**Never use the $\frac{1}{A} + \frac{1}{B}$ fraction method.** It is slow and prone to calculation errors.

Instead, always assume the **Total Work = LCM of all the given days**.

- _Example:_ If A takes 10 days and B takes 15 days, assume Total Work = LCM of 10 and 15 = 30 units.
    
- Efficiency of A = $\frac{30}{10} = 3$ units/day. Efficiency of B = $\frac{30}{15} = 2$ units/day.
    
- Together they do $3 + 2 = 5$ units/day. Time = $\frac{30}{5} = 6$ days. Flawless and fraction-free.
    

### Hack 2: The "AND / OR" Group Shortcut

If the question says: "$M_1$ Men **OR** $W_1$ Women can do a piece of work in $D$ days. In how many days will $M_2$ Men **AND** $W_2$ Women do it?"

- **Direct Formula:**
    
    $$\text{Required Days} = \frac{D}{\frac{M_2}{M_1} + \frac{W_2}{W_1}}$$
    
- _When to use:_ Strict AND/OR format questions in Bank PO and SSC.
    

### Hack 3: The Efficiency Shift

If A is $x\%$ more efficient than B, convert to a ratio immediately.

If A is 20% more efficient than B, Ratio of Efficiency ($E_A : E_B$) = $120 : 100 = 6 : 5$.

Therefore, Ratio of Time ($T_A : T_B$) = $5 : 6$.

---

## 4. The Exhaustive Typology (ALL Types of Problems)

### 📌 Index of Problem Types

1. **Basic Simultaneous Work** (A, B, and C working together)
    
2. **Leaving/Joining Midway** (A leaves 2 days before completion)
    
3. **Alternate Days / Cyclic Work** (A on Day 1, B on Day 2)
    
4. **Efficiency / Wage Distribution** (Dividing money based on work done)
    
5. **Group Work / Chain Rule** (Men, Women, Boys working together)
    
6. **Pipes and Cisterns** (Inlets vs. Leaks/Outlets)
    

---

### Type 1: Basic Simultaneous Work

**Logic:** Find individual efficiencies, add them up, and divide the total work by the combined efficiency.

- **Basic Example (SSC CHSL):** A can do a job in 12 days, B in 15 days, and C in 20 days. How long will they take working together?
    
    - _Step-by-step:_ LCM of (12, 15, 20) = 60 units (Total Work).
        
        $E_A = 5$, $E_B = 4$, $E_C = 3$.
        
        Total Efficiency = $5 + 4 + 3 = 12$ units/day.
        
        Time = $\frac{60}{12} = 5$ days.
        

### Type 2: Leaving/Joining Midway

**Logic:** Map out a timeline. Calculate exactly how much work was done during the "together" phase, subtract it from the total, and divide the remaining work by the efficiency of the remaining worker(s).

- **Advanced Example (CAT / SBI PO):** A takes 20 days, B takes 30 days. They start together, but A leaves 5 days before the work is completed. Find total days taken.
    
    - _60-second approach:_ LCM (20, 30) = 60 units. $E_A = 3$, $E_B = 2$.
        
        If A left 5 days _before completion_, it means B worked _alone_ for the last 5 days.
        
        B's work in last 5 days = $5 \times 2 = 10$ units.
        
        Remaining work = $60 - 10 = 50$ units.
        
        This 50 units was done by A and B together. Combined efficiency = $3 + 2 = 5$.
        
        Time they worked together = $\frac{50}{5} = 10$ days. Total time = $10 + 5 = 15$ days.
        

### Type 3: Alternate Days / Cyclic Work

**Logic:** Define the total work done in one full "cycle," divide the Total Work by the cycle work to find full cycles, then carefully add the remainder day-by-day.

- **Advanced Example (CSAT):** A can do a work in 10 days, B in 15 days. They work on alternate days, starting with A. When will the work be finished?
    
    - _60-second approach:_ Total Work = 30. $E_A = 3$, $E_B = 2$.
        
        Cycle = 2 days (Day 1: A does 3, Day 2: B does 2).
        
        Work per cycle = 5 units.
        
        Number of cycles = $\frac{30}{5} = 6$ complete cycles.
        
        Total days = $6 \text{ cycles} \times 2 \text{ days/cycle} = 12$ days.
        

### Type 4: Efficiency & Wage Distribution

**Logic:** Wages are ALWAYS divided in the ratio of the _Total Work Done_, not the time taken. If everyone works for the same number of days, wage ratio = efficiency ratio.

- **Basic Example (Railways):** A can do a work in 10 days, B in 15 days. They finish it together and get paid Rs. 5000. Find A's share.
    
    - _Step-by-step:_ $E_A : E_B = \frac{1}{10} : \frac{1}{15} = 3 : 2$.
        
        Since they worked the same number of days, pay them in the $3 : 2$ ratio.
        
        A's share = $\frac{3}{5} \times 5000 = \text{Rs. } 3000$.
        

### Type 5: Group Work (Chain Rule / MDH)

**Logic:** Use equations to find the efficiency ratio between Men (M), Women (W), or Boys (B).

- **Advanced Example (SSC CGL Tier II):** 3 Men OR 4 Women can do a work in 43 days. How long will 7 Men AND 5 Women take?
    
    - _60-second approach:_ Use Hack 2 directly.
        
        $$\text{Days} = \frac{43}{\frac{7}{3} + \frac{5}{4}} = \frac{43}{\frac{28 + 15}{12}} = \frac{43}{\frac{43}{12}} = 12 \text{ days}.$$
        

### Type 6: Pipes and Cisterns

**Logic:** Exactly the same as Time & Work, but leaks have a _negative_ efficiency.

- **Advanced Example (CAT):** Pipe A fills a tank in 15 mins. Pipe B fills it in 20 mins. Pipe C empties it in 12 mins. If all three are opened, how long to fill the tank?
    
    - _60-second approach:_ LCM (15, 20, 12) = 60 units.
        
        $E_A = +4$, $E_B = +3$, $E_C = -5$.
        
        Net Efficiency = $+4 + 3 - 5 = +2$ units/min.
        
        Time = $\frac{60}{2} = 30$ mins.
        

---

## 5. Common Pitfalls & Traps (Examiner's Mindset)

1. **The "Adding Time" Trap:**
    
    - _Trap:_ A takes 10 days, B takes 15 days. Together they take $10 + 15 = 25$ days (or an average like 12.5 days).
        
    - _Reality:_ You can NEVER add or average days. You can only add efficiencies.
        
2. **The Alternate Days Remainder Trap:**
    
    - _Trap:_ If total work is 32, and the 2-day cycle yields 5 units. Students do $\frac{32}{5} = 6.4$ cycles and multiply by 2 = 12.8 days.
        
    - _Reality:_ Always stop at the closest multiple. 6 cycles = 30 units (12 days). Remaining work = 2 units. On the 13th day, it's A's turn. A's capacity is 3. A takes $\frac{2}{3}$ of a day. Answer: $12\frac{2}{3}$ days.
        
3. **The "Work Done vs. Remaining" Trap:**
    
    - _Trap:_ The question asks for the time taken to complete the _remaining_ work, but the student marks the option for the _total_ time taken (or vice versa). Examiners always put both numbers in the options.
        

---

## 6. High-Yield Practice Drill

**Q1 (Basic):** A and B can do a piece of work in 12 days. B and C in 15 days. C and A in 20 days. If A, B, and C work together, how many days will they take?

**Q2 (Moderate):** A is 50% as efficient as B. C does half of the work done by A and B together in the same time. If C alone does the work in 40 days, then A, B, and C together can do the work in how many days?

**Q3 (Moderate-High):** A can do a piece of work in 24 days. If B is 60% more efficient than A, then how many days does B require to do the same work?

**Q4 (High):** Two pipes A and B can fill a tank in 24 minutes and 32 minutes respectively. If both the pipes are opened simultaneously, after how much time should B be closed so that the tank is full in exactly 18 minutes?

**Q5 (Elite/CAT):** A contractor undertook to finish a road in 40 days and employed 100 men. After 35 days, he employed 100 more men and finished the work on time. If he had not employed the additional men, how many days behind schedule would the work be finished?

---

### Detailed Logical Solutions

**Solution 1:**

- _Logic:_ LCM of 12, 15, 20 = 60 units.
    
- $(A+B) = 5$ units/day. $(B+C) = 4$ units/day. $(C+A) = 3$ units/day.
    
- Adding all three: $2(A+B+C) = 5 + 4 + 3 = 12$.
    
- Efficiency of $(A+B+C) = 6$ units/day.
    
- Time taken = $\frac{60}{6} = 10$ days.
    

**Solution 2:**

- _Logic:_ Build the efficiency ratio.
    
- Let $E_B = 2$. Then $E_A = 1$ (since 50% as efficient).
    
- $E_C = \frac{1}{2} \times (E_A + E_B) = \frac{1}{2} \times (1 + 2) = 1.5$.
    
- Ratio of efficiencies A : B : C = $1 : 2 : 1.5 = 2 : 4 : 3$.
    
- Total Work = C's efficiency $\times$ C's time = $3 \times 40 = 120$ units.
    
- Total combined efficiency = $2 + 4 + 3 = 9$.
    
- Time together = $\frac{120}{9} = 13.33$ or $13\frac{1}{3}$ days.
    

**Solution 3:**

- _Logic:_ Efficiency shift.
    
- B is 60% more efficient. So, $E_B : E_A = 160 : 100 = 8 : 5$.
    
- Total Work = A's efficiency $\times$ A's time = $5 \times 24 = 120$ units.
    
- Time taken by B = $\frac{\text{Total Work}}{E_B} = \frac{120}{8} = 15$ days.
    

**Solution 4:**

- _Logic:_ Anchor onto the pipe that works the _entire time_.
    
- LCM (24, 32) = 96 units. $E_A = 4$, $E_B = 3$.
    
- Pipe A is never closed. It runs for the full 18 minutes.
    
- Work done by Pipe A in 18 mins = $18 \times 4 = 72$ units.
    
- Remaining work = $96 - 72 = 24$ units.
    
- This 24 units MUST have been done by Pipe B before it was closed.
    
- Time B was open = $\frac{24}{E_B} = \frac{24}{3} = 8$ minutes.
    
- So, B should be closed after 8 minutes.
    

**Solution 5:**

- _Logic:_ Compare the work done by the extra men to the work the original men would have to do.
    
- 100 men worked for 35 days. Then $100 + 100 = 200$ men worked for the last 5 days (to finish on the 40th day).
    
- Work done in the last 5 days = $200 \times 5 = 1000$ man-days of work.
    
- If the extra men were _not_ hired, the original 100 men would have to do this 1000 man-days of work alone.
    
- Time needed for 100 men to do 1000 man-days of work = $\frac{1000}{100} = 10$ days.
    
- Total time taken would be $35 \text{ (initial)} + 10 \text{ (final phase)} = 45$ days.
    
- The schedule was 40 days. Therefore, the work would be $45 - 40 = 5$ days behind schedule.