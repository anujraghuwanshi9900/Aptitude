Welcome to the equalizer. While Percentage is the heartbeat and Time & Work is the scoring engine, **Averages is the grand illusion.**

Examiners love Averages because untrained students will write massive, time-consuming addition equations. An elite candidate, however, never adds numbers. They use the concepts of **Deviation** and the **Seesaw**. They balance the weights visually and solve the question in 10 seconds.

Let’s dismantle the illusion.

---

## 1. The Core Concept (Ground Zero)

### The Layman's Definition

Imagine you are Robin Hood. You walk into a room where 5 people have unequal amounts of money: Rs. 10, Rs. 20, Rs. 30, Rs. 40, and Rs. 50.

You take all their money, put it in a giant pile (Rs. 150), and distribute it equally. Everyone gets Rs. 30.

That is an **Average**. It is the "Robin Hood" number—the single value that perfectly balances the rich (surplus) and the poor (deficit) so that everyone is perfectly equal.

### The Strict Mathematical Definition

Average (Arithmetic Mean) is the sum of all observations divided by the number of observations. It is the measure of central tendency that acts as the physical center of gravity for a dataset.

$$A = \frac{S}{N}$$

_(Where $A$ is Average, $S$ is Sum of observations, and $N$ is Number of observations)._

### Why Examiners Test This

Examiners are testing your **ability to handle surplus and deficit (Deviation).** In complex Data Interpretation (DI) sets, you don't have time to sum up ten 5-digit numbers. You must visually estimate a baseline, find out who is above or below it, and distribute the net difference. That tests high-level data manipulation.

---

## 2. Master Formulas & Properties

Here are the non-negotiable algebraic laws of Averages.

- **The Golden Equation:**
    
    $$S = A \times N$$
    
    _(Sum = Average $\times$ Number. Never forget the Sum)._
    
- **Weighted Average:** If a group of $n_1$ items has average $A_1$, and $n_2$ items has average $A_2$:
    
    $$\text{Combined Average} = \frac{n_1 A_1 + n_2 A_2}{n_1 + n_2}$$
    
- **Average Speed (Different Distances):**
    
    $$\text{Average Speed} = \frac{\text{Total Distance}}{\text{Total Time}}$$
    
- **Average Speed (Same Distance, e.g., A to B and back):** If speed out is $x$ and speed back is $y$:
    
    $$\text{Average Speed} = \frac{2xy}{x+y}$$
    
- **The Shift Properties:** If the average of a set is $A$:
    
    - If you add $k$ to every number, New Average = $A + k$.
        
    - If you subtract, multiply, or divide every number by $k$, the New Average is modified exactly by $k$ in the same way.
        

---

## 3. Ninja Techniques, Shortcuts, & Hacks

### Hack 1: The Deviation Method (The Ultimate CAT Hack)

**Never add large numbers.** Assume a base average, calculate the "extras" and "shortages," and distribute the net result.

- _Example:_ Find average of $82, 85, 78, 88, 77$.
    
- _Step 1:_ Assume a base (say, 80).
    
- _Step 2:_ Calculate deviations from 80: $+2, +5, -2, +8, -3$.
    
- _Step 3:_ Sum the deviations: $2 + 5 - 2 + 8 - 3 = +10$.
    
- _Step 4:_ Distribute this net $+10$ equally among the 5 numbers: $\frac{+10}{5} = +2$.
    
- _Final Average:_ $80 + 2 = \mathbf{82}$.
    

### Hack 2: The Inclusion/Exclusion Box Trick

If a teacher joins a class, the new average increases. The teacher brought her own average, PLUS enough to pull everyone else up.

- **Formula:** $\text{New Value} = \text{Old Average} + (\text{Total New Members} \times \text{Increase in Average})$
    
- _Example:_ Avg of 30 students is 15. Teacher joins, avg becomes 16 (increase of 1).
    
    Teacher's Age = Old Avg $(15) + [\text{Total People now } (31) \times \text{Increase } (+1)] = 15 + 31 = \mathbf{46}$.
    

