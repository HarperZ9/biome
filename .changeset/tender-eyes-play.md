---
"@biomejs/biome": patch
---

Fixed [#11500](https://github.com/biomejs/biome/issues/11500): Biome now formats `declare` before TypeScript accessibility modifiers.

```diff
- private declare readonly name: string;
+ declare private readonly name: string;
```

