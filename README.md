# Notes and lessons from my interactions with AI agents

Personal knowledge base of notes and lessons that came out of conversations with AI agents
while coding, debugging, or researching software development topics.

Each lesson is a small, self-contained Markdown file. The goal is to capture something learned
in the middle of real work so it can be reviewed, expanded, and revisited later.

## Topics

Lessons are grouped by topic, one lowercase directory per topic. The list grows as new subjects
come up. It is not limited to the examples below.

| Topic | Description |
|---|---|
| [java](java/) | Java language features, the JDK, idioms and patterns |

Possible future topics: system design, cloud infrastructure, databases, AI development,
networking, security, testing, DevOps, tooling, and so on.

## Index

### java
- [Functional Interfaces and Retry: Passing Behavior as a Parameter](java/java-functional-interfaces-and-retry.md)
- [Generic Exceptions in Functional Interfaces: `VoidCallable<E extends Exception>`](java/java-generic-exceptions-in-functional-interfaces.md)

## Conventions

- **Directories**: one per topic, lowercase, hyphen-separated for multiple words
  (e.g. `system-design/`, `cloud-infrastructure/`, `databases/`, `ai-development/`).
- **File names**: lowercase, hyphen-separated, prefixed with the topic
  (e.g. `java/java-functional-interfaces-and-retry.md`).
- **Structure of a lesson**:
  1. A `#` title that says what the lesson is about.
  2. A `Related:` line linking to related lessons, if there are any.
  3. Short numbered sections with explanations, code samples, and comparison tables.
  4. Pointers for going deeper (docs, articles, books) where useful.
- **Cross-linking**: use relative links between lessons so they work on GitHub.
- **Index**: add every new lesson to the [Index](#index) above, and every new topic directory
  to the [Topics](#topics) table.

## Disclaimer

The content comes from AI-assisted sessions and is reviewed by me, but it can still contain
mistakes or go out of date. Check important details against official documentation.

## License

[MIT](LICENSE)
