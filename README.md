# k8s
This repository contains a kustomize project that deploys the Locomotive backend on a kubernetes cluster.

## Architecture Rationale

#### Envoy

#### User

#### Auth

#### Game

#### Competition

#### Steam

## Common Config
The ConfigMap `common-config` is how services reference each other. Each service reads its own key for it's gRPC port so things stay consistent.