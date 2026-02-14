# Objective: Break complex questions into smaller steps

### Selecting a Multi-Step Question:
"What is 25% of the sum of 40 and 60?"

---
### Model Output:
```
Let’s break it down step by step:

1. First, find the **sum of 40 and 60**
   40 + 60 = 100

2. Now, find **25% of 100**
   25% means 25 out of 100, or ( \frac{25}{100} )

   ( \frac{25}{100} \times 100 = 25 )

### Final Answer: **25**

Nice and clean! Want to try a slightly trickier percentage problem next? 😄
```

---

### Creating a prompt that questions the model to:
- Restate the problem
- Break it into smaller steps
- Solve each step before giving the final answer

--- 

### Model Output:
```
Alright, let’s tackle this step by step!

### 1. Restate the Problem

We are asked to find **25% of the sum of 40 and 60**.

---

### 2. Break It Into Smaller Steps

Step 1: Find the sum of 40 and 60.
Step 2: Find 25% of that sum.

---

### 3. Solve Each Step

**Step 1: Find the sum**

40 + 60 = 100

**Step 2: Find 25% of 100**

25% means 25 out of 100, or:

[
\frac{25}{100} \times 100
]

= 25

---

### Final Answer

**25% of the sum of 40 and 60 is 25.**
```

### Review:
Firstly, the final solution is correct, however, there were difference in the reasoning process for the multi step question without instruction or with instruction. The question with instruction solved it like a mentor, breaking it step by step, based on my reasoning instruction given to it. So, complex questions eventually became easy step by step explanation.

---