# Fortune cookie on Kubernetes

A fortune cookie website on Kubernetes. The pods elect a leader with the Bully algorithm
(from our P1 project) and only the leader serves the site. If the leader fails, the others
elect a new one. Assignment: [docs/assignment.md](docs/assignment.md). Experiment results:
[docs/experiments.md](docs/experiments.md).

## How it works

Each pod runs a Bully node (UDP 9000) and an aiohttp server (port 8080). Pod `bully-N` is
node N, so `bully-3` leads when all three pods are up.

A readiness probe on `/leader` passes only on the leader, so the `fortune-web` Service
(NodePort 30080) sends all traffic there. Followers answer 503. The headless Service `bully`
gives each pod the address `bully-N.bully:9000` for the election.

The page retries for up to 15 s, so a failover shows up as a short wait. Open it with
`?demo` to simulate failovers without a server.

## Setup

Python 3.12+:

```sh
python3 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
make install
make test
```

Run one pod locally (it elects itself leader), then open http://localhost:8080:

```sh
BULLY_N=1 BULLY_ID=1 BULLY_PEERS=127.0.0.1:9000 BULLY_STATE_DIR=.state python -m fortune
```

## Run on Kubernetes

Needs Docker, `kubectl` and Kubernetes 1.28+.

**Docker Desktop** (enable Kubernetes in Settings → Kubernetes first):

```sh
kubectl config use-context docker-desktop
make build deploy
```

**kind:**

```sh
make build cluster load deploy
```

Then run `make status` and open http://localhost:30080. Only `bully-3` should be `1/1`
Ready. The other pods show `0/1` on purpose because they fail the leader probe, so
`kubectl rollout status` never finishes.

Don't use `kubectl port-forward`: it sticks to one pod and doesn't follow a failover.

### Kill the leader

```sh
kubectl delete pod bully-3                     # bully-2 takes over, then bully-3 retakes when it is recreated
kubectl scale statefulset bully --replicas=2   # keeps bully-3 down, so bully-2 stays leader
kubectl scale statefulset bully --replicas=3   # brings it back
kubectl logs -f bully-2                        # watch the election
```

### After a code change

```sh
make build redeploy        # Docker Desktop
make build load redeploy   # kind
```

Don't use `kubectl rollout restart`: a StatefulSet rolling update waits for each pod to be
Ready, so it stalls at the first follower.

### Clean up

```sh
make undeploy         # also deletes the state volumes
make cluster-delete   # kind only
```

## Experiments

With the app deployed:

```sh
make loadtest   # experiment 1, about a minute
make failover   # experiment 2, 15 leader failures, about 12 minutes
make report     # redo tables and plots from saved results
```

Results go to `experiments/results/`. Details: [loadtest/README.md](loadtest/README.md),
[experiments/README.md](experiments/README.md).
