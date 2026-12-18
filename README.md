# Ballerina connector observability skill

A Claude Code plugin with one skill, `ballerina-connector-observability`, for adding tracing and `event_*` metrics to Ballerina event connectors.

The skill:

1. classifies the connector into one of seven categories (`categories.md`);
2. points to the **completed** reference implementation for that category (`registry.yaml`), and stops when there is none yet;
3. decides whether the module must move to Ballerina 2201.14.2 (only when it needs span links);
4. implements from the generic rules (`core/`) plus the category's reference;
5. verifies in Jaeger and Prometheus.

## Install locally

```text
/plugin marketplace add C:\Users\Induwara\ballerina-observability-skill
/plugin install ballerina-connector-observability@ballerina-observability-skills
```

## Layout

```
skills/ballerina-connector-observability/
  SKILL.md              the five-step flow and the rules
  categories.md         decision tree and connector → category table
  registry.yaml         category → completed references (updated by the pipeline)
  core/metrics.md       event_* metrics and tags (from the merged Kafka implementation)
  core/tracing.md       tracing patterns (from the RabbitMQ implementation)
  core/versioning.md    span links → 2201.14.2 rule, API availability, migration checklist
  categories/*.md       hook points and mappings per category
  testing.md            tests and codecov coverage
  verification.md       end-to-end checks
evals/cases.md          prompts and expected behaviour
```

## Keeping it current

When an observability PR merges in a repository listed under `registered_repositories` in `registry.yaml`, the update pipeline reads the PR, updates the file for that repository's category (and `core/` for anything general), flips the category to `complete` on its first merged implementation, and opens a PR here for review.
