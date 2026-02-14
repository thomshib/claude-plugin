https://code.claude.com/docs/en/plugins



# Initialize the plugin
claude --plugin-dir ./my-first-plugin

# Available Skills

| Command | Description |
|---|---|
| /my-first-plugin:hello | Greet the user warmly |
| /my-first-plugin:summarize | Summarize the contents of a file |
| /my-first-plugin:explain | Explain how code works in plain language |

# Usage Examples

## /my-first-plugin:hello

Start a conversation with a friendly greeting:

```
> /my-first-plugin:hello
Hello! Welcome — it's great to have you here! How can I help you today?
```

## /my-first-plugin:summarize

Summarize any file in your project:

```
> /my-first-plugin:summarize
Summarize which file?
> plugin.json

- Purpose: Plugin manifest that defines metadata for my-first-plugin
- Key components: name, description, version, author
- Dependencies: None
- Summary: A minimal plugin manifest with the essentials.
```

## /my-first-plugin:explain

Get a plain-language explanation of how code works:

```
> /my-first-plugin:explain
Explain which file?
> skills/hello/SKILL.md

What it does: Defines the "hello" skill for the plugin.
How it works: Uses YAML frontmatter to set the description and a markdown body as the prompt.
Why it matters: It's the simplest example of how to define a skill in a Claude plugin.
```
