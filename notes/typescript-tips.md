# TypeScript Tips

- Enable `strict` mode from day one; retrofitting it is painful.
- Prefer `unknown` over `any` at system boundaries and narrow it.
- Model states as discriminated unions instead of optional flags.
- Use `satisfies` to check a value against a type without widening it.
- Let inference work; annotate public APIs, not every local variable.
