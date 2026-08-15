This document lists the name, purpose, request schema, and response schema of each server endpoint.

## 1. System Endpoints

### `GET /health`
* **Description:** Retrieves the server status and current application version.
* **Response Body (`application/json`):**
```json
{
  "status": "string",  // "healthy" or "bad"
  "version": "string"  // e.g., "v2026.07.04"
}
```

---

## 2. Words & Etymology Endpoints

### `GET /words/{word}/etymology`
* **Description:** Fetches all etymological data for a specific word, including its complete language tree, historical ancestors, and related metadata.
* **Response Body (`application/json`):**
```json
{
  "family": ["string"]
  "geojson": ["FeatureCollection"]
  "graph": ["Neo4jPath"]
}
```

### `GET /words/{word}/history`
* **Description:** Returns a historical timeline and narrative paragraph detailing the evolution of a word.
* **Response Body (`application/json`):**
```json
{
  "timeline": "Timeline",
  "paragraph": "string"
}
```

### `GET /words/{word}/definition`
* **Description:** Returns the dictionary definition of a specific word.
* **Response Body (`application/json`):**
```json
{
  "definition": "string"
}
```

### `GET /words/{word}/ipa`
* **Description:** Retrieves the International Phonetic Alphabet (IPA) representation for a target word.
* **Response Body (`application/json`):**
```json
{
  "ipa": "string" // UTF-8 encoded string
}
```

### `GET /words`
* **Description:** Typeahead/autocomplete endpoint returning all English words starting with the specified prefix.
* **Query Parameters:**
  * `prefix` (string, required) — The prefix string to search for.
* **Response Body (`application/json`):**
```json
[
  "string"
]
```

---

## 3. Daily Games Endpoints
* **Global Rules:** Returns random daily game data. Tracks history state client-side.
* **Query Parameters:**
  * `attempt` (string, optional) — Optional parameter to track or pass a specific attempt.

### `GET /games/guess/history`
* **Description:** Fetches historical or context data for the daily guessing game session. User guesses the word from its history.

### `GET /games/guess/word`
* **Description:** Retrieves target word information for the daily game. User guesses the language families from the word.
* **Response Body (`application/json`):**
```json
{
  "word": "string"
}
```

### `GET /games/guess/ancestors`
* **Description:** Fetches the list of ancestral roots for the daily target word. User guesses the word from its ancestors.
* **Response Body (`application/json`):**
```json
{
  "ancestors": [
    "string"
  ]
}
```

### `GET /games/guess/tree`
* **Description:** Fetches the structural language tree object for the daily game. User guesses the word from its etymology tree.
* **Response Body (`application/json`):**
```json
{
  "tree": "Tree" // Custom structural Tree representation
}
```

---

## 4. Blog & Article Endpoints

### `GET /blog/articles`
* **Description:** Lists a collection of all available articles with condensed metadata summaries.
* **Response Body (`application/json`):**
```json
{
  "articles": [
    {
      "slug": "string",      // Unique identifier / slug
      "title": "string",     // Article title
      "description": "string", // Brief summary/description
      "published": "string",   // Date published
      "modified": "string"     // Date last modified
    }
  ]
}
```

### `POST /blog/articles`
* **Description:** Creates a new blog post entry.
* **Request Body (`application/json`):**
```json
{
  "title": "string",
  "description": "string",
  "content": "string" // Markdown-annotated content text
}
```

### `GET /blog/articles/{slug}`
* **Description:** Views a full, detailed single article entry by its unique slug identifier.
* **Response Body (`application/json`):**
```json
{
  "slug": "string",
  "title": "string",
  "description": "string",
  "content": "string",   // Full markdown-annotated content body
  "published": "string",
  "modified": "string"
}
```

### `PATCH /blog/articles/{slug}`
* **Description:** Selectively updates fields on an existing article.
* **Request Body (`application/json`):**
```json
{
  "title": "string",       // Optional
  "description": "string", // Optional
  "content": "string"     // Optional markdown-annotated content
}
```

### `DELETE /blog/articles/{slug}`
* **Description:** Deletes a specific article by its unique slug string.
```