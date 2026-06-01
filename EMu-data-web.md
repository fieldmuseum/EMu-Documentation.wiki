# EMu data for the web

(Updated November 5, 2024)

This page documents EMu infrastructure for the web. It's meant to present a clear
diagram of data flow from our public instance of EMu to Elasticsearch.

EMu (Ross EMu, only publically available records)

- EMu to MongoDB uses [emuout](https://github.com/fieldmuseum/emuout) -
Go CLI to export data (`texql` and `texexport` on the command line)

MongoDB (internally hosted on the cluster)

- MongoDB to Elasticsearch uses Pat's Python syncing script; ask Pat for more info

Elasticsearch (managed at Elastic Cloud)  

------------

```mermaid
graph TD;
    EMu-->MongoDB;
    MongoDB-->Elasticsearch;
```

## Elasticsearch

Elasticsearch is the primary source for our data served to the web.

### Third-party access

Read-only API token access can be provided by IT for your project. Once you have access, you
can query Elasticsearch (search and retrieve documents only) using any of the
[Elasticsearch clients](https://www.elastic.co/docs/reference/elasticsearch-clients).

Keep in mind that the Field Museum pays for the Elasticsearch service, so please do not
abuse it. Try to be efficient with your coding and requests.
