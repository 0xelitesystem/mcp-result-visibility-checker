# MCP Result Visibility Checker

Paste an MCP `tools/call` result and see what a client forwards to the model under four rules for `content` and `structuredContent`, and which values each rule loses.

**Live demo:** https://0xelitesystem.github.io/mcp-result-visibility-checker/

## Use

1. Paste a tool result: the full JSON-RPC response, or only the `result` object. Or pick one of the examples.
2. Say whether `structuredContent` is meant for the model or for the screen.
3. Read the summary, then the table. Each row is one forwarding rule, with what it forwards and what it loses, by path.
4. If a text block with the same JSON would help, copy the corrected result. The four rules are run again on it.
5. Optional: paste the tool definition or its `outputSchema` to check `structuredContent` against it.

### The four rules

| Rule | Forwards |
| --- | --- |
| Content only | `content`, never `structuredContent` |
| Both | `content` and `structuredContent` |
| Content first | `content`, and `structuredContent` only when `content` has no blocks |
| Structured first | `structuredContent` when it is present, `content` only when it is not |

"Present" means the field exists, even as `null`, `0`, `false` or `""`. "No blocks" means an empty list, and a missing `content` or one that is not a list counts the same. A real client may treat these cases differently. A fifth row covers a client that checks the result against the schema first and can reject all of it.

### What counts as lost

- **Same JSON.** A forwarded text is the same JSON as `structuredContent`, also inside a code fence. Key order and number spelling do not matter. No value is lost.
- **Value by value.** Otherwise each value is looked for in the forwarded text, as written and as a whole word. `7` is not found inside `17`. JSON inside a longer text is read too, so an escaped line break or quote does not hide a value. When a whole object or list of the data stands in the text, all its values count as found, empty ones too. If it holds nothing but short or common values, the match is marked as a possible coincidence.
- **Lost.** The value is found nowhere. It is listed with its path, such as `structuredContent.items[0].id`.
- **Could not decide.** The value is empty and the text has no empty field of that name, or it stands only in the details of a link, only inside a longer address, or fewer times than in the data. "api is healthy" does not say which other services are.

For Structured first it works the other way round. When a text is JSON, or has a JSON object in it, the values that `structuredContent` does not hold are lost. Any other text is shown as dropped, unless the same text stands in `structuredContent`, and the page cannot tell whether it said anything the data does not. An image or a link that is not in `structuredContent` is lost.

## Why this exists

The specification has two fields for one answer. It says that, for backwards compatibility, a tool that returns structured content SHOULD also return the serialized JSON in a text block. For a list or a single value the accepted proposal, SEP-2106, says MUST, because older clients may reject the result. But the tools page does not say which field a client has to give to the model. So the same result can work in one client and lose its data in another.

These are public bug reports, with the date each was opened. They were open on 23 December 2026 and can be fixed since:

