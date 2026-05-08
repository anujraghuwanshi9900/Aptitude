Welcome to the core engine of Algebra. Every single topic you have learned so far—Percentages, Time & Work, Ages—eventually boils down to forming an **Equation**.

But there is a massive difference between _solving_ an equation and _cracking_ an equation. High-school students solve step-by-step; elite aspirants use sign matrices, substitution, and root symmetries to bypass the calculation entirely. Bank PO and CAT examiners use Equations to test your speed and algebraic maturity.

Let’s dismantle this topic completely.

---

## 1. The Core Concept (Ground Zero)

### The Layman's Definition

An equation is simply a balanced weighing scale. The "equals" sign ($=$) is the fulcrum. Whatever is on the left weighs exactly the same as whatever is on the right.

- **Linear Equations (The Straight Path):** The unknown variable ($x$) has no power (it's just $x^1$). It represents a straight line. There is only **one** hidden value that balances the scale.
    
- **Quadratic Equations (The U-Turn):** The unknown variable has a square ($x^2$). It represents a parabola (a U-shape) that cuts the ground in **two** places. Therefore, there are always **two** hidden values (called "roots") that balance the scale.
    

### The Strict Mathematical Definition

- **Linear Equation in Two Variables:** $ax + by + c = 0$ (where $a$ and $b$ are not both zero).
    
- **Quadratic Equation:** $ax^2 + bx + c = 0$ (where $a \neq 0$). The values of $x$ that satisfy this equation are its roots, typically denoted as $\alpha$ and $\beta$.
    

### Why Examiners Test This

Examiners use linear equations to test your **language-to-math translation** (word problems). They use quadratic equations to test your **pattern recognition and relational logic** (Can you tell if $x > y$ without actually finding the exact values of $x$ and $y$?).

---

## 2. Master Formulas & Properties

### Linear Equation Properties (System of Two Equations)

Given $a_1x + b_1y + c_1 = 0$ and $a_2x + b_2y + c_2 = 0$:

- **Unique Solution (Intersecting Lines):** $\frac{a_1}{a_2} \neq \frac{b_1}{b_2}$
    
- **Infinite Solutions (Overlapping Lines):** $\frac{a_1}{a_2} = \frac{b_1}{b_2} = \frac{c_1}{c_2}$
    
- **No Solution (Parallel Lines):** $\frac{a_1}{a_2} = \frac{b_1}{b_2} \neq \frac{c_1}{c_2}$
    

### Quadratic Master Formulas

Given $ax^2 + bx + c = 0$:

- **The Sridharacharya Formula:**
    
    $$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$
    
- **The Discriminant ($D$):** $D = b^2 - 4ac$
    
    - If $D > 0$: Roots are Real and Distinct.
        
    - If $D = 0$: Roots are Real and Equal (Perfect Square).
        
    - If $D < 0$: Roots are Imaginary/Complex.
        
- **Sum of Roots ($\alpha + \beta$):**
    
    $$\alpha + \beta = -\frac{b}{a}$$
    
- **Product of Roots ($\alpha \beta$):**
    
    $$\alpha \beta = \frac{c}{a}$$
    
- **Equation Formation:** If roots are given, the equation is:
    
    $$x^2 - (\text{Sum of Roots})x + (\text{Product of Roots}) = 0$$
    

---

## 3. Ninja Techniques, Shortcuts, & Hacks

### Hack 1: The "Magic Sign" Matrix (The SBI PO Lifesaver)

In Bank PO exams, you get 5 Quadratic Comparison questions ($x$ vs $y$). You can solve 2 out of 5 in **two seconds** just by looking at the signs of $b$ and $c$ in $ax^2 + bx + c = 0$. You do not need to calculate the roots!

- If equation is $+,+ \implies$ Both roots are Negative (**$-$ , $-$**)
    
- If equation is $-,+ \implies$ Both roots are Positive (**$+$ , $+$**)
    
- If equation is $+,- \implies$ Roots are Negative & Positive (**$-$ , $+$**) _(Larger numerical root gets $-$)_
    
- If equation is $-,- \implies$ Roots are Positive & Negative (**$+$ , $-$**) _(Larger numerical root gets $+$)_
    

_Elite Application:_ If Eq I is $x^2 - 5x + 6 = 0$ ($-,+$) and Eq II is $y^2 + 7y + 12 = 0$ ($+,+$).

Without solving, $x$ roots are $(+,+)$ and $y$ roots are $(-,-)$. Therefore, **$x > y$ instantly.**

### Hack 2: The Two-Digit Number Cheat Code

In word problems about a two-digit number, the number is ALWAYS written as **$10x + y$**. When the digits are reversed, it becomes **$10y + x$**.

- _The Shortcut:_ The difference between any two-digit number and its reversed number is ALWAYS a multiple of $9$.
    
    $$\text{Difference} = 9(x - y)$$
    
- The sum of any two-digit number and its reversed number is ALWAYS a multiple of $11$.
    
    $$\text{Sum} = 11(x + y)$$
    

### Hack 3: The Options Substitution (For Complex Word Problems)

If a linear word problem takes more than 3 lines to read, **do not write the equation**. Let the options do the heavy lifting. Test the final condition of the options.

---

## 4. The Exhaustive Typology (ALL Types of Problems)

### 📌 Index of Problem Types

1. **Linear Word Translations** (Fractions, Animals in a field)
    
2. **The Two-Digit Reversal** (Sum and differences of digits)
    
3. **Quadratic Factorization** (Finding roots quickly)
    
4. **Quadratic Inequalities** ($x$ vs $y$ comparisons - Bank PO special)
    
5. **Root Symmetries** (Finding values of $\alpha^2 + \beta^2$ without solving)
    
6. **Higher Degree Disguises** (Equations like $x^4 - 13x^2 + 36 = 0$)
    

---

### Type 1: Linear Word Translations

**Logic:** Map the English directly to variables.

- **Basic Example (SSC CHSL):** In a zoo, there are rabbits and pigeons. If heads are counted, there are 200. If legs are counted, there are 580. How many pigeons are there?
    
    - _Step-by-step:_ Let Rabbits = $R$, Pigeons = $P$.
        
        Heads: $R + P = 200$
        
        Legs: $4R + 2P = 580$
        
        Multiply first eq by 2: $2R + 2P = 400$.
        
        Subtract: $(4R + 2P) - (2R + 2P) = 580 - 400 \implies 2R = 180 \implies R = 90$.
        
        Pigeons = $200 - 90 = 110$.
        
- **Advanced Example (CSAT - The Shift Hack):**
    
    - _60-second approach:_ Assume ALL 200 animals are pigeons. Total legs would be $200 \times 2 = 400$.
        
        But we have 580 legs. Extra legs = $180$.
        
        Each rabbit gives 2 extra legs.
        
        Number of rabbits = $\frac{180}{2} = 90$. Pigeons = 110. (Zero equations written).
        

### Type 2: The Two-Digit Reversal

**Logic:** Use Hack 2. $\text{Diff} = 9(x-y)$.

- **Basic Example (State Exams):** The difference between a two-digit number and the number obtained by interchanging the digits is 36. What is the difference between the digits?
    
    - _Step-by-step:_ Use shortcut. $9(x - y) = 36 \implies x - y = 4$.
        

### Type 3: Quadratic Inequalities (Bank PO)

**Logic:** Compare the roots using the Magic Sign Matrix or rapid factorization.

- **Advanced Example (SBI PO Mains):**
    
    I. $2x^2 - 11x + 15 = 0$
    
    II. $4y^2 - 13y + 9 = 0$
    
    Establish relation: (A) $x>y$ (B) $x<y$ (C) $x \geq y$ (D) $x \leq y$ (E) $x=y$ or No relation.
    
    - _60-second approach:_
        
        Eq I ($-,+$) $\implies$ Roots are $(+,+)$. Product $= 2 \times 15 = 30$. Sum $= 11$. Numbers are $6, 5$. Roots for $x = \frac{6}{2}, \frac{5}{2} \implies 3, 2.5$.
        
        Eq II ($-,+$) $\implies$ Roots are $(+,+)$. Product $= 4 \times 9 = 36$. Sum $= 13$. Numbers are $9, 4$. Roots for $y = \frac{9}{4}, \frac{4}{4} \implies 2.25, 1$.
        
        Compare: $3 > 2.25$; $3 > 1$; $2.5 > 2.25$; $2.5 > 1$.
        
        Since every value of $x$ is greater than every value of $y$, **Answer is $x > y$**.
        

### Type 4: Root Symmetries

**Logic:** Never find the actual roots. Use $(\alpha + \beta)$ and $(\alpha \beta)$ identities.

Identities to memorize:

- $\alpha^2 + \beta^2 = (\alpha + \beta)^2 - 2\alpha\beta$
    
- $\alpha^3 + \beta^3 = (\alpha + \beta)^3 - 3\alpha\beta(\alpha + \beta)$
    
- **Advanced Example (CAT):** If $\alpha$ and $\beta$ are roots of $3x^2 - 5x + 2 = 0$, find the value of $\frac{\alpha}{\beta} + \frac{\beta}{\alpha}$.
    
    - _60-second approach:_
        
        Sum $= \frac{5}{3}$. Product $= \frac{2}{3}$.
        
        Expression is $\frac{\alpha^2 + \beta^2}{\alpha\beta} = \frac{(\alpha+\beta)^2 - 2\alpha\beta}{\alpha\beta}$.
        
        Plug in: $\frac{(25/9) - (4/3)}{2/3} = \frac{(25-12)/9}{2/3} = \frac{13/9}{2/3} = \frac{13}{6}$.
        

---

## 5. Common Pitfalls & Traps (Examiner's Mindset)

1. **The Variable Cancellation Trap (Fatal):**
    
    - _Trap:_ $x^2 = 5x$. The student cuts $x$ from both sides and writes $x = 5$.
        
    - _Reality:_ You just lost a root and 2 marks. Bring it to one side: $x^2 - 5x = 0 \implies x(x - 5) = 0$. Roots are $x = 0$ AND $x = 5$. **Never cancel a variable; factor it out.**
        
2. **The Square Root vs. Square Trap:**
    
    - _Trap:_ Eq I: $x^2 = 25$. Eq II: $y = \sqrt{25}$. Student assumes $x = y = 5$.
        
    - _Reality:_ $x^2 = 25 \implies x = +5, -5$ (Two roots). But $\sqrt{25}$ is a _principal_ square root, which is ONLY $+5$. So $y = 5$. Relation is $x \leq y$.
        
3. **The "No Relation" Blindspot in Bank PO:**
    
    - _Trap:_ If $x = 4, 2$ and $y = 5, 3$. Student gets confused.
        
    - _Reality:_ $4 < 5$, but $4 > 3$. The moment the arrows cross directions ($>$ and $<$), the answer is ALWAYS "Relationship cannot be established".
        

---

## 6. High-Yield Practice Drill

**Q1 (Basic Linear):** A fraction becomes $1/3$ when $1$ is subtracted from the numerator and it becomes $1/4$ when $8$ is added to its denominator. Find the fraction.

**Q2 (Moderate Word):** The sum of the digits of a two-digit number is 15. The number obtained by interchanging the digits exceeds the given number by 9. Find the number.

**Q3 (Moderate Quadratic):** Find the quadratic equation whose roots are reciprocal to the roots of the equation $2x^2 - 5x + 3 = 0$.

**Q4 (High / SBI PO):**

I. $3x^2 - 13x + 14 = 0$

II. $3y^2 - 17y + 24 = 0$

Compare $x$ and $y$.

**Q5 (Elite/CAT):** Find the number of real solutions of the equation $|x|^2 - 5|x| + 6 = 0$.

---

### Detailed Logical Solutions

**Solution 1:**

- _Logic:_ Let fraction be $x/y$.
    
- Eq 1: $\frac{x-1}{y} = \frac{1}{3} \implies 3x - 3 = y \implies 3x - y = 3$.
    
- Eq 2: $\frac{x}{y+8} = \frac{1}{4} \implies 4x = y + 8 \implies 4x - y = 8$.
    
- Subtract Eq 1 from Eq 2: $(4x - y) - (3x - y) = 8 - 3 \implies x = 5$.
    
- Put $x=5$ in Eq 1: $15 - 3 = y \implies y = 12$.
    
- Fraction is **$5/12$**.
    

**Solution 2:**

- _Logic:_ Reversed number exceeds original by 9.
    
- $\text{Diff} = 9(y - x) = 9 \implies y - x = 1$ (Where $y$ is tens digit of the _new_ number, meaning the original units digit is bigger by 1).
    
- Sum of digits: $x + y = 15$.
    
- Solve: $2y = 16 \implies y = 8$. $x = 7$.
    
- Original number has $x$ as tens digit (smaller) and $y$ as units digit (larger).
    
- Original Number = **78**. (Check: $87 - 78 = 9$).
    

**Solution 3:**

- _Logic:_ Ninja trick for reciprocal roots. If roots of $ax^2+bx+c=0$ are $\alpha, \beta$, then the equation with roots $1/\alpha, 1/\beta$ is formed simply by **swapping $a$ and $c$**.
    
- Original: $2x^2 - 5x + 3 = 0$.
    
- Swap $2$ and $3$.
    
- New Equation: **$3x^2 - 5x + 2 = 0$**.
    

**Solution 4:**

- _Logic:_ Fast factorization.
    
- Eq I: Product $= 42$, Sum $= -13$. Numbers are $-6, -7$. Roots $x = \frac{6}{3}, \frac{7}{3} \implies x = 2, 2.33$.
    
- Eq II: Product $= 72$, Sum $= -17$. Numbers are $-8, -9$. Roots $y = \frac{8}{3}, \frac{9}{3} \implies y = 2.66, 3$.
    
- Compare: $2 < 2.66$; $2 < 3$; $2.33 < 2.66$; $2.33 < 3$.
    
- All values of $x$ are strictly less than $y$.
    
- **Answer: $x < y$**.
    

**Solution 5:**

- _Logic:_ Treat $|x|$ as a single variable $t$.
    
- Let $|x| = t$. Equation becomes $t^2 - 5t + 6 = 0$.
    
- Factorize: $(t - 2)(t - 3) = 0 \implies t = 2$ or $t = 3$.
    
- Substitute back: $|x| = 2 \implies x = 2, -2$.
    
- Substitute back: $|x| = 3 \implies x = 3, -3$.
    
- There are **4 real solutions** ($2, -2, 3, -3$).
    

---

### The Sign Matrix Interactive Visualizer

To truly dominate Bank PO quadratic comparisons, Hack 1 must become reflex. You should not be writing equations; your brain should see the $+,-$ pattern and instantly map it to the roots.

Use this visualizer to adjust the coefficients $b$ and $c$ of $x^2 + bx + c = 0$. Watch how the signs of the roots instantly conform to the matrix rules we discussed, regardless of the exact numbers used.