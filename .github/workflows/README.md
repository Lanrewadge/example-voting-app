# Vote image smoke test (pull-request check)

Workflow: [`vote-smoke-test.yml`](vote-smoke-test.yml) · Job name: **Build vote image and require HTTP 200 on /**

## What the check verifies

On every pull request (`opened`, `synchronize`, `reopened`) the job:

1. Checks out the PR head commit (the proposed change, not a fixed baseline).
2. Builds `./vote/Dockerfile` with `./vote` as the build context, targeting the `final` stage (the Dockerfile's last/default stage, i.e. the real application image). No replacement Dockerfile is used.
3. Starts a container from that freshly built image, publishing container port 80 to a free loopback port chosen by Docker (`127.0.0.1::80`).
4. Polls `GET /` every 2s (5s per-request timeout) until it returns **HTTP 200**, for at most 60s.

**Green** means the image built, the container stayed up, and gunicorn served the vote page with HTTP 200.
**Red** means one of these failed. The error annotation says which:

| Failure | What you see |
|---|---|
| Image does not build | The build step fails with Docker's error output |
| Container exits on startup (bad CMD, import error, crash) | `Container is 'exited' (exit code N)`, reported straight away without waiting for the timeout |
| Nothing answers, or it keeps returning non-200 | `did not return HTTP 200 within 60s (last status: X)`, where `000` means no connection |

The **Container logs** step always runs. It prints the container state, the exit code and `docker logs`, so the cause of a red run is in the run log. The container is then removed (`docker rm -f`, `if: always()`).

Safety: `permissions: contents: read` only, `pull_request` (not `pull_request_target`), no secrets, `persist-credentials: false`. The image is never pushed, and nothing outside the runner is touched.

## How to rerun

- **On GitHub:** push a commit to the PR branch, or open the run and choose *Re-run jobs*.
- **Locally**, from the repo root with Docker installed:

```bash
docker build -f vote/Dockerfile --target final -t vote-smoke:local vote
docker run -d --name vote-smoke -p 127.0.0.1::80 vote-smoke:local
PORT=$(docker port vote-smoke 80/tcp | head -n1 | awk -F: '{print $NF}')
for i in $(seq 30); do [ "$(curl -s -o /dev/null -w '%{http_code}' --max-time 5 http://127.0.0.1:$PORT/)" = 200 ] && echo PASS && break; sleep 2; done
docker logs vote-smoke; docker rm -f vote-smoke
```

## Problems found during development

- **Host port conflict (a problem in the CI check, not the app).** My first local run published to a fixed host port 8080, which another service on my machine was already using. `docker run` failed with `address already in use` and the check went red for a reason unrelated to the vote app. I changed the workflow to let Docker pick a free port and read it back with `docker port`. A busy port on the host can no longer cause a false failure.
- **Startup timing.** In my local runs the first probe returned `000` (no connection) because gunicorn was still booting its workers. The second probe, about 2s later, got 200. A single `curl` straight after `docker run` would therefore fail intermittently, which is why the check polls up to a time limit.
- **Deprecated action runtime (a problem in the CI check).** The first hosted run passed but warned that `actions/checkout@v4` targets the deprecated Node 20. I bumped it to `actions/checkout@v5` (Node 24) so the check runs without warnings.
- **Checking that the check can fail.** I ran the same steps locally against two broken containers built from the same image. One started a missing gunicorn module and went red at once (exit code 3, `ModuleNotFoundError` in the logs). The other started a process that never listens on port 80 and went red at the timeout (`last status: 000`). I made no application changes.

## Limitation

The check only proves that the vote web process starts and renders `/`. Redis is not running, so a broken vote submission (`POST /`, which writes to Redis) would still pass. So would a bug in the worker or result services, or a page that returns 200 with the wrong content. Running the image under `docker run` on a CI runner also doesn't reproduce production settings such as resource limits or networking.

## Tested versions

| Item | Value |
|---|---|
| Baseline commit | `63e9150ca17af4ed05880d4245e486481f73fcb4` |
| Workflow commit tested on the hosted runner | `2ca24eb` (final workflow). Later commits change this README only. Every run prints the exact commit it tested in the *Record tested commit* step, and the PR description links the final green run |
| First hosted run | [run 48356408662](https://github.com/Lanrewadge/example-voting-app/actions/runs/48356408662) on `b100204`: green, `GET /` returned HTTP 200 on attempt 2 |
| Runner | GitHub-hosted `ubuntu-24.04` (Ubuntu 24.04.5 LTS), Docker 28.0.4, Buildx v0.39.1, curl 8.5.0, gunicorn 27.0.1 (inside the image) |
| Local equivalent run | Ubuntu 22.04.5 (WSL2), Docker 29.1.3, Buildx v0.30.1, curl 7.81.0, gunicorn 27.0.1 (inside the image) |
