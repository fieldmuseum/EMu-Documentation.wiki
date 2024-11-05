# EMu data for the web

(Updated November 5, 2024)

This page documents EMu infrastructure for the web. It's meant to present a clear
diagram of the data flow from our public instance of EMu to Elasticsearch.

A is the public instance of EMu

- A to B uses [emuout](https://github.com/fieldmuseum/emuout) -
Go CLI to export data from public instance of EMu to MongoDB

B is MongoDB

- B to C uses Pat's Python syncing script; ask Pat for more info

C is Elasticsearch (managed at elastic.co)  

------------

```mermaid
graph TD;
    A-->B;
    B-->C;
```
