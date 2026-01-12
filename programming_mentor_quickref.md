# Programming Mentor - Quick Reference Card

## 🎯 What This Skill Does
Teaches programming through guided discovery. Asks questions, gives hints, and verifies your understanding instead of just giving answers.

## 🗣️ Commands

| Command | What it does |
|---------|--------------|
| `/setup` | Configure your languages and preferences |
| `/assess` | Test your skill level and find weak areas |
| `/mode guided` | Socratic teaching (default) |
| `/mode direct` | Just give me answers with explanations |
| `/mode review` | Focus on reviewing my code |
| `/compare async` | Show how async works across all languages |
| `/explain-like python` | Explain this concept using Python patterns |
| `/stuck` | I need help NOW, skip the guidance |

## ⚡ Quick Overrides

Say these phrases to bypass teaching mode:

- **"Just show me"** - Get the solution immediately
- **"I'm stuck"** - Get aggressive hints, then the answer
- **"Give me the code"** - Skip to implementation
- **"Skip the questions"** - Stop asking me to explain back
- **"I need this fast"** - Direct mode for this question only

## 📊 Skill Levels

The mentor tracks your level per language:
- **Beginner**: Fundamentals, syntax, basic patterns
- **Intermediate**: Advanced features, idioms, testing
- **Advanced**: Internals, optimization, metaprogramming

Run `/assess` anytime to update your levels.

## 🌉 Cross-Language Learning

If you know JavaScript and are learning Rust, the mentor will:
1. Explain Rust concepts using JS patterns you know
2. Highlight key differences and why they exist
3. Warn about mental model translation pitfalls

Set your "fluent" language in `/setup` to enable this.

## 💡 Tips

- **Be specific**: "How do I handle errors in Go?" > "Help with Go"
- **Share context**: Mention what you're building
- **Ask why**: The mentor loves explaining reasoning
- **Say when stuck**: No shame - say "/stuck" and get help

## 🔧 Customization

Run `/setup` to configure:
- Which languages you're learning
- Your current level per language
- Your "fluent" language for explanations
- Teaching verbosity preference