### Hack 3: Consecutive Numbers = The Median

For _any_ Arithmetic Progression (Consecutive integers, consecutive evens, consecutive odds), the **Average is always the middle term (Median)**.

- _Example:_ Average of 5 consecutive odd numbers ($a, b, c, d, e$) is strictly $c$. If $c = 21$, the numbers are $17, 19, 21, 23, 25$.
    

---

## 4. The Exhaustive Typology (ALL Types of Problems)

### 📌 Index of Problem Types

1. **Basic Inclusion/Exclusion** (Teacher joins, Captain leaves)
    
2. **Replacement Model** (One leaves, one enters. Total number is constant)
    
3. **Faulty Readings** (Misread 83 as 38)
    
4. **Consecutive Numbers / AP Series** (Largest/Smallest of a set)
    
5. **Average Speed & Weights** (Journey in parts)
    

---

### Type 1: Basic Inclusion/Exclusion

**Logic:** Use Hack 2. Track the "baggage" the person brings or takes away.

- **Basic Example (SSC CHSL):** The average weight of 20 boys is 40 kg. If a new boy joins, the average drops to 39.5 kg. Find the weight of the new boy.
    
    - _Step-by-step:_ The new average dropped by $0.5$ kg.
        
        New boy = Old Avg $(40) + [\text{New Total } (21) \times \text{Change } (-0.5)]$.
        
        New boy = $40 - 10.5 = \mathbf{29.5 \text{ kg}}$.
        
- **Advanced Example (SBI PO):** The average age of a committee of 8 members is 40 years. A member aged 55 retires and a new member joins. The average becomes 39 years. Find the age of the new member.
    
    - _60-second approach:_ This is a double shift. Total drop in average = $1$ year for 8 people. Total loss in the group's "sum" = $8 \times 1 = 8$ years.
        
        The guy who left took 55. The new guy must be 8 years _lighter_ to cause this deficit.
        
        New Member = $55 - 8 = \mathbf{47 \text{ years}}$.
        

### Type 2: Replacement Model

**Logic:** Number of people $N$ remains constant.

$$\text{Difference in Weight} = N \times \text{Change in Average}$$

- **Basic Example (Bank Prelims):** The average weight of 10 oarsmen in a boat is increased by 1.5 kg when one of the crew, who weighs 58 kg, is replaced by a new man. Find the weight of the new man.
    
    - _Step-by-step:_ The new man comes in and distributes 1.5 kg extra to all 10 people.
        
        Total extra weight brought = $10 \times 1.5 = 15$ kg.
        
        New man = Guy replaced $(58) + \text{Extra } (15) = \mathbf{73 \text{ kg}}$.
        
- **Advanced Example (CAT):** The average weight of a group of 20 people is $x$. A man weighing 80 kg leaves, replaced by two women weighing $w$ and $w+10$. The average increases by 2. If the new total members are 21, what is $x$? (Wait, N changed! This is a hybrid).
    
    - _60-second approach:_
        
        Old Sum = $20x$.
        
        New Sum = $20x - 80 + w + (w+10) = 20x + 2w - 70$.
        
        New Avg = $x + 2$. New N = 21.
        
        $20x + 2w - 70 = 21(x + 2) = 21x + 42$.
        
        $x = 2w - 112$. (Cannot be solved without $w$, data inadequate or secondary condition required in CAT). Let's do a pure replacement for CGL:
        
    - _CGL Mains:_ In a class of 50, one boy weighing 40 kg goes away, and at the same time another joins. If the average weight increases by 100g, find the new boy's weight.
        
        - $50 \times 0.1 \text{ kg} = 5$ kg extra. New boy = $40 + 5 = \mathbf{45 \text{ kg}}$.
            

### Type 3: Faulty Readings / Errors

**Logic:** Find the net error in the SUM, then divide by $N$ to find the net error in the AVERAGE.

