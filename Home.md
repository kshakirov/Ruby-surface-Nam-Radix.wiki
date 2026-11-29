# Ruby Surface / NAM / Spatial VM

Русский · [English](#english)

Исследуем, как нормализовать подмножество Ruby и свести его к инструкциям пространственной виртуальной машины. Сейчас C-прототип исполняет инструкции, записанные вручную, а переписывание на Refal исследуется отдельно.

Исходники и документация в [ветке `dev`](https://github.com/kshakirov/Ruby-surface-Nam-Radix/tree/dev) — основной источник. Wiki служит оглавлением.

- [Архитектура и проект](https://github.com/kshakirov/Ruby-surface-Nam-Radix/blob/dev/README.md)
- [Spatial VM: машина, Arena и инструкции](https://github.com/kshakirov/Ruby-surface-Nam-Radix/tree/dev/prototype/spatial-vm)
- [Инженерные решения (ADR)](https://github.com/kshakirov/Ruby-surface-Nam-Radix/blob/dev/docs/adr/README.md)
- [Исследования: Refal и Offset Tape](https://github.com/kshakirov/Ruby-surface-Nam-Radix/blob/dev/research/README.md) · [Этюды Refal](https://github.com/kshakirov/Ruby-surface-Nam-Radix/blob/dev/rewriting/refal/README.md)
- [Текущие задачи](https://github.com/kshakirov/Ruby-surface-Nam-Radix/issues)

## English

We explore how to normalize a subset of Ruby and lower it to spatial virtual machine instructions. The C prototype currently executes hand-written instructions; Refal rewriting is a separate experiment.

The [`dev` branch](https://github.com/kshakirov/Ruby-surface-Nam-Radix/tree/dev) is the source of truth for code and documentation. This wiki is a navigation page.

- [Architecture and project overview](https://github.com/kshakirov/Ruby-surface-Nam-Radix/blob/dev/README.md)
- [Spatial VM: machine, Arena, and instructions](https://github.com/kshakirov/Ruby-surface-Nam-Radix/tree/dev/prototype/spatial-vm)
- [Engineering decisions (ADRs)](https://github.com/kshakirov/Ruby-surface-Nam-Radix/blob/dev/docs/adr/README.md)
- [Research: Refal and Offset Tape](https://github.com/kshakirov/Ruby-surface-Nam-Radix/blob/dev/research/README.md) · [Refal experiments](https://github.com/kshakirov/Ruby-surface-Nam-Radix/blob/dev/rewriting/refal/README.md)
- [Current tasks](https://github.com/kshakirov/Ruby-surface-Nam-Radix/issues)
