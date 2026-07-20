# Longest Valid Parentheses — Simple Explanation
 
## What is this problem asking?
 
You get a string made of only `(` and `)`.
You need to find the longest part of it that is "correctly formed" — meaning every `(` has a `)` after it in the right order.
 
Example:
```
Input:  ")()())"
Output: 4
```
Because `"()()"` (found inside the string) is the longest valid part.
 
## The Main Idea
 
We will use a **stack** (like a pile of plates — last one in, first one out).
 
But instead of storing `(` or `)` in the stack, we store their **positions (index numbers)**.
 
We also put `-1` in the stack at the very start. Think of `-1` as a marker that says "nothing has started yet."
 
## Going Through the String
 
We look at the string one character at a time.
 
### Case 1: If we see `(`
Just add its position to the stack.
 
Why? Because it might get matched by a `)` later.
 
### Case 2: If we see `)`
First, remove the top item from the stack (this is our "matching attempt").
 
Now check:
 
- **If the stack is empty now** → this `)` had no match. It's a broken point. So we add this position as a new marker.
- **If the stack still has something** → this `)` found its match! The current valid part ends here. Its length is the current position minus the position now on top of the stack.
That's it. We keep doing this for the whole string, and we keep track of the biggest length we find.
 
## Example Walkthrough
 
String: `")()())"`
 
| Position | Character | What we do | Stack becomes | Best length so far |
|----------|-----------|-------------|----------------|----------------------|
| - | - | start | [-1] | 0 |
| 0 | `)` | no match → add 0 as marker | [0] | 0 |
| 1 | `(` | add position | [0, 1] | 0 |
| 2 | `)` | matched! length = 2-0 = 2 | [0] | 2 |
| 3 | `(` | add position | [0, 3] | 2 |
| 4 | `)` | matched! length = 4-0 = 4 | [0] | 4 |
| 5 | `)` | no match → add 5 as marker | [5] | 4 |
 
**Final Answer: 4**
 
## Why Does This Work?
 
- The stack keeps track of open brackets that are still "waiting" for a partner.
- When a `)` finds its partner, we measure the distance from now back to the last "broken point." That gives us the length of the correct part.
- When a `)` has no partner, that spot becomes a new starting line — nothing before it can count anymore.
## Sample Run
 
If you enter the string `)()())`, the program will tell you the longest valid parentheses substring has a length of 4.
 
## Time and Space
 
- **Time:** O(n) → we go through the string only once.
- **Space:** O(n) → the stack can hold up to n positions in the worst case.
## Simple Edge Cases
 
- Empty string → answer is `0`.
- Only `(` or only `)` → answer is `0` (nothing matches).
- Fully matched string like `"(())"` → whole string counts.
 
