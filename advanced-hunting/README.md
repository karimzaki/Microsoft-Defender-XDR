# Exposure hunting

> Four queries that show which security problems to fix first.

## In plain words

Four queries that answer practical questions: which update removes the most risk, which important computers are exposed, which computers have no protection, and whether an update really worked.

| Query | Question |
|---|---|
| [exploitable-critical-by-product](exploitable-critical-by-product.kql) | Which update removes the most real risk? |
| [priority-device-exposure](priority-device-exposure.kql) | Which important devices are exposed? |
| [sensor-coverage-gaps](sensor-coverage-gaps.kql) | What are we not seeing? |
| [patch-verification](patch-verification.kql) | Did the deployment work? |

Vulnerability tables hold the **current** state. Save weekly results if you need a trend. Investigation queries are in [isoc](https://github.com/karimzaki/isoc).

[Repository home](../README.md)
