Valet **Pro Max** supports the following search engines.
* Elasticsearch 8 (using Docker)
* Elasticsearch 7 (using Docker)
* Elasticsearch 6 (using Docker)
* Opensearch 2 (using Homebrew)
* Opensearch 1 (using Homebrew)

Running Elasticsearch requires Docker. No worries, it's still blazing fast. You can use [Docker Desktop](https://docs.docker.com/desktop/install/mac-install/).

With the following command you can install the search engine or switch between them.

```
valet-pro elasticsearch use elasticsearch8
valet-pro elasticsearch use 8
```
```
valet-pro elasticsearch use elasticsearch7
valet-pro elasticsearch use 7
```
```
valet-pro elasticsearch use elasticsearch6
valet-pro elasticsearch use 6
```
```
valet-pro elasticsearch use opensearch
valet-pro elasticsearch use 2
```

Or with short hand:
```
valet-pro es use <version>
```


The search engine will run on the default port `9200`, and is accessible at http://elasticsearch.test/. You can check your search engine running state and version with:
```
curl localhost:9200
```
