Welcome to the casino. If Equations was the engine of Algebra, **Probability is the science of controlled gambling.**

Many students are terrified of Probability and Combinatorics. They skip it. This is a fatal error. Examiners love Probability because it cannot be solved by rote memorization; it requires pure, crystal-clear logical mapping. The math itself is literally just basic division and multiplication. If you can count, you can master Probability.

Let’s stack the deck in your favor.

---

## 1. The Core Concept (Ground Zero)

### The Layman's Definition

Imagine a bag with 3 Red apples and 7 Green apples. Total = 10 apples.

If you close your eyes and pull one out, what are your chances of getting a Red apple?

You have 3 "winning" scenarios out of 10 "possible" scenarios. Your chance is $\frac{3}{10}$ or 30%.

That is Probability. It is simply **the number of things you WANT divided by the number of things that COULD happen.**

### The Strict Mathematical Definition

The probability of an event $E$ occurring is defined as:

$$P(E) = \frac{n(E)}{n(S)}$$

_(Where $n(E)$ is the number of favorable outcomes, and $n(S)$ is the Sample Space, or total possible outcomes)._

- Probability is always a fraction between $0$ (Impossible) and $1$ (Certain certainty).
    
- The sum of all possible probabilities in a system is exactly $1$.
    

### Why Examiners Test This

They are testing your **case exhaustion and risk assessment logic.** Can you map out all possible scenarios without double-counting? Can you identify the "hidden" cases (like drawing a King that is _also_ a Heart)? This separates the meticulous thinkers from the sloppy ones.

---

## 2. Master Formulas & Properties

