# Laravel AI Document Extractor

> **Status: work in progress.** This repository currently contains the design and documentation only. The local prototype has passed eight isolated validation tests, but source publication is incomplete. Installation and test commands below are planned usage and cannot yet be run from this repository.

A small original portfolio component for evidence-grounded extraction from plain-text documents. Includes a framework-independent PHP validator and an optional Laravel HTTP client adapter for the OpenAI Responses API. Not a complete Laravel application.

## Design

Document text → injected provider → strict JSON validation → exact evidence substring checks → source SHA-256 → human review required.

The result has title, date (ISO date or null), evidence, document_sha256 and review_required. Exact evidence checks reduce unsupported text but do not prove the model interpreted the document correctly. The source hash enables identification, not automatic deduplication. Unknown dates stay null. No automatic publication.

## Run offline tests

PHP 8.1+; no dependencies or key required.

```sh
php -l Extractor.php
php -l LaravelProvider.php
php tests/extractor.php
```

## Laravel integration

Add the Portfolio\\Extraction namespace to the host application's Composer PSR-4 autoload mapping for these classes, then regenerate autoload files. Configure services.portfolio_extraction.key and services.portfolio_extraction.model through environment-backed Laravel config. Inject Extractor and LaravelProvider via the service container, and call the following inside an authorized application service:

```php
$result = $extractor->extract($approvedNonConfidentialText, $provider);
```

Do not pass unapproved sensitive data. Explicitly authorize API costs and use provider spending controls. Never log keys or raw documents. The adapter uses bounded input (via Extractor), token limit, connection and request timeouts, disabled redirects and no automatic retries. It requests JSON in the prompt; strict post-validation is the gate.

## Scope and limitations

Eight isolated tests pass with deterministic fake provider responses. Laravel runtime, HTTP transport and live model quality have not been tested. No PDF parsing, database, queue worker, retry scheduler, deduplication store, tenant authorization or end-user interface is included. For production add authenticated document intake, durable job state, bounded retries, cost ledger, review UI, retention controls, HTTP fakes and a representative evaluation set. The provider may return malformed JSON; fail closed rather than invent data.

Reference: https://laravel.com/docs/13.x/http-client

New AI-assisted engineering sample, not historical client work. GPL-2.0-or-later.
