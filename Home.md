# Django Nova

**Typed Django infrastructure with explicit validation and integration contracts.**

Django Nova connects Django models with Pydantic schemas, typed ORM helpers,
QuerySet caching and framework adapters. It is designed for applications that
need to validate complete model state while keeping Django's database and
migration workflow.

This Wiki documents **0.6.6**, reviewed on **9 December 2026** against
[commit `d6ff6f6`](https://github.com/Artem7898/django-nova/commit/d6ff6f60fac5fe41bb2bc3dc8143db0ec587f119).
The package retains its **Beta** classifier. “Production-oriented” describes
its design goals; deployment readiness depends on the features and operational
contracts your application actually exercises.

[Install from PyPI](https://pypi.org/project/django-nova/0.6.6/) ·
[Source repository](https://github.com/Artem7898/django-nova) ·
[Versioned source documentation](https://github.com/Artem7898/django-nova/blob/d6ff6f60fac5fe41bb2bc3dc8143db0ec587f119/docs/index.md) ·
[Published documentation](https://artem7898.github.io/django-nova/)

## Start here

| Your goal | Read |
|---|---|
| Install Nova and run a complete example | [Installation and quickstart](Installation-and-Quickstart) |
| Understand the model lifecycle | [Architecture](Architecture), [Validation and serialization](Validation-and-Serialization) |
| Accept partial updates without losing stored values | [Django REST Framework](Django-REST-Framework) |
| Cache queries across cooperating processes | [QuerySet caching](QuerySet-Caching) |
| Evaluate batch and concurrency behavior | [Persistence and batch contracts](Persistence-and-Batch-Contracts) |
| Reproduce release checks | [Testing and evidence](Testing-and-Evidence) |
| Assess adoption and unfinished work | [Adoption and roadmap](Adoption-and-Roadmap) |

## Capabilities and boundaries

| Area | Available in this release | Boundary |
|---|---|---|
| Models and schemas | `NovaModel`, `NovaConfig`, generated or explicit Pydantic schemas | Business policy remains application-defined. |
| Validation | Pydantic, Django fields, `Model.clean()`, uniqueness and constraints before `save()` | Bulk updates and raw SQL do not inherit this lifecycle. |
| DRF | Generated `ModelSerializer`; complete-candidate validation for PATCH | Authentication, normalization and concurrency policy remain application-owned. |
| Query planning | Schema-based `select_related`, `prefetch_related` and defer plans; typed helpers | Measure real SQL; an inferred plan is not a guarantee of optimality. |
| Cache | Memory, Redis and Memcached implementations; generation-based invalidation; result isolation | All relevant writers must participate; partitions and unsupported query shapes have limits. |
| Context and tracing | Context-local metadata, nested restoration, tracing hooks | Cross-process propagation and exporter setup are explicit. |
| Tasks | In-process asyncio engine with lifecycle and task IDs | No durable Redis/Celery worker implementation in 0.6.6. |
| Optional integrations | FastAPI router and Strawberry type generation; Redis utilities | Review each adapter's scope in [Integrations](Integrations-and-API-Map). |

## What 0.6.6 adds

The release strengthens **repository-level behavioral evidence**: repeated
PATCH after changing creation defaults, a shared cross-adapter Invoice matrix,
and PostgreSQL persistence tests for rollback, atomic batches and coordinated
writers. These fixtures are executable examples, **not a new public import,
approval or batch-processing API**.

The maintainer's release run passed **2,476 tests** with PostgreSQL, Redis and
Memcached. CI for the merged revision also completed successfully. See
[Testing and evidence](Testing-and-Evidence) for exact references and limits.

## Application use

Nova is used in the author's **AI Agents Platform** project. The documented
integration establishes first-party dependency and model-validation use. It
does not establish independent adoption, an availability SLA, or use of every
optional adapter. See the [adoption record](Adoption-and-Roadmap).

## Documentation policy

This Wiki is a curated technical entry point. Source links are pinned to the
reviewed revision; the published MkDocs site follows the repository's current
documentation. Test examples, runtime APIs and planned capabilities are labeled
separately. Use [Wiki maintenance](Wiki-Maintenance) when updating this snapshot.
