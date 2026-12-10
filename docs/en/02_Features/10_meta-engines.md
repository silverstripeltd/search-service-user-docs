---
title: Meta engines (federated search)
summary: Search several engines in your subscription with one request.
---

> [!NOTE]
> Features on this page are only supported on plans with Architect features. For more information, refer to [Features](/features)

A meta engine searches two or more engines in your subscription with one request. It returns one list of results, with one set of facets. Use a meta engine when your content is in several engines and your users search all of it from one search box. For example, a site can keep news, events and jobs in separate engines and search them together.

A meta engine holds no documents of its own. Its documents are the documents of its **source engines**.

## Setting up a meta engine

Users with the Developer or Manager role on the subscription can create and manage meta engines in the dashboard.

- A meta engine has from 2 to 10 source engines.
- The source engines must be in the same subscription as the meta engine, and in the same environment.
- A meta engine cannot be a source engine of another meta engine.

To create a meta engine:

1. Open **Engines overview** and select **Create meta engine**.
1. If your subscription has engines in more than one environment, select the environment.
1. Enter a name. Use lower case letters, numbers and underscores. The form shows the full engine name, such as `search-acme-prod-all_sites`.
1. Select the source engines, then select **Create meta engine**.

The page of a meta engine lists its source engines. To add or remove source engines, select **Change source engines**. The change applies to the next search, and the meta engine schema is rebuilt from the selected engines.

To delete a meta engine, select **Delete meta engine** on its page. Its relevance settings and curations are deleted with it. API keys that give access to this meta engine only are revoked. The source engines and their documents do not change.

The schema page of a meta engine lists each field with the source engines that have it, and marks the fields used for semantic search. The schema page also lists the fields that are left out because their types differ, with the type of each field in each source engine. The page of a source engine lists the meta engines that search it.

An engine that is a source engine of a meta engine cannot be deleted. Remove it from the meta engine first.

## Searching a meta engine

Search a meta engine in the same way as any other engine. Use its name in the search request, or in the SDK configuration. [Filters](/features/search#filters), [facets](/features/search#facets) and [suggestions](/features/search#suggestions) work as on any other engine.

Two source engines can each hold a document with the same ID. For this reason, a meta engine returns each result ID as `<source engine>|<document ID>`. For example, document `page_42` in the engine `search-acme-prod-news` has the ID `search-acme-prod-news|page_42`.

Each result also includes:

- `_meta.engine`: the name of the source engine
- `_meta.id`: the document ID in that source engine

The response `meta.engine.type` is `meta`.

### Filtering by source engine

To limit a search to some of the source engines, use the `_engine` filter with their names:

```json
{
  "query": "open day",
  "filters": {
    "all": [
      { "_engine": ["search-acme-prod-events"] }
    ]
  }
}
```

## Schema

The schema of a meta engine is the combination of the fields of its source engines. When you change the schema of a source engine, the meta engine schema changes too.

If a field has a different type in two source engines, the meta engine leaves that field out. For example, if `starts` is a `date` field in one source engine and a `text` field in another, you cannot search, filter or facet on `starts` in the meta engine. To include the field, give it the same type in each source engine.

You cannot change the schema of a meta engine directly.

## Relevance settings

A meta engine has its own [search weights](/features/relevancy/weights), [boosts](/features/relevancy/boosts), [precision](/features/relevancy/precision) and [curations](/features/relevancy/curations). These settings apply only to searches of the meta engine. They do not change searches of the source engines.

### Curations

In a curation on a meta engine, give each document as `<source engine>|<document ID>`. A curation that promotes or hides `search-acme-prod-news|page_42` does not change the document `page_42` in other source engines.

### Synonyms

A meta engine has no synonyms of its own. The [synonyms](/features/relevancy/synonyms) of each source engine apply to the documents of that source engine.

### Semantic search

A meta engine uses semantic search only when each of its source engines has the same semantic fields. If they differ, the meta engine uses keyword search, and the search response includes a warning in `meta.warnings`.

## What a meta engine does not do

A meta engine does not accept requests that change documents, the schema or synonyms. Send these requests to the source engines. A meta engine returns an error with status `422` for these requests.

## Analytics

The analytics for a meta engine are separate from the analytics for its source engines. A click on a result records the document ID as `<source engine>|<document ID>`, and records the source engine of the result.
