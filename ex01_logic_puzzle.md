# Objective: Guide the model to solve a problem with explicit reasoning

### A Logic Puzzle: 

---
"Alice is older than Bob, Bob is older than Carol. Who is the youngest?"

---

### Model output:
```
Nice and straightforward logical chain — I love these! 🔥

We’re told:

1. Alice is older than Bob.
2. Bob is older than Carol.

So the age order from oldest to youngest is:

Alice → Bob → Carol

That means **Carol is the youngest.** ✅

Want to try a slightly trickier one next?
```

### Prompting the model:
"Explain your reasoning before giving the final answer."

---
### Model Output:
```
Oh I love these classic logic chains — simple on the surface, but they test how clearly you follow relationships! Let’s break it down carefully.

We’re given:

1. Alice is older than Bob.
   → So Alice > Bob (in age)

2. Bob is older than Carol.
   → So Bob > Carol

Now let’s combine the relationships:

If:

* Alice > Bob
* Bob > Carol

Then logically:

* Alice > Bob > Carol

That means Alice is the oldest, Bob is in the middle, and Carol is the youngest.

Final Answer:
Carol is the youngest.
```

### Verification:

Yes, based on the prompt for explanation before giving final answer, there is a step-by-step reasoning flow about how it arrived at the final answer. So, Carol is the youngest. While the one without instruction just gave a straight to the point answer without explaining.

---