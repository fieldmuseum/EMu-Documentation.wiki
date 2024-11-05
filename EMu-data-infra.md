# EMu data for the web

This page documents EMu infrastructure for the web. It's meant to present a clear
diagram of the data flow from Ross EMu to Elasticsearch.

```mermaid
graph TD;
    Ross EMu (emuout)-->MongoDB;
    MongoDB (Pat's Python syncing script)-->Elasticsearch (managed at elastic.co);
```
