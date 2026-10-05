# World File Format

The `world/` directory is portable campaign content. Kanka numeric IDs remain in `.kanka/`.

```text
world/characters/prince-maximilian/
  index.md
  properties.yml
  relations.yml
  posts/alice-journal.md
.kanka/
  config.yml
  users.yml
  ids.yml
  remote/
gm/
```

An entity uses Markdown with YAML front matter:

```markdown
---
id: prince-maximilian
name: Prince Maximilian
category: character
publish: false
visibility:
  private: true
tags: []
---

Visit [[tarant|the city of Tarant]].
```

Local IDs are immutable, unique lowercase hyphenated names. Renaming `name` does not change `id`. `publish` defaults to false. Posts use Markdown front matter. Properties and relations are YAML mappings keyed by their local IDs.

Supported relation/post visibility values are `all`, `self`, `admin`, `self-admin`, and `members`. Supported property types are `text`, `paragraph`, `checkbox`, `section`, `random`, `number`, and `choice`. Quote scalar text that could be parsed as a number or boolean.

YAML aliases, anchors, duplicate keys, and arbitrary object tags are rejected. Unsupported Kanka data is retained under `.kanka/remote/` for observation, not authored directly.
