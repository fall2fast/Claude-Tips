# Effective Prompting with Claude

Tips for getting the best results when working with Claude.

## General Principles

### Be Specific
❌ **Vague:** "Help me with Python"
✅ **Better:** "Help me write a Python function that reads a CSV file and calculates the average of the 'price' column"

### Provide Context
Always mention:
- What you're trying to accomplish
- Your experience level
- Any constraints or requirements
- What you've already tried (if applicable)

### Ask for Explanations
Don't just get the answer—understand it!
- "Explain your reasoning"
- "Why did you choose this approach?"
- "What are the tradeoffs?"

## Code Requests

### Good Structure
1. Describe what you want the code to do
2. Mention the language/framework
3. Note any specific requirements
4. Ask for comments/explanation

**Example:**
```
I need a JavaScript function that:
- Takes an array of numbers
- Returns only the even numbers
- Keeps the original order
Please include comments explaining the logic.
```

### Iterative Approach
Start simple, then refine:
1. Get basic working version
2. Ask for improvements
3. Add error handling
4. Optimize if needed

## Debugging Help

### Share Relevant Info
- The error message (exact text)
- The code that's causing the issue
- What you expected vs. what happened
- Language/framework versions if relevant

### Example Format
```
I'm getting this error in Python:
[paste error]

Here's my code:
[paste code]

I expected it to [description], but instead it [what actually happens].
```

## Learning Mode

### Ask "Why" Questions
- "Why is this approach better than X?"
- "When would I use this pattern?"
- "What are common mistakes with this?"

### Request Examples
- "Can you show me 2-3 examples?"
- "What's a real-world use case?"

## Time-Savers

### Templates
Ask for reusable templates:
- "Give me a template for a Python CLI script"
- "What's a good structure for a React component?"

### Quick References
- "Show me common Git commands I'll use daily"
- "What are the most useful VS Code shortcuts?"

## What I've Learned

### Things That Work Well
- Breaking complex tasks into steps
- Asking Claude to explain like I'm a beginner
- Requesting code comments
- Asking for multiple approaches to compare

### Things to Avoid
- Being too vague
- Not mentioning my skill level
- Accepting code I don't understand
- Skipping the "why" behind solutions

### Double-Check Important Details
When working on something specific to you (usernames, file paths, project names), make sure Claude has the details right! A simple typo can cause confusion or errors.

**Example:** My GitHub username is `fall2fast` (with two L's) - if Claude gets it wrong, repository URLs won't work!

---

*Keep updating this as I learn what works best!*
