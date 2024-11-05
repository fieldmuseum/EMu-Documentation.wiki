# EMu data for the web

(Updated November 5, 2024)

This page documents EMu infrastructure for the web. It's meant to present a clear
diagram of the data flow from Ross EMu to Elasticsearch.

A = Ross EMu ([emuout](https://github.com/fieldmuseum/emuout) Go CLI to export data from Ross EMu)  
B = MongoDB (Pat's Python syncing script; ask Pat for more info)  
C = Elasticsearch (managed at elastic.co)  

------------

```mermaid
graph TD;
    A-->B;
    B-->C;
```
