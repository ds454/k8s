# k8s
This repository contains a kustomize project that deploys the Locomotive backend on a kubernetes cluster.

## Architecture Rationale
#### Envoy
Even though envoy proxy can safely horizontally scale, it is deployed as a StatefulSet to make debugging pod debugging easier. If we wanted to get really crazy we could embed an instance of auth and auth's redis inside envoy's pod to make session token lookups as fast as possible, but that would require some interesting app labeling and service selecting and would no longer make the envoy pod horizontally scalable.

#### User
It is unclear if user service is able to safely horizontally scale, so to maximize performance it's a StatefulSet with the server and postresql in a single pod. This way they share a network namespace to minimize db call latency. Its service only exposes the server's gRPC port.

#### Auth
Auth was designed to horizontally scale safely, so it is set up as a Deployment with its own service for load balancing. Redis, its database, is set up as a StatefulSet with its own service. Redis is not set up to horizontally scale.

#### Game
It is also unclear if game service can horizontally scale safely, so it is set up the same way as user service, with the same postgresql database.

#### Competition
Competition is not able to safely scale horizontally right now, so it's set up similar to user service and game service, except it uses mongodb instead of postgresql. MongoDB scales horizontally much better and easier than postgresql, making future architecture changes much easier.

#### Steam
Because of tight rate limiting from steam, steam service is deployed as a StatefulSet with a single replica. Were those rate limits removed, steam service could safely horizontally scale.

## Common Config
The ConfigMap `common-config` is how services reference each other. Each service reads its own key for it's gRPC port so things stay consistent.