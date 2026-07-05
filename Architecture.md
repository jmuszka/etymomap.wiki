This page outlines the system architecture and chosen technologies for each component.

## System design

```mermaid
architecture-beta
    group client[Client]
    group server[Server]
    group data[Data] in server

    service frontend(internet)[Palate] in client 

    service backend(server)[Larynx] in server 
    service cache(database)[Cache] in data
    service graph(disk)[Graph DB] in data
    service blogs(disk)[Blogs] in server

    blogs:L -- R:backend

    junction c
    frontend:B -- T:c 
    c:B -- T:backend

    junction d
    cache:R -- L:d
    d:R -- L:graph
    d:T -- B:backend
    
```

## Technologies

### Palate

Stack: `React.js` `Vite` `TypeScript` `Tailwind`

Palate is client-side software that allows users to interact with the etymological database by searching for words and rendering them in tree, map, chart, and timeline forms. Designed to be lightweight and minimal.

### Larynx

Stack: `Golang` `Chi`

Larynx serves all requests from the front-end. It takes care of aggregate queries, data validation, and data assembly before returning a response to the client. Designed to be highly parallelizable and handle bulk data requests.

### Cache

Stack: `Redis`

The caching layer stores ephemeral key-value pairs that map individual words to retained JSON responses. Adheres to a least frequently used replacement policy to ensure that commonly-accessed words are served most quickly.

### Graph DB

Stack: `Neo4j`

The heart of EtymoMap. This graph database holds all the semantic relations between the millions of words and ancestor words of the English language. Allows for efficient querying of directed acyclic graph representations of a word's etymological history.

### Blogs

Stack: `SQLite`

Stores the blog posts with minimal performance footprint. Since blogs will very rarely be published, the performance of the quasi read-only database will not be impeded by the limitations of SQLite.