# General Coding Wisdom

Cross-language tips and principles that apply everywhere.

## Problem-Solving Approach

### When Stuck
1. **Read the error message** - It usually tells you what's wrong
2. **Check the basics** - Typos, file saved, correct file open
3. **Simplify** - Comment out code until it works, then add back
4. **Search** - Google the error message
5. **Ask Claude** - Provide the error and relevant code
6. **Take a break** - Sometimes you just need fresh eyes

### Debugging Strategy
```
1. Reproduce the bug consistently
2. Isolate where it happens
3. Form a hypothesis about why
4. Test the hypothesis
5. Fix and verify
```

## Code Quality

### Make It Work, Then Make It Good
1. **First:** Get it working (even if messy)
2. **Second:** Make it readable
3. **Third:** Make it efficient (if needed)

Don't over-optimize too early!

### Readability Matters
```python
# Bad: What does this do?
r = [x for x in d if x > 0]

# Good: Clear and understandable
positive_numbers = [num for num in data if num > 0]
```

**Remember:** Code is read more often than it's written.

### Comments

**When to comment:**
- Why you chose an approach
- Complex logic that isn't obvious
- Workarounds for bugs/issues
- TODOs for future improvements

**When NOT to comment:**
```python
# Bad: Comment just restates the code
x = x + 1  # Increment x by 1

# Good: Code is self-explanatory
user_count += 1
```

## Learning Strategies

### The 20-Minute Rule
If you're stuck for more than 20 minutes:
- Take a break
- Ask for help
- Try a different approach

Don't waste hours banging your head against the wall.

### Build to Learn
- **Reading code < Writing code**
- **Tutorials < Projects**
- **Theory < Practice**

Start small, build things, learn by doing.

### Keep a Learning Log
This repository IS my learning log! Document:
- Problems I solved
- Mistakes I made
- "Aha!" moments
- Useful resources

## Best Practices

### Naming Things
```python
# Bad names
x = 5
data = load()
func()

# Good names
max_retries = 5
user_data = load_user_profile()
calculate_total_price()
```

**Rules:**
- Variables: descriptive nouns
- Functions: action verbs
- Be consistent
- No mystery abbreviations

### DRY Principle
**Don't Repeat Yourself**

If you're copying and pasting code, consider making it a function instead.

```python
# Before
print(f"Hello, {user1}!")
print(f"Hello, {user2}!")
print(f"Hello, {user3}!")

# After
def greet_user(name):
    print(f"Hello, {name}!")

greet_user(user1)
greet_user(user2)
greet_user(user3)
```

### KISS Principle
**Keep It Simple, Stupid**

Simple code is:
- Easier to understand
- Easier to debug
- Easier to maintain

Don't try to be clever. Be clear.

## File Organization

### Project Structure
```
my-project/
├── README.md           # What the project is
├── requirements.txt    # Dependencies (Python)
├── .gitignore         # Files Git should ignore
├── src/               # Source code
│   ├── main.py
│   └── utils.py
├── tests/             # Test files
└── docs/              # Documentation
```

### .gitignore
Always ignore:
- Password/API key files
- Large data files
- System files (.DS_Store, Thumbs.db)
- Virtual environments (venv/, env/)
- Generated files (__pycache__, *.pyc)

## Common Beginner Mistakes

### 1. Not Reading Documentation
The docs usually answer your question!

### 2. Not Using Version Control
**Always use Git**, even for small projects. You'll thank yourself later.

### 3. Copying Code Without Understanding
It's okay to copy code, but:
- Understand what it does
- Modify it for your needs
- Add comments explaining it

### 4. Not Testing As You Go
Test small pieces before building the whole thing.

### 5. Being Afraid to Break Things
You can't break your computer with code (well, mostly). Experiment!

## Resources That Help

### When Learning Something New
1. Official documentation first
2. Tutorial videos (YouTube)
3. Practice exercises (coding challenges)
4. Build a small project using it

### Asking for Help
**Good question format:**
```
What I'm trying to do: [goal]
What I tried: [code/approach]
What happened: [error/result]
What I expected: [desired outcome]
```

## Mindset

### It's Okay to Not Know
- Programming is vast
- Nobody knows everything
- Googling is a core skill
- Asking for help is smart, not weak

### Embrace the Struggle
- Confusion means you're learning
- Errors are feedback, not failure
- Every bug you fix teaches you something

### Progress Over Perfection
- Your first code will be messy - that's normal
- Clean code comes with practice
- Shipped code > perfect code that never launches

## Quick Wins

### Use Keyboard Shortcuts
- 5 seconds saved × 100 times/day = 8 minutes saved
- Learn one new shortcut per week

### Automate Repetitive Tasks
If you do something more than 3 times, consider automating it.

### Keep a Snippets File
Save code patterns you use often (like this repository!).

---

*This file grows with experience!*
