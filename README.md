[README.md](https://github.com/user-attachments/files/36183158/README.md)
# DVWA on Local Kubernetes — AccuKnox Solution Engineer Trainee, Problem 2

Deployed DVWA (Damn Vulnerable Web Application) on a local single-node
Kubernetes cluster (minikube), then demonstrated three attack surfaces from
its documentation. Falco (detection) and KubeArmor (enforcement) were also
deployed to show the runtime-security angle covered in Problem 1's slide deck.

## Contents

| File | What it is |
|---|---|
| `dvwa.yaml` | Namespace + Deployment + ClusterIP Service for DVWA |
| `kubearmor-block-shell.yaml` | KubeArmorPolicy blocking `/bin/sh` and `/bin/bash` in the DVWA pod |
| `cluster-pods-status.txt` | `kubectl get pods -A` output — cluster, DVWA, Falco and KubeArmor all running |
| `falco-dvwa-alert.txt` | Falco alert fired during the attack demo |
| `kubearmor-proof.txt` | KubeArmor enforcement log for the blocked action |

## 1. Cluster setup

```bash
minikube start --driver=docker --cpus=2 --memory=3072
kubectl apply -f dvwa.yaml
kubectl -n dvwa rollout status deploy/dvwa
kubectl -n dvwa port-forward svc/dvwa 8080:80
```

DVWA's Service is `ClusterIP` only, reached locally via `kubectl port-forward` —
it is never exposed outside the cluster, since it is intentionally vulnerable.

One-time app init: open `http://localhost:8080/setup.php`, create/reset the
database, log in `admin` / `password`, set **DVWA Security** to **Low**.

## 2. Attack 1 — SQL Injection

`Vulnerabilities > SQL Injection`

| Input | Result |
|---|---|
| `1` | Normal single-user lookup |
| `' OR '1'='1` | Always-true condition dumps every user |
| `1' UNION SELECT user, password FROM users#` | Leaks usernames and password hashes |

**Cause:** user input concatenated directly into the SQL query.
**Fix:** parameterised queries, least-privilege DB account, input validation.

## 3. Attack 2 — Command Injection

`Vulnerabilities > Command Injection`

| Input | Result |
|---|---|
| `127.0.0.1` | Normal ping output |
| `127.0.0.1; whoami` | Runs as `www-data` inside the container |
| `127.0.0.1; cat /etc/passwd` | Reads arbitrary files in the pod |

Tied to Kubernetes: a compromised pod also exposes its mounted
service-account token —

```bash
kubectl -n dvwa exec deploy/dvwa -- ls /var/run/secrets/kubernetes.io/serviceaccount
```

**Cause:** user input passed to a shell command unsanitised.
**Fix:** avoid shelling out to OS commands, least-privilege RBAC,
`automountServiceAccountToken: false`.

## 4. Attack 3 — Brute Force

`Vulnerabilities > Brute Force`

Ran Hydra against the login form with a small wordlist; no lockout or rate
limiting is enforced, so repeated attempts succeed with `admin` / `password`.

**Fix:** account lockout, rate limiting, MFA, WAF.

## 5. Runtime security: Falco and KubeArmor

- **Falco** detects the shell/command-injection activity at the syscall level
  and raises an alert — see `falco-dvwa-alert.txt`.
- **KubeArmor** enforces `kubearmor-block-shell.yaml`, blocking
  `/bin/sh`/`/bin/bash` in the DVWA pod at the LSM/eBPF layer before the
  shell can run — see `kubearmor-proof.txt`.

This mirrors the "detect vs. enforce" comparison from Problem 1's slide deck:
Falco tells you the attack happened; KubeArmor can stop it.

## Cleanup

```bash
kubectl delete -f kubearmor-block-shell.yaml
kubectl delete ns dvwa
minikube delete
```