| Report | Opened | What it describes |
| --- | --- | --- |
| [opencode 64837](https://github.com/anomalyco/opencode/issues/64837) | 2026-11-19 | `structuredContent` dropped on direct tool calls when `content` is not empty |
| [langchainjs 12342](https://github.com/langchain-ai/langchainjs/issues/12342) | 2026-11-28 | An empty tool result when only `structuredContent` is returned |
| [n8n 46488](https://github.com/n8n-io/n8n/issues/46488) | 2026-12-05 | Error details in `structuredContent` dropped |
| [pipecat 7446](https://github.com/pipecat-ai/pipecat/issues/7446) | 2026-12-15 | A successful call with only `structuredContent` reaches the model as a failure |
| [claude-code 117717](https://github.com/anthropics/claude-code/issues/117717) | 2026-12-16 | `structuredContent` replaces the text that holds the answer |

Clients handle this differently. A [survey of 19 client builds from 18 open-source projects](https://github.com/olaservo/mcp-structured-content-research), read in their source code and dated 2026-06-04, counts 10 that forward `content` only, 4 that take `structuredContent` first, 4 that forward both, and 1 that falls back to one field when the other is empty.

Hiding `structuredContent` can also be right. For tools with an app view, the MCP Apps extension describes it as "Structured data optimized for UI rendering (not added to model context)". That is why the page asks who it is meant for.

Single file, no build step, no network call, MIT licensed.

## Privacy

Everything runs in your browser. Nothing you paste is sent anywhere or stored, and a Content-Security-Policy in the page blocks every connection. Tool results can hold private data and the check does not need passwords or tokens, so take those out first. Save the file and it works offline.

## Run locally

```
git clone https://github.com/0xelitesystem/mcp-result-visibility-checker.git
cd mcp-result-visibility-checker
```

Open `index.html` in a browser, or serve it with `python -m http.server 8000` and open `http://localhost:8000/`.

## Build

No build. One `index.html` with inline CSS and JavaScript and no dependencies.

## How it was checked

The rules were written a second time, in Python, and run on 440 results, most of them generated. On 23 December 2026 this page gave the same answer on all 440. On 200 generated pairs of a value and an output schema, it also gave the same answer as the Python package jsonschema 4.26.0. Keywords this page does not check were removed from those schemas first. The page carries all of these answers and repeats the comparison every time it loads. No MCP client was run.

Lines worked out by hand are checked as well, among them results with the shape of the five reports above. Open **Self test** on the page to see the counts.

### Limits

- The page shows what a rule forwards. It does not run a client, and it cannot tell what a model does with what it gets.
- The text can say a value in other words, such as "two" for 2 or "open" for `true`. Those values are listed as lost. "Open" and "open" are different values here.
- A word is found wherever it stands, so "active" is found in "not active".
- Field names are not looked for. A text that says `7` counts as holding `{"seats": 7}`.
- When one value stands at several places in `structuredContent`, the page counts how often the text holds it. It cannot tell which place is meant.
- An address or path that stands only inside a longer one is shown as "could not decide", such as `https://example.com/repo` in `https://example.com/repo/issues`, or `acme/shop` in a link to that repository.
- An underscore counts as part of a word, so `shipped` is not found in `_shipped_`.
- When a tool returns Python's own print of a dict, `True`, `False` and `None` count as `true`, `false` and `null`. The rest is read as plain text.
- A number that a JSON text writes as a string, such as `"41.50"`, is a string for this page. It is not found when `structuredContent` holds the number `41.5`.
- `true`, `false`, `null`, texts of one or two characters and numbers of one or two digits are easy to find by accident, so they are marked as a possible coincidence.
- A number is found by value: `1,234` counts as 1234 and also as 1 and 234, and letters may follow directly, as in `7kg`. In Chinese, Japanese, Korean, Thai, Lao, Khmer and Burmese text a value may touch the next word, but a path that starts with a slash right after such a letter is shown as "could not decide".
- A value that stands only in the address, name or description of a link or embedded resource is shown as "could not decide". So is an empty list, object or string, unless the text holds JSON with the same field empty, or the whole object or list around it. When there is no text and no link at all, an empty value counts as lost.
- The strict check covers the block types, their required fields and `isError`, and says when `structuredContent` is not an object, which revision 2025-11-25 does not allow. It is not a full schema validation of the message.
- The output schema check covers `type`, `properties`, `required`, `items`, `enum`, `const`, `additionalProperties`, `minimum`, `maximum`, `minLength`, `maxLength`, `minItems`, `maxItems` and `$ref` inside the same schema, for JSON Schema 2020-12 and draft-07. Any other keyword is named as not checked, and the answer is then never "fits". Descriptions, titles, defaults and examples are ignored.
- The specification does not say whether an output schema applies to a call that failed, so the page lists what does not fit and gives no verdict there.
- The page needs a browser from mid 2023 or later. Safari before 16.4 cannot run it, and the page then says so and checks nothing. It was tested in Chromium only.
- Limits: 2,000,000 characters, 100 levels, 1,000 content blocks, and the first 2,000 values of `structuredContent`. A long text with very many values or brackets can stop earlier, and the page then says so. A corrected result can pass the limit even when the input did not, and is then offered without the second check.
- The page follows specification revision 2026-07-28. Changes to this part are being discussed, for example in [pull request 2847](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2847), open on 23 December 2026.

To look at a live server, use the [MCP Inspector](https://github.com/modelcontextprotocol/inspector). It connects to the server, shows `structuredContent` and checks it against the output schema. This page needs no server and compares the four rules on one pasted result.

## Sources

- Tool results, structured content, output schema and errors: https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/server/tools.mdx
- `CallToolResult`, `ContentBlock` and `resultType`: https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/schema/2026-07-28/schema.ts, and the older form in https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/schema/2025-11-25/schema.ts
- Annotations: https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/server/resources.mdx
- MCP Apps: https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx, line 1474 on 23 December 2026
- Lists and single values in `structuredContent`: https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2106-json-schema-2020-12.md, under Backward Compatibility
- Which field a client should use: https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1411
- Unknown block types: https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3624, opened 2026-12-05

## Independence

This is an independent tool, not affiliated with or endorsed by the Model Context Protocol project or any product named here. No code from those projects is included.

## Related

- https://github.com/0xelitesystem/mcp-tool-name-portability-checker
- https://github.com/0xelitesystem/mcp-header-annotation-validator
- https://github.com/0xelitesystem/mcp-tool-description-scanner

## License

MIT. Copyright (c) 2026 RBL Industries LLC.

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).
