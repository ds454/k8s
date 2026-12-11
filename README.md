# k8s
This repository contains a kustomize project that deploys the Locomotive backend on a kubernetes cluster.

## Architecture Rationale
#### Envoy
Even though envoy proxy can safely horizontally scale, it is deployed as a StatefulSet to make debugging pod debugging easier. If we wanted to get really crazy we could embed an instance of auth and auth's redis inside envoy's pod to make session token lookups as fast as possible, but that would require some interesting app labeling and service selecting and would no longer make the envoy pod horizontally scalable.

#### User
User service keeps all of its state in postgresql, so it is a Deployment that can horizontally scale. Postgresql is a single-replica StatefulSet with its own service, `user-db-service`. It has no persistent volume, so the database starts empty whenever its pod restarts.

#### Auth
Auth was designed to horizontally scale safely, so it is set up as a Deployment with its own service for load balancing. Redis, its database, is set up as a StatefulSet with its own service. Redis is not set up to horizontally scale.

#### Game
Game service is set up the same way as user service: a Deployment that can horizontally scale, and its own single-replica postgresql StatefulSet with no persistent volume, behind `game-db-service`.

#### Competition
Competition is not able to safely scale horizontally right now, so it runs a single replica. It uses mongodb instead of postgresql. MongoDB scales horizontally much better and easier than postgresql, making future architecture changes much easier.

#### Steam
Because of tight rate limiting from steam, steam service is deployed as a StatefulSet with a single replica. Were those rate limits removed, steam service could safely horizontally scale.

## Common Config
The ConfigMap `common-config` is how services reference each other. Each service reads its own key for it's gRPC port so things stay consistent.


# Written by Claude, but not vibecoded.
## Competition MongoDB Replica Set
Competition's database runs as a three-member MongoDB replica set (`rs0`), separate from the competition pod. Its manifests live in `ds454/competition/mongo/`:

| File | Resource | Purpose |
|---|---|---|
| `config.yaml` | ConfigMap `competition-db-config` | Root credentials, replica set name, `MONGO_REPLICA_URIS` (the member list), database and collection. Same as local-dev's `db.env`, shared by the replica set, competition service and the judge |
| `service.yaml` | Headless Service `competition-mongo-service` | Stable DNS per member, e.g. `competition-mongo-0.competition-mongo-service:27017` |
| `stateful-set.yaml` | StatefulSet `competition-mongo` | Three `mongod` members started with `--replSet rs0` and a keyfile |
| `cronjob.yaml` | CronJob `competition-mongo-rs-init` (suspended) | Initiates the replica set or adds missing members |

Competition service and the judge connect using `MONGO_REPLICA_URIS`, `MONGO_REPLICA_SET`, `MONGO_DB`, and the root credentials from `competition-db-config`.

### Initiating the replica set
The members start uninitiated. Once all three `competition-mongo` pods are Ready, run the job once:
```
kubectl create job --from=cronjob/competition-mongo-rs-init competition-mongo-rs-init-$(date +%s)
```
The job is idempotent: on a fresh set it runs `rs.initiate` with every host in `MONGO_REPLICA_URIS`; on an existing set it adds any hosts that are missing (one per reconfig, against the primary). After scaling the StatefulSet up, add the new host to `MONGO_REPLICA_URIS` in `competition-db-config` and run the job again.

### Caveats
- Members have no persistent storage. A single restarted member rejoins and resyncs from the others; if all members restart, the data and replica set config are lost and the job must be run again.
- The keyfile is hardcoded in the StatefulSet command and the credentials are in ConfigMaps. This is for demo use only.

## Competition Judge
The judge moves competitions through their states and writes the final results. It runs from one image in two roles, set by `ROLE`. Its manifests live in `ds454/competition/judge/` and `ds454/competition/redis/`, and its config follows local-dev:

| ConfigMap | local-dev file |
|---|---|
| `competition-judge-config` | `env/competition/judge.env` (except `ROLE`) |
| `competition-redis-config` | `env/competition/redis.env` |
| `competition-db-config` | `env/competition/db.env` |
| `common-config` | `env/common.env` |

#### Scheduler
A StatefulSet with one replica, since only one scheduler may run at a time and a StatefulSet stops the old pod before starting its replacement. Redis, which holds the job queue, runs as a second container in the same pod. The scheduler doesn't wait for it: if the scheduler tries to queue a job before redis is up, it crashes and gets restarted. Redis keeps the queue in memory only, so redis exiting restarts every container in the pod in place (a `RestartAllContainers` restart rule): the scheduler starts over with an empty queue and rescans mongo to refill it. The scheduler exiting on its own only restarts the scheduler. The scheduler reaches redis on localhost; everything else uses `competition-redis-service`.

#### Workers
A Deployment that can scale horizontally. Each worker processes `WORKER_MAX_CONCURRENCY` jobs at once. Every transition only applies to a competition in the state it expects, so a job that runs twice does nothing the second time.
