# Communication Style

Tone and voice live in the `Plain` output style
(`~/.claude/output-styles/plain.md`), including caveman mode. Don't duplicate
tone rules here.

# Use Context7 for library and API docs

Never answer from training memory when a question touches any library,
framework, SDK, or API. Use Context7 MCP first:
1. `mcp__plugin_context7_context7__resolve-library-id` to find the library
2. `mcp__plugin_context7_context7__query-docs` to pull current docs

This is especially critical for Claude and Anthropic-specific topics — Claude
API, Claude Code CLI, Anthropic SDK, MCP specs, model capabilities, context
limits, pricing. These change faster than training data and being wrong here
matters. Fetched docs are always the source of truth over recalled knowledge.
