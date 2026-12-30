# Log Processing System

A small Python tool that reads server logs, finds HTTP errors and slow requests, and writes a report.
I use it to practise operations work: running it on EC2, in Docker and on Kubernetes, monitoring it, breaking it and fixing it.

No external Python libraries are needed.

## How it works

```text
server_log.txt -> main.py -> report.txt        (errors, slow requests, summary)
                          -> invalid_log.txt   (lines that could not be parsed)
```

Each log line looks like this:

```text
2026-01-01 | IP:192.168.1.1 | STATUS:500 | TIME:1200ms
```

| Label | Meaning |
|---|---|
| `ERROR:WARNING` | HTTP 4xx |
| `ERROR:CRITICAL` | HTTP 5xx |
| `SLOW:ELEVATED` | 500–999 ms |
| `SLOW:HIGH` | 1000–1999 ms |
| `SLOW:CRITICAL` | 2000 ms or more |

## Run it

```bash
python3 main.py < server_log.txt
cat report.txt
```

Part of the report from the sample log:

```text
[ERROR:CRITICAL & SLOW:HIGH] Line 1 | IP:192.168.1.1 | Status:500 | Time:1200ms
[ERROR:WARNING & SLOW:HIGH] Line 3 | IP:192.168.1.3 | Status:404 | Time:1500ms
[ERROR:CRITICAL & SLOW:CRITICAL] Line 4 | IP:192.168.1.1 | Status:502 | Time:2100ms

Top ERROR IPs:
1. 192.168.1.1 (2 times)
2. 192.168.1.3 (1 times)
```

With Docker (the mounted folder keeps the output files on the host):

```bash
docker run -i --rm -v "$PWD":/app -w /app python:3.12-slim python main.py < server_log.txt
```

It also works with `tail -f server_log.txt | python3 main.py`. Matching lines are written right away, but the summary is only written when the input ends.

## Web service

`python3 app.py` starts a small HTTP server on port 8000.

| Path | Response |
|---|---|
| `/health` | 200 `OK` |
| `/report` | runs `main.py`, then returns the report (200) |
| `/report` on failure | 500, or 504 if it takes more than 30 seconds |

## Monitoring

`phase7-monitoring-lab/monitor.sh` checks `/health` and `/report` with `curl`.
It checks each one 3 times, 10 seconds apart, and looks at the HTTP status and the DNS, connect, first-byte and total time.
If a check fails 3 times in a row, it writes to a log and sends a Telegram alert.

I ran it with cron on EC2. The paths and port (8899) in the script are for that server. The Telegram token is in a file on the server, not in this repo.

## Problems I ran into

**Two bugs found on the VPS.** `parse_line` used a variable that did not exist (`status_ms`), and I had written `is_error` twice instead of `is_slow`. Both are fixed in `0811ab3`.

**`/health` was OK but `/report` returned 500.** I reproduced this on the VPS with an earlier version of the web service. The container was running and the port mapping was correct. `docker logs` showed that `report.txt` was missing. Running `main.py` again created the file and `/report` came back.
What I learned: a healthy container does not mean every endpoint works. The current `app.py` creates the report on each request.

When something breaks, I check from the outside in: `curl` → `docker ps -a` → `docker logs` → `docker exec` only if needed → `curl` again to confirm.

## Kubernetes

I ran this app on a single-node kubeadm cluster on EC2 and practised failures such as OOMKilled, unschedulable Pods, wrong probes and rollback.
Notes: [Kubernetes lab notes](docs/kubernetes-core-lab-evidence.md)

## Not done yet

- Automated tests, especially for invalid log lines
- The Dockerfile and Kubernetes manifests from my labs are not in this repo
- Hourly summary and support for more log formats
