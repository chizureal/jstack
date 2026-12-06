# <Product> — design and build contract

<Two or three sentences: what it is, who it is for, what "works" means.>

## 1. Design

- **Core loop:** <the cycle the user repeats>
- **The user can:** <three to five actions>
- **Out of scope for this version:** <what was cut, so nobody builds it>

## 2. Rules and numbers

<The behaviour to build. Numbers are starting values and live in one config file.>

## 3. Files and owners

| File | Owner | Purpose |
|---|---|---|
| `src/…` | builder-logic | … |
| `src/…` | builder-ui | … |
| `README.md` | chore | … |

No file has two owners. An agent edits only its own files.

## 4. Interfaces

```
<Exact export names, signatures, action shapes and the shared data shape, as code.>
```

Binding on names and shapes. Adding fields and exports is allowed; renaming or
removing contracted ones is not.

## 5. Acceptance checks

User-visible statements, each checkable by running the product.

| ID | Check | How to reach and check it | Gotchas |
|---|---|---|---|
| A1 | <statement that is true when it works> | <steps or command> | <what trips a tester up, or none> |
| A2 | … | … | … |

Aim for 6 to 12. Cover: it starts, each core action, the main path end to end, an
end state, and one failure case handled.

## 6. Run and test

- Run: `<command>` then `<url or usage>`
- Test: `<command>`
