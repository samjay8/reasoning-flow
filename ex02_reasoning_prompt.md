# Objective: Use structured prompting to encourage reasoning

### A Math Problem:
"Calculate the factorial of 5"

---
### Model Output:
```
The factorial of 5 is **120**.

Factorial simply means multiplying the number by all positive integers below it down to 1:

5! = 5 × 4 × 3 × 2 × 1

Want to try 6! or 7! next? Let’s keep it going!
```

---
### Prompting the model:
"Let's think step by step before answering."

---

### Model Output:
```
Let’s break it down step by step:

1. Factorial of 5 (written as 5!) means multiplying 5 by every positive integer below it down to 1.
2. So:
   5! = 5 × 4 × 3 × 2 × 1
3. Multiply sequentially:

   * 5 × 4 = 20
   * 20 × 3 = 60
   * 60 × 2 = 120
   * 120 × 1 = 120

Final Answer: **120**

Factorials grow really fast — even 10! is already 3,628,800! Want to try a bigger one?
```
---
### Comparison
The output without instruction just gave a solution to the factorial, and an explantion of what factorial means, while the output with instruction gave a step-by-step solution before arriving at the final answer. 120!

---
