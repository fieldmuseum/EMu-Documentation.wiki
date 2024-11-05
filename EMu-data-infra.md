# EMu data for the web

This page documents EMu infrastructure for the web. It's meant to present a clear
diagram of the data flow from Ross EMu to Elasticsearch.

A == Ross EMu (emuout)  
B == MongoDB (Pat's Python syncing script)  
C == Elasticsearch (managed at elastic.co)  

------------

```mermaid
graph TD;
    A-->B;
    B-->C;
```
