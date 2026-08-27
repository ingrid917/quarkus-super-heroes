# API Impact Report

This report was generated deterministically from the OpenAPI contract diff and Quarkus REST client declarations.

## Summary

| Metric | Count |
|---|---:|
| Changed OpenAPI operations | 4 |
| Breaking changes | 4 |
| Discovered REST client calls | 5 |
| Impacted consumers | 0 |

## Breaking or potentially breaking changes

### MOVED: `GET /api/heroes`

- Provider: `rest-heroes`
- Operation ID: `getAllHeroes`
- Contract: `rest-heroes/src/main/resources/openapi/openapi.yml`
- Reason: HTTP method or path changed while operationId remained the same
- Candidate replacement: `GET /api/heroesNEW`

No consumer was found by the current static scanner. Human verification is still required.

### MOVED: `PUT /api/heroes`

- Provider: `rest-heroes`
- Operation ID: `replaceAllHeroes`
- Contract: `rest-heroes/src/main/resources/openapi/openapi.yml`
- Reason: HTTP method or path changed while operationId remained the same
- Candidate replacement: `PUT /api/heroesNEW`

No consumer was found by the current static scanner. Human verification is still required.

### MOVED: `POST /api/heroes`

- Provider: `rest-heroes`
- Operation ID: `createHero`
- Contract: `rest-heroes/src/main/resources/openapi/openapi.yml`
- Reason: HTTP method or path changed while operationId remained the same
- Candidate replacement: `POST /api/heroesNEW`

No consumer was found by the current static scanner. Human verification is still required.

### MOVED: `DELETE /api/heroes`

- Provider: `rest-heroes`
- Operation ID: `deleteAllHeroes`
- Contract: `rest-heroes/src/main/resources/openapi/openapi.yml`
- Reason: HTTP method or path changed while operationId remained the same
- Candidate replacement: `DELETE /api/heroesNEW`

No consumer was found by the current static scanner. Human verification is still required.

## Discovered REST dependencies

| Consumer | Call | Target | Evidence | Confidence |
|---|---|---|---|---|
| rest-fights | `GET /api/heroes/random` | `stork://hero-service` | `rest-fights/src/main/java/io/quarkus/sample/superheroes/fight/client/HeroRestClient.java` | HIGH |
| rest-fights | `GET /api/heroes/hello` | `stork://hero-service` | `rest-fights/src/main/java/io/quarkus/sample/superheroes/fight/client/HeroRestClient.java` | HIGH |
| rest-fights | `POST /api/narration/image` | `stork://narration-service` | `rest-fights/src/main/java/io/quarkus/sample/superheroes/fight/client/NarrationClient.java` | HIGH |
| rest-fights | `GET /api/narration/hello` | `stork://narration-service` | `rest-fights/src/main/java/io/quarkus/sample/superheroes/fight/client/NarrationClient.java` | HIGH |
| rest-fights | `POST /api/narration` | `stork://narration-service` | `rest-fights/src/main/java/io/quarkus/sample/superheroes/fight/client/NarrationClient.java` | HIGH |

> Copilot should explain this report and suggest local adaptations, but it must not invent dependencies that are not listed here.
