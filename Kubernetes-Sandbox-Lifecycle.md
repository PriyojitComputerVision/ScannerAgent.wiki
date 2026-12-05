# Kubernetes sandbox: start and stop

Source code is unpacked and analysed only inside a sandbox: a **Kubernetes Job** in a local
[kind](https://kind.sigs.k8s.io/) cluster when one is available, otherwise the **Python process
sandbox**. This page explains what `pentest-agent` does with the cluster when it starts and when it
stops, and how it repairs the two problems that most often keep a local cluster from coming up
(from **0.3.6**, PyPI `pentest-agent`). Setup from scratch: `k8s/README.md` in the repository.

No Kubernetes is needed to use ScopeGuard: without a usable cluster, scans always fall back to the
Python process sandbox.

## At start

```mermaid
flowchart TD
    A["pentest-agent starts"] --> B{"kubectl found?"}
    B -- no --> P["Python process sandbox"]
    B -- yes --> C{"API server answers?"}
    C -- yes --> R["Apply k8s/sandbox.yaml if needed,<br/>ship the analyzer, isolation probe"]
    C -- no --> D{"kind node container exists?"}
    D -- no --> N["Create the cluster<br/>(K8S_AUTO_CREATE_CLUSTER) + Calico"]
    D -- yes --> E{"Initialised?<br/>(kubelet config present)"}
    E -- no --> H["Half-made node: delete it,<br/>create the cluster again"]
    E -- yes --> F["Start it; point the kubeconfig<br/>at its current API port"]
    N --> R
    H --> R
    F --> R
    R --> K{"Ready within<br/>K8S_STARTUP_WAIT_SECONDS?"}
    K -- yes --> J["Kubernetes Jobs<br/>(isolation verified)"]
    K -- no --> P
```

The start-up banner's **Code sandbox** line says which sandbox scans use. While the cluster is not
ready, the server retries every `K8S_RETRY_SECONDS` in the background.

### Two repairs it makes on its own

| Problem | Why it happens | What the bring-up does |
| --- | --- | --- |
| **New API port after a restart** | Docker gives a restarted kind node a new random host port for its API server (for example `127.0.0.1:63328` before, `:60545` after), while `~/.kube/config` keeps the old one. The API then looks unreachable. | Points the kubeconfig entry `kind-scopeguard` (only that one, only to a loopback address) at the port Docker published now (`docker port scopeguard-control-plane`). |
| **Half-made node** | A `kind create` cut short (Ctrl+C, the server stopping) can leave a node container that runs but was never initialised (no `/var/lib/kubelet/config.yaml`). It can never serve. | Reports it at once instead of waiting the full start-up time; with `K8S_AUTO_CREATE_CLUSTER=true` deletes it (`kind delete cluster --name scopeguard`) and creates the cluster again. |

## At stop (Ctrl+C)

Stopping the server closes the sandbox **at once**, so nothing keeps running after the console is
gone:

1. Every `kubectl`, `kind` and `docker` command still running is ended. They run in their own process
   group, so a console Ctrl+C no longer cuts a cluster creation in half.
2. This server's own Jobs and pods are deleted (other servers' Jobs are left alone).
3. A cluster that was still being created is deleted, so no half-made node is left behind.
4. With `K8S_STOP_NODE_ON_EXIT=true` (default) the kind node is stopped (`docker stop`), **unless
   another ScopeGuard server on this machine still uses it** (for example the chatbot's scanner
   while it restarts with a new allowlist).

The log ends with a line such as:

```text
Kubernetes sandbox closed: 0 command(s) stopped, 1 Job(s) deleted, node scopeguard-control-plane stopped.
```

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| `K8S_KIND_CLUSTER` | `scopeguard` | The local kind cluster to start, repair and stop. |
| `K8S_AUTO_START` | `true` | Start the stopped kind node at server start. |
| `K8S_AUTO_CREATE_CLUSTER` | `true` | Create the cluster (and replace a half-made node) when needed. |
| `K8S_STARTUP_WAIT_SECONDS` | `180` | How long the server waits for the sandbox before it serves. |
| `K8S_RETRY_SECONDS` | `60` | Background retry interval while the cluster is not ready. |
| `K8S_STOP_NODE_ON_EXIT` | `true` | Stop the kind node when the server stops (unless shared). |
| `K8S_VERIFY_NETWORK_ISOLATION` | `true` | Run the isolation probe: a pod must fail to reach the API and the internet. |

## By hand

```bash
uv run python -m scopeguard.k8s --bootstrap      # bring the sandbox up now
docker port scopeguard-control-plane 6443/tcp    # the API port Docker published
kind delete cluster --name scopeguard            # remove a broken cluster; the next start creates it
```