- **The Complementary Rule:**
    
    $$P(E) + P(E') = 1$$
    
    _(The probability of an event happening + probability of it NOT happening = 1)._
    
- **The Addition Rule (The "OR" Logic):**
    
    $$P(A \cup B) = P(A) + P(B) - P(A \cap B)$$
    
    _(If you want A or B, add their probabilities, but subtract the overlap so you don't double count)._
    
- **The Multiplication Rule (The "AND" Logic):**
    
    - **Independent Events:** (Coin 1 doesn't care about Coin 2) $\implies P(A \cap B) = P(A) \times P(B)$.
        
    - **Dependent Events:** (Drawing cards _without_ replacement) $\implies P(A \cap B) = P(A) \times P(B|A)$. _(Where $P(B|A)$ is the probability of B given A has already happened)._
        
- **Combinatorics Bridge (Selection):** To select $r$ items from a pool of $n$ items, use Combinations:
    
    $${}^nC_r = \frac{n!}{r!(n-r)!}$$
    

---

## 3. Ninja Techniques, Shortcuts, & Hacks

### Hack 1: The "At Least One" Reverse Trick (The Ultimate Time Saver)

If a question asks for the probability of getting "At least one" of something, **NEVER calculate it directly**. Calculating exactly 1, exactly 2, exactly 3... takes forever.

- _The Hack:_
    
    $$P(\text{At least 1}) = 1 - P(\text{None})$$
    
- _Example:_ Coin tossed 5 times. P(At least 1 Head) = $1 - P(\text{All Tails}) = 1 - \frac{1}{32} = \mathbf{\frac{31}{32}}$. Solved in 2 seconds.
    

### Hack 2: The Two-Dice Pyramid Matrix

Examiners love asking about the sum of two rolled dice. Do not count on your fingers. Memorize this pyramid. The sum of 7 is the king of dice (highest probability).

- **Sums:** $2, 3, 4, 5, 6, \mathbf{7}, 8, 9, 10, 11, 12$
    
- **Ways:** $1, 2, 3, 4, 5, \mathbf{6}, 5, 4, 3, 2, 1$
    
- _Example:_ What is the probability of a sum of 9? Look at the pyramid. 9 is symmetric to 5. It has 4 ways. Answer: $\frac{4}{36} = \frac{1}{9}$.
    

### Hack 3: The Language Cipher (AND vs OR)

Translate the English carefully before doing any math.

- Whenever you say the word **AND**, put a **Multiply ($\times$)** sign.
    
- Whenever you say the word **OR**, put an **Addition ($+$)** sign.
    

---

## 4. The Exhaustive Typology (ALL Types of Problems)

### 📌 Index of Problem Types

1. **Coin Tosses** (Sample spaces of $2^n$)
    
2. **Dice Rolling** (Single, double, and sum grids)
    
3. **Playing Cards** (Suits, Face cards, intersections)
    
4. **Urns and Balls** (With vs. Without Replacement)
    
5. **Truth/Lie & Shooting Models** (Independent success rates)
    

---

### Type 1: Coin Tosses

**Logic:** Total outcomes for $n$ coins is $2^n$. Write out the sample space for up to 3 coins. For 4 or more, use Combinatorics (${}^nC_r$).

- **Basic Example (SSC CHSL):** 3 coins are tossed. Find the probability of getting exactly 2 Heads.
    
    - _Step-by-step:_ Total outcomes = $2^3 = 8$.
        
        Favorable: (HHT, HTH, THH) = 3.
        
        Probability = $\mathbf{\frac{3}{8}}$.
        
- **Advanced Example (CSAT):** 6 fair coins are tossed. What is the probability of getting at least 4 Heads?
    
    - _60-second approach:_ Use ${}^nC_r$. We want 4 Heads OR 5 Heads OR 6 Heads.
        
        Favorable = ${}^6C_4 + {}^6C_5 + {}^6C_6 = 15 + 6 + 1 = 22$.
        
        Total = $2^6 = 64$.
        
        Probability = $\frac{22}{64} = \mathbf{\frac{11}{32}}$.
        

### Type 2: Dice Rolling

**Logic:** Total outcomes for $n$ dice is $6^n$. Use Hack 2 for sums of two dice.

- **Basic Example (Railways):** Two dice are thrown. What is the probability that the sum is a multiple of 5?
    
    - _Step-by-step:_ Multiples of 5 up to 12 are Sum 5 and Sum 10.
        
        From the Pyramid: Sum 5 has 4 ways. Sum 10 has 3 ways.
        
        Total favorable = $4 + 3 = 7$.
        
        Probability = $\mathbf{\frac{7}{36}}$.
        
- **Advanced Example (CAT):** A and B throw a pair of dice successively. A wins if he throws a sum of 7. B wins if he throws a sum of 6. If A starts, what is A's probability of winning? (Infinite Geometric Progression Trap).
    
    - _60-second approach:_ P(A wins directly) = Sum 7 = $\frac{6}{36} = \frac{1}{6}$. P(A fails) = $\frac{5}{6}$.
        
        P(B wins directly) = Sum 6 = $\frac{5}{36}$. P(B fails) = $\frac{31}{36}$.
        
        A can win on 1st throw, OR (A fails AND B fails AND A wins on 3rd), OR...
        
        Infinite Series: $\frac{1}{6} + \left(\frac{5}{6} \times \frac{31}{36} \times \frac{1}{6}\right) + ...$
        
        Sum of infinite GP = $\frac{a}{1 - r} = \frac{1/6}{1 - (155/216)} = \frac{1/6}{61/216} = \frac{36}{61}$.
        

### Type 3: Playing Cards

**Logic:** Know the deck. 52 cards $\rightarrow$ 26 Red (13 Hearts, 13 Diamonds) and 26 Black (13 Spades, 13 Clubs). **Face cards** are ONLY Jacks, Queens, and Kings ($3 \times 4 = 12$). The Ace is NOT a face card.

- **Basic Example (Bank Prelims):** One card is drawn. What is the probability it is either a King OR a Spade?
    
    - _Step-by-step:_ Use the Addition formula. $P(K \cup S) = P(K) + P(S) - P(K \cap S)$.
        
        $\frac{4}{52} + \frac{13}{52} - \frac{1}{52}$ (The King of Spades is counted twice!).
        
        Answer: $\frac{16}{52} = \mathbf{\frac{4}{13}}$.
        
- **Advanced Example (SBI PO):** Two cards are drawn together. Find the probability that both are Kings or both are Queens.
    
    - _60-second approach:_
        
        Both Kings = $\frac{{}^4C_2}{{}^{52}C_2} = \frac{6}{1326}$.
        
        Both Queens = $\frac{{}^4C_2}{{}^{52}C_2} = \frac{6}{1326}$.
        
        OR means Add. $\frac{6 + 6}{1326} = \frac{12}{1326} = \mathbf{\frac{2}{221}}$.
        

### Type 4: Urns and Balls

**Logic:** The phrasing is everything. "With replacement" means denominators stay the same. "Without replacement" (or "drawn simultaneously") means the denominator shrinks by 1 each time.

- **Basic Example (SSC CGL):** A bag has 5 Red and 4 Blue balls. Two balls are drawn one after another _without_ replacement. Find probability both are Red.
    
    - _Step-by-step:_ P(1st is Red) = $\frac{5}{9}$.
        
        Bag now has 4 Red, 4 Blue (Total 8).
        
        P(2nd is Red) = $\frac{4}{8} = \frac{1}{2}$.
        
        AND means multiply: $\frac{5}{9} \times \frac{1}{2} = \mathbf{\frac{5}{18}}$.
        
- **Advanced Example (CSAT):** An urn contains 6 Red, 4 White, and 5 Blue balls. Three balls are drawn _at random_. What is the probability that they are not of the same color?
    
    - _60-second approach:_ Use the Reverse Trick.
        
        P(Not same color) = $1 - P(\text{All 3 are same color})$.
        
        P(All same) = P(All Red) OR P(All White) OR P(All Blue).
        
        Total ways = ${}^{15}C_3 = \frac{15 \times 14 \times 13}{3 \times 2 \times 1} = 455$.
        
        All Red = ${}^6C_3 = 20$. All White = ${}^4C_3 = 4$. All Blue = ${}^5C_3 = 10$.
        
        Total ways for all same = $20 + 4 + 10 = 34$.
        
        P(All same) = $\frac{34}{455}$.
        
        Answer: $1 - \frac{34}{455} = \mathbf{\frac{421}{455}}$.
        

### Type 5: Truth/Lie & Shooting Models

**Logic:** Two separate entities doing independent actions. Form the cases of agreement or success.

- **Advanced Example (CGL Mains):** A speaks truth in 75% of cases and B in 80% of cases. In what percentage of cases are they likely to contradict each other?
    
    - _60-second approach:_ Contradiction happens when (A tells truth AND B lies) OR (A lies AND B tells truth).
        
        $P(A_{True}) = \frac{3}{4}, P(A_{Lie}) = \frac{1}{4}$.
        
        $P(B_{True}) = \frac{4}{5}, P(B_{Lie}) = \frac{1}{5}$.
        
        Case 1: $\frac{3}{4} \times \frac{1}{5} = \frac{3}{20}$.
        
        Case 2: $\frac{1}{4} \times \frac{4}{5} = \frac{4}{20}$.
        
        Add them: $\frac{3}{20} + \frac{4}{20} = \frac{7}{20}$.
        
        Percentage = $\frac{7}{20} \times 100 = \mathbf{35\%}$.
        

---

## 5. Common Pitfalls & Traps (Examiner's Mindset)

1. **The Double-Counting Death Trap:**
    
    - _Trap:_ "Probability of a Heart or a Face Card". Students do $\frac{13}{52} + \frac{12}{52} = \frac{25}{52}$.
        
    - _Reality:_ The Jack, Queen, and King of Hearts are both! You must subtract the intersection (3 cards). Correct is $\frac{13 + 12 - 3}{52} = \mathbf{\frac{22}{52}}$.
        
2. **Replacement Ignorance:**
    
    - _Trap:_ The question says "Two cards are drawn." Student calculates $\frac{x}{52} \times \frac{y}{52}$.
        
    - _Reality:_ "Drawn" (simultaneously) ALWAYS implies _Without Replacement_. The second denominator must be $51$. Use Combinations (${}^nC_r$) to avoid this trap completely.
        
3. **Confusing "Mutually Exclusive" with "Independent":**
    
    - _Independent:_ Coin A and Coin B. One doesn't affect the other. $P(A \cap B) = P(A) \times P(B)$.
        
    - _Mutually Exclusive:_ Being dead and being alive. Cannot happen together. $P(A \cap B) = \mathbf{0}$.
        

---

## 6. High-Yield Practice Drill

**Q1 (Basic):** 4 coins are tossed. What is the probability of getting at most 1 tail?

**Q2 (Moderate):** Two dice are thrown simultaneously. What is the probability of getting a sum that is a prime number?

**Q3 (Moderate-High):** A bag contains 4 red balls, 5 black balls, and 3 yellow balls. 3 balls are drawn at random. What is the probability that exactly 2 are black?

**Q4 (High / SBI PO):** From a pack of 52 cards, 2 cards are drawn at random. What is the probability that either both are red or both are Kings?

**Q5 (Elite / CAT):** A box contains 10 electric bulbs, out of which 4 are defective. Two bulbs are chosen at random from this box. The probability that at least one of these is defective is?

---

### Detailed Logical Solutions

**Solution 1:**

- _Logic:_ "At most 1 tail" means exactly 0 tails OR exactly 1 tail.
    
- 0 tails means all 4 are Heads = 1 way (HHHH).
    
- 1 tail means 3 Heads and 1 Tail = 4 ways (THHH, HTHH, HHTH, HHHT).
    
- Total favorable = $1 + 4 = 5$. Total outcomes = $2^4 = 16$.
    
- Answer: $\mathbf{\frac{5}{16}}$.
    

**Solution 2:**

- _Logic:_ Prime sums between 2 and 12 are: 2, 3, 5, 7, 11.
    
- Look at the Hack 2 Pyramid.
    
- Ways for sum 2 = 1.
    
- Ways for sum 3 = 2.
    
- Ways for sum 5 = 4.
    
- Ways for sum 7 = 6.
    
- Ways for sum 11 = 2.
    
- Total favorable = $1 + 2 + 4 + 6 + 2 = 15$. Total outcomes = 36.
    
- Answer: $\frac{15}{36} = \mathbf{\frac{5}{12}}$.
    

**Solution 3:**

- _Logic:_ Use Combinatorics. Total balls = 12. We want exactly 2 black AND 1 non-black.
    
- Non-black balls = $4 \text{ (red)} + 3 \text{ (yellow)} = 7$.
    
- Ways to pick 2 black from 5 = ${}^5C_2 = 10$.
    
- Ways to pick 1 non-black from 7 = ${}^7C_1 = 7$.
    
- Total favorable ways = $10 \times 7 = 70$.
    
- Total ways to draw 3 from 12 = ${}^{12}C_3 = \frac{12 \times 11 \times 10}{3 \times 2 \times 1} = 220$.
    
- Answer: $\frac{70}{220} = \mathbf{\frac{7}{22}}$.
    

**Solution 4:**

- _Logic:_ Use Addition Rule $P(A \cup B) = P(A) + P(B) - P(A \cap B)$.
    
- Let A = Both are Red. Ways = ${}^{26}C_2 = 325$.
    
- Let B = Both are Kings. Ways = ${}^4C_2 = 6$.
    
- Let $A \cap B$ = Both are Red AND Kings (i.e., the King of Hearts and King of Diamonds). Ways = ${}^2C_2 = 1$.
    
- Favorable = $325 + 6 - 1 = 330$.
    
- Total ways = ${}^{52}C_2 = 1326$.
    
- Answer: $\frac{330}{1326} = \mathbf{\frac{55}{221}}$.
    

**Solution 5:**

- _Logic:_ Reverse Trick! "At least one defective" is a pain to calculate.
    
- P(At least 1 defective) = $1 - P(\text{None are defective})$.
    
- "None defective" means BOTH are good.
    
- Good bulbs = $10 - 4 = 6$.
    
- P(Both good) = $\frac{{}^6C_2}{{}^{10}C_2} = \frac{15}{45} = \frac{1}{3}$.
    
- Answer: $1 - \frac{1}{3} = \mathbf{\frac{2}{3}}$.
    

---

### The Casino Floor: Dice Sum Visualizer

To truly burn Hack 2 (The Dice Pyramid) into your visual memory, you need to see how probability distributions form a bell curve.

Use this simulator. Look at the theoretical probability (the perfect pyramid). Then, press "Roll Dice" to simulate real-world gambling. Notice how the empirical (actual) results always gravitate toward the Number 7 as the volume of rolls increases. This is the Law of Large Numbers, and it is the foundation of every probability question.