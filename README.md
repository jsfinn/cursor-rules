# Cursor Rules

A lightweight, reusable rule system for Cursor to enforce **senior-level engineering practices** across projects.

Designed for:

* App development (macOS, frontend)
* Backend services
* AWS / cloud architecture

---

## 🚀 Getting Started (2 minutes)

### 1. Add as a submodule

From your project root:

```bash
git submodule add https://github.com/yourname/cursor-rules .cursor-rules
```

---

### 2. Point Cursor to a rules preset

```bash
mkdir -p .cursor
ln -s ../.cursor-rules/presets/mac-app.rules .cursor/rules
```

That’s it. Cursor will automatically use these rules.

---

## 🔄 Switching Rule Sets

Just change the symlink:

```bash
rm .cursor/rules
ln -s ../.cursor-rules/presets/aws-heavy.rules .cursor/rules
```

Available presets:

* `mac-app.rules` → macOS / frontend work
* `aws-heavy.rules` → backend + cloud architecture
* `fullstack.rules` → general fullstack development

---

## 🧠 Philosophy

These rules enforce:

* Plan before execution
* Modular, maintainable code
eady patterns
* Cloud-aware design (cost, scalability)
* Senior-level communication (concise, no fluff)

---

## 📁 Repo Structure

```
core/        → foundational behavior (always included)
domains/     → frontend, backend, API, testing
cloud/       → AWS and distributed system patterns
presets/     → ready-to-use rule sets for Cursor
```

---

## ⚡ Optional: Helper Script

Create a simple script in your project:

```bash
scripts/use-rules.sh
```

```bash
#!/bin/bash

rm -f .cursor/rules
ln -s ../.cursor-rules/presets/$1.rules .cursor/rules

echo "Now using $1 rules"
```

Usage:

```bash
./scripts/use-rules.sh mac-app
./scripts/use-rules.sh aws-heavy
```

---

## 🔁 Updating Rules

From your project:

```bash
git submodule update --remote
```

---

## ⚠️ Cloning Projects with Submodules

```bash
git clone --recurse-submodules <repo>
```

Or after cloning:

```bash
git submodule update --init --recursive
```

---

## 🧩 Customization

You can:

* Modify presets directly
* Create your ownct-specific rules on top

---

## 📌 Notes

* No build step required
* No copying files
* Rules are version-controlled and reusable
* Designed to stay out of your way

---

## 💡 Future Improvements

* Additional presets (event-driven, DynamoDB-heavy)
* Language-specific expansions
* Stricter “staff engineer mode”

---

Keep it simple. Add rules once, reuse everywhere.

