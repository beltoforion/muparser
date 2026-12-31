# Pull request rules

**One problem per pull request.**

muparser is feature complete: bug fixes only, no new features.

Write as little text as possible and make it easy to read: short sentences,
bullet points, code in backticks, no walls of text. Use this format:

```markdown
**Problem:** one sentence
- Reproduce: `expression or call`
- Actual: `result`
- Expected: `result`

**Cause:** one or two sentences

**Tests:**
- Run: ...
- Not run: ...

**AI:** model name, reasoning effort, organization you are working for (please)
```

Bug fixes are only accepted with test cases that fail without the fix
(`src/muParserTest.cpp`, C API: `test/t_CApiTest.c`).
