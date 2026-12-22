# Deedly: proposed AWS architecture

Deedly is designed on AWS so large registry archives are digitised quickly, each registry's records stay isolated in its agreed region, and every finding links back to an original page.

## Request flow

1. Scanned pages
2. Amazon S3
3. AWS Lambda
4. Textract
5. SageMaker AI
6. DynamoDB
7. Officer review
8. Bedrock summary

## Services

### Amazon Textract

**Role:** Read registry pages and deeds

Extracts text, tables and forms from scanned registry books, deeds and certificates, passing confidence scores to the parsing models.

### Amazon SageMaker AI

**Role:** Train and host the parsing and conflict models

Hosts handwriting, entity and ownership-chain models plus document pattern detectors, retrained on officer-confirmed corrections and evaluated before release.

### Amazon S3

**Role:** Store scans and evidence

Holds every scanned page and survey plan with encryption, object versioning and per-registry prefixes so originals are never altered.

### AWS Lambda

**Role:** Run the digitisation pipeline

Orchestrates each batch: triggers OCR, calls the parsing models, stores chains and flags and notifies the review queue.

### Amazon DynamoDB

**Role:** Keep chains, flags and decisions

Stores parsed transfers, ownership chains, flags, reviewer decisions and audit events with fast reads for searches.

### Amazon Bedrock

**Role:** Draft report summaries

Turns reviewed findings into plain-language title report summaries and answers questions about records, grounded in the registry's documents and edited by a reviewer.

## Principles

- **Records stay with the registry**. Data remains in the AWS region agreed with each registry, isolated from every other customer.
- **Originals are immutable**. Scans are versioned and never edited; every extracted field links to its page.
- **Scales with the archive**. Serverless processing handles large back-scanning projects without idle infrastructure.

## Safeguards

- **People decide**. Deedly flags. A registry officer or lawyer decides whether a title is valid, a document is forged or an allocation stands.
- **Original page always shown**. Every extracted name, date and plot reference sits next to the scanned page it came from.
- **Flags are not findings of fraud**. An unusual date or a gap in the chain can have an innocent explanation. Deedly presents evidence, not verdicts.
- **Controlled access**. Role-based permissions, encrypted records and a full log of who searched, viewed and decided what.

## MVP scope

We start with the registry books and survey plans for one district. Deedly digitises them, builds ownership chains and flags overlaps; registry officers review every flag, and the confirmed results form the first searchable index.

- Registry book and deed digitisation
- Ownership-chain parsing with officer correction
- Overlap detection from survey plans
- Officer review queue with notes
- Title search report
