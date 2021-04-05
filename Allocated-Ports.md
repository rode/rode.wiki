A list of ports used by Rode and related services. For the purposes of easier local development, when starting a new component try to pick a port that isn't already in use: 

| service                  | ports                          |
|--------------------------|--------------------------------|
| `rode`                   | `50051` (gRPC), `50052` (HTTP) |
| `grafeas-elasticsearch`  | `8080`                         |
| `rode-ui`                | `3000`                         |
| `collector-harbor`       | `8080`                         |
| `collector-build`        | `8082` (gRPC), `8083` (HTTP)   |
| `collector-sonarqube`    | `8080`                         |
| `collector-coverity`     | `8081`                         |
| `collector-Clair`        | `8081`                         |
| `new-collector-template` | `1233` (gRPC), `1234` (HTTP)   |
| Open Policy Agent        | `8181`                         |
| Elasticsearch            | `9200`, `9300`                 |
| Kibana                   | `5601`                         |