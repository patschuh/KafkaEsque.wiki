# Topic Template
## Definition
Topic Templates are yaml files, containing one ore more topic descriptions, with the following format:
```
---
- name: test.compact
  configs:
    cleanup.policy: compact
- name: test.delete
  partitions: 13
  replication-factor: 3
  configs:
    cleanup.policy: delete
```
the parameters `partitions` and `replication-factor` are optional.

KafkaEsque will ask for a default value to use for both of them in case they are not provided in the template