- **Basic Example (Railways):** Average of 10 numbers is 30. It was later found that 15 and 23 were wrongly entered as 51 and 32. Find the correct average.
    
    - _Step-by-step:_
        
        Correct Sum should have: $+15 +23 = +38$.
        
        Wrong Sum actually had: $-51 -32 = -83$.
        
        Net correction = $+38 - 83 = -45$.
        
        Correction in Average = $\frac{-45}{10} = -4.5$.
        
        Correct Avg = $30 - 4.5 = \mathbf{25.5}$.
        

### Type 4: Consecutive Numbers / AP Series

**Logic:** Hack 3. The average is the middle number.

- **Advanced Example (CSAT):** The average of 7 consecutive even numbers is 36. Find the sum of the smallest and largest numbers.
    
    - _60-second approach:_ Do NOT find the numbers.
        
        Property of AP: The sum of the first and last term is always equal to twice the average. (Because Average = $\frac{First + Last}{2}$).
        
        Sum = $36 \times 2 = \mathbf{72}$.
        

### Type 5: Average Speed

**Logic:** Never average the speeds directly ($\frac{S_1+S_2}{2}$ is fatal). Use distance over time.

- **Advanced Example (CAT):** A car travels 1/3 of the total distance at 20 km/hr, 1/4 of the total distance at 30 km/hr, and the remaining distance at 50 km/hr. Find the average speed.
    
    - _60-second approach:_ Assume Total Distance = LCM of denominators (3, 4) and speeds (20, 30, 50). Let's take Distance = 600 km.
        
        Part 1: $\frac{1}{3}$ of 600 = 200 km @ 20 km/hr $\implies$ Time = 10 hrs.
        
        Part 2: $\frac{1}{4}$ of 600 = 150 km @ 30 km/hr $\implies$ Time = 5 hrs.
        
        Part 3: Remaining = $600 - (200 + 150) = 250$ km @ 50 km/hr $\implies$ Time = 5 hrs.
        
        Total Time = $10 + 5 + 5 = 20$ hrs.
        
        Average Speed = $\frac{600}{20} = \mathbf{30 \text{ km/hr}}$.
        

---

## 5. Common Pitfalls & Traps (Examiner's Mindset)

1. **The "Average of Speeds" Death Trap:**
    
    - _Trap:_ Go at 40 km/h, return at 60 km/h. Average speed = $\frac{40+60}{2} = 50$. (FATAL).
        
    - _Reality:_ Use $\frac{2xy}{x+y} = \frac{2 \times 40 \times 60}{100} = \mathbf{48 \text{ km/h}}$. You spend more _time_ driving slow, so the average pulls closer to the slower speed.
        
2. **The "Excluded Member" Sign Trap:**
    
    - _Trap:_ When a person leaves, and the average _drops_, students subtract to find the person's weight.
        
    - _Reality:_ If the average dropped when he left, it means he was taking a huge chunk of the weight with him. He was _heavier_ than the average. Add his share: Old Avg + (Remaining People $\times$ Drop).
        
3. **The Overlapping Term (Monday to Thursday vs Tuesday to Friday):**
    
    - _Trap:_ "Avg temp of Mon-Wed is 37. Avg temp of Tue-Thu is 34."
        
    - _Reality:_ Write the sum equations: $(M+T+W) - (T+W+Th) = 3 \times 37 - 3 \times 34$. The $T+W$ cancels out. $M - Th = 3 \times 3 = 9$.
        

---

## 6. High-Yield Practice Drill

**Q1 (Basic):** The average of 50 numbers is 38. If two numbers, 45 and 55, are discarded, what will be the average of the remaining numbers?

**Q2 (Moderate):** The average marks of a class of 35 children is 35. The marks of one of the students, who got 35, were incorrectly entered as 65. What is the correct average of the class?

