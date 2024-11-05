# EMu data for the web

(Updated November 5, 2024)

This page documents EMu infrastructure for the web. It's meant to present a clear
diagram of data flow from our public instance of EMu to Elasticsearch.

A is the public instance of EMu

- A to B uses [emuout](https://github.com/fieldmuseum/emuout) -
Go CLI to export data from EMu and import into MongoDB

B is MongoDB (internally hosted on the cluster)

- B to C uses Pat's Python syncing script; ask Pat for more info

C is Elasticsearch (managed at elastic.co)  

------------

```mermaid
graph TD;
    EMu-->MongoDB;
    MongoDB-->Elasticsearch;
```

## Elasticsearch

Elasticsearch is the primary source for our data served to the web.
Especially for our Vercel hosted websites.
