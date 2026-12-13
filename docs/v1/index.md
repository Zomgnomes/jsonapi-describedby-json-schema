---
layout: default
title: JSON:API Introspective Write-Schema Profile v1
---

# JSON:API Introspective Write-Schema Profile (v1)

* **Canonical Profile URI:** `https://zomgnomes.github.io/jsonapi-describedby-json-schema/v1/`
* **Status:** `Stable`
* **JSON:API Compatibility:** `1.1+`

---

## 1. Abstract

This document defines a `{json:api}` v1.1 Profile that enables servers to advertise runtime data-validation schemas for write operations (`POST`, `PATCH`, `PUT`, `DELETE`) on a resource or collection endpoint. By leveraging the standard `links.describedby` member and `application/schema+json` documents, clients can dynamically inspect required fields, data types, and conditional validation rules using the server as the single source of truth.

---

## 2. Identification & Negotiation

### 2.1 Profile URI
Servers implementing this profile **MUST** advertise the profile URI in the `Content-Type` header of applicable `{json:api}` responses:

```http
Content-Type: application/vnd.api+json; profile="https://zomgnomes.github.io/jsonapi-describedby-json-schema/v1/"
```

Servers **SHOULD** also include the profile URI in the top-level `jsonapi.profile` array:

```json
{
  "jsonapi": {
    "version": "1.1",
    "profile": [
      "https://zomgnomes.github.io/jsonapi-describedby-json-schema/v1/"
    ]
  }
}
```

### 2.2 Client Requests
Clients wishing to request responses adhering to this profile **MAY** include the profile URI in their `Accept` header:

```http
Accept: application/vnd.api+json; profile="https://zomgnomes.github.io/jsonapi-describedby-json-schema/v1/"
```

---

## 3. Document Rules (`links.describedby`)

### 3.1 Placement
On any resource or collection `GET` response for an endpoint that supports introspective write validation, the top-level `links` object **MUST** contain a `describedby` link object.

### 3.2 Link Object Members
The `describedby` link object **MUST** conform to the following structure:

* **`href` (REQUIRED):** A URI pointing to the JSON Schema descriptor document for the current endpoint.
* **`type` (REQUIRED):** **MUST** be set to `"application/schema+json"`.
* **`meta` (RECOMMENDED):** An object containing metadata about the target schema.
  * **`schemaVersion` (RECOMMENDED):** A semantic version string (e.g., `"1.0.0"`) or content hash representing the current validation ruleset. Clients **MAY** use this value for cache invalidation.

### 3.3 Example Response Snippet
```json
{
  "jsonapi": {
    "version": "1.1",
    "profile": [
      "https://zomgnomes.github.io/jsonapi-describedby-json-schema/v1/"
    ]
  },
  "links": {
    "self": "https://example.com",
    "describedby": {
      "href": "https://example.com",
      "type": "application/schema+json",
      "meta": {
        "schemaVersion": "1.0.0"
      }
    }
  },
  "data": []
}
```

---

## 4. Schema Descriptor Format (`application/schema+json`)

### 4.1 Media Type & Dialect
When a client performs an HTTP `GET` request to the `describedby.href` URI, the server **MUST** respond with:
* HTTP status `200 OK`.
* `Content-Type: application/schema+json`.
* A valid JSON Schema document (Draft `2020-12` or `07` recommended).

### 4.2 Method Mapping via `$defs`
Because a single `{json:api}` endpoint often accepts distinct payload shapes depending on the HTTP method, the root schema document **MUST** organize operation-specific request schemas inside the root `$defs` object, keyed by uppercase HTTP method name:

* **`$defs.POST`:** The JSON Schema describing the expected request body for `POST` requests to the associated endpoint.
* **`$defs.PATCH`:** The JSON Schema describing the expected request body for `PATCH` requests to the associated endpoint.
* **`$defs.PUT`:** The JSON Schema describing the expected request body for `PUT` requests to the associated endpoint.
* **`$defs.DELETE`:** The JSON Schema describing the expected request body for `DELETE` requests (if a request body is accepted).

If an HTTP method is not supported on the endpoint or does not accept a request body, its key **MUST** be omitted from `$defs`.

### 4.3 Shared Sub-Schemas & Pointer Resolution
Shared sub-schemas referenced by method definitions **MUST** reside in the root `$defs` object alongside the HTTP method keys and be referenced using valid JSON Pointers (e.g., `"$ref": "#/$defs/ArticleAttributes"`). Method keys (`POST`, `PATCH`, `PUT`, `DELETE`) are reserved at the root `$defs` level; shared model names **MUST NOT** collide with HTTP method names.

### 4.4 Example Schema Descriptor
```json
{
  "$schema": "https://json-schema.org",
  "$id": "https://example.com",
  "title": "Articles Endpoint Operations",
  "type": "object",
  "\$defs": {
    "ArticleCreateAttributes": {
      "type": "object",
      "required": ["title"],
      "properties": {
        "title": { "type": "string", "minLength": 3, "maxLength": 120 },
        "status": { "type": "string", "enum": ["draft", "published"], "default": "draft" },
        "published_at": { "type": ["string", "null"], "format": "date-time" }
      },
      "if": {
        "properties": { "status": { "const": "published" } }
      },
      "then": {
        "required": ["published_at"]
      }
    },
    "POST": {
      "type": "object",
      "required": ["data"],
      "properties": {
        "data": {
          "type": "object",
          "required": ["type", "attributes"],
          "properties": {
            "type": { "const": "articles" }
          }
        }
      }
    }
  }
}
```

---

## 5. Caching & Performance Considerations

1. **HTTP Caching:** Servers **SHOULD** include `Cache-Control` and `ETag` headers on `application/schema+json` responses so clients and CDNs can cache schemas aggressively.
2. **Version Busting:** Servers **MAY** append `meta.schemaVersion` as a query parameter on `describedby.href` (e.g., `https://example.com`) to enable immutable caching while guaranteeing immediate updates when validation rules change.

---

## 6. Security Considerations

1. **Authorization Alignment:** If a `GET` endpoint requires authentication or authorization, the corresponding `describedby.href` endpoint **SHOULD** enforce equivalent access controls if exposing the validation schema reveals sensitive business logic.
2. **Server-Side Enforcement:** Client-side validation using this profile is an ergonomic enhancement only. Servers **MUST** continue to validate all incoming write payloads independently.