**Q3 (Moderate-High):** The average age of 11 players of a cricket team is decreased by 2 months when two of them aged 17 years and 20 years are replaced by two new players. What is the average age of the new players?

**Q4 (High):** A person covers three equal distances at speeds of $10\text{ km/hr}, 15\text{ km/hr}, \text{ and } 30\text{ km/hr}$. Find his average speed for the whole journey.

**Q5 (Elite/CAT):** The average weight of boys in a class is 30 kg, and the average weight of girls is 20 kg. If the average weight of the whole class is 23.25 kg, what could be the possible strength of boys and girls respectively in the class? (A) 14 and 26 (B) 13 and 27 (C) 17 and 27 (D) 19 and 21.

---

### Detailed Logical Solutions

**Solution 1:**

- _Logic:_ Sum of 50 numbers = $50 \times 38 = 1900$.
    
- Discard $45 + 55 = 100$.
    
- New Sum = $1900 - 100 = 1800$.
    
- Remaining numbers = $48$.
    
- New Average = $\frac{1800}{48} = \frac{900}{24} = \frac{300}{8} = \mathbf{37.5}$.
    

**Solution 2:**

- _Logic:_ Deviation method.
    
- Wrong entry = 65. Correct entry should be 35.
    
- The sum has an "extra" 30 marks ($65 - 35$). We must subtract this 30.
    
- Correction in Average = $\frac{-30}{35 \text{ students}} = -\frac{6}{7}$.
    
- Correct Average = $35 - \frac{6}{7} = 34 \frac{1}{7} = \mathbf{34.14}$.
    

**Solution 3:**

- _Logic:_ Replacement double-shift.
    
- Decrease of 2 months across 11 players = total drop of $22$ months.
    
- The outgoing players take away $17 + 20 = 37$ years.
    
- For the average to drop, the incoming players must be _younger_ by exactly the total drop (22 months).
    
- Sum of new players = $37 \text{ years} - 22 \text{ months}$.
    
- $37 \text{ years} = 36 \text{ years } 12 \text{ months}$.
    
- $36 \text{ years } 12 \text{ months} - 22 \text{ months} = 36 \text{ years} - 10 \text{ months} = 35 \text{ years } 2 \text{ months}$.
    
- Average of new players = $\frac{35 \text{ years } 2 \text{ months}}{2} = \frac{34 \text{ years } 14 \text{ months}}{2} = \mathbf{17 \text{ years } 7 \text{ months}}$.
    

**Solution 4:**

- _Logic:_ Assume a distance that is the LCM of $10, 15, 30$.
    
- Let each equal distance = 30 km. Total Distance = $30 + 30 + 30 = 90$ km.
    
- Time 1 = $\frac{30}{10} = 3$ hrs. Time 2 = $\frac{30}{15} = 2$ hrs. Time 3 = $\frac{30}{30} = 1$ hr.
    
- Total Time = $3 + 2 + 1 = 6$ hrs.
    
- Average Speed = $\frac{90}{6} = \mathbf{15 \text{ km/hr}}$.
    

**Solution 5:**

- _Logic:_ This is an Alligation problem (which is just visual weighted averages).
    
- Boys (30) --- Girls (20)
    
- Center (23.25)
    
- Difference on Left (Girls ratio side) = $30 - 23.25 = 6.75$
    
- Difference on Right (Boys ratio side) = $23.25 - 20 = 3.25$
    
- Ratio of Boys : Girls = $3.25 : 6.75 = 325 : 675 = 13 : 27$.
    
- Looking at the options, **(B) 13 and 27** perfectly fits the ratio.
    

---

### Interactive Deviation Simulator (The Seesaw Method)

To truly internalize Hack 1, you must visualize how the "Assumed Average" forces positive and negative deviations to cancel out.

Use this tool to add random numbers to a dataset. Drag the "Assumed Average" line up and down. Watch how the net deviation behaves. When the net deviation hits exactly zero, you have found the true mathematical average. This is exactly how your brain should process DI charts in the exam.