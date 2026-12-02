# Test Cases

- GUIDANCE-01. On a minimal config.yaml, setup adds the three lists. OpenSpec emits the expected guidance in tasks, apply, and archive.
- GUIDANCE-02. On a custom config.yml, setup preserves user guidance and settings, adds missing entries, and creates no alternate config. Running twice yields identical bytes.
- GUIDANCE-03. For malformed YAML or an incompatible target field, setup reports a failure and preserves the original file.
