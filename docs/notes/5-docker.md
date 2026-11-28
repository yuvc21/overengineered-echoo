# 5 Docker: put the server in a container

> **Status:** done | **Files:** `Dockerfile`, `.dockerignore`

---

## What is happening

I wrapped my server in a Docker container. Now it runs the same way on my laptop, in CI, and later on Cloud Run.

Analogy: a lunchbox. The food (my server) plus everything it needs is packed inside. Wherever I carry it, it tastes the same.

## Key terms

- **Image:** the packed lunchbox, frozen and read-only. Made by `docker build`.
- **Container:** a lunchbox that's opened and running. Made by `docker run`. Many containers can come from one image (like objects from a class in C++).
- **Build context:** the folder after `docker build ... .` The `.` means "send this folder to Docker". `COPY` can only see files inside it.
- **`.dockerignore`:** a "don't pack these" list (`.git`, `build`, `docs`, `*.md`), so the context stays tiny.
- **Multi-stage build:** two `FROM` lines. Stage 1 has the compiler and builds the binary. Stage 2 is small and only copies the binary. The compiler never ships.

## The Dockerfile in 5 ideas

1. `FROM` picks the starting Linux (`ubuntu:24.04`).
2. `RUN` runs a command while building (install g++, compile).
3. `COPY` puts my files inside.
4. `USER app` and `ENV PORT=8080` give a safe non-root user and the port.
5. `CMD` / `ENTRYPOINT` say what runs when the container starts.

The `ubuntu` inside is not my OS. I'm on Arch btw haha, and it doesn't matter: the container brings its own files and shares only the kernel.

## How to test

```bash
sudo docker build -t echoo:dev .
sudo docker run --rm -p 8080:8080 echoo:dev
curl -i localhost:8080/health        # expect 200 and {"status":"ok"}
```

`-p 8080:8080` means `my_machine_port:container_port`.

- [x] image builds
- [x] `/health` returns 200 from the container
- [x] POST and GET a file work

## Mistakes I hit

<details>
<summary>Click to expand</summary>

| Mistake | Symptom | Fix |
|---|---|---|
| Ran `docker` without sudo | `permission denied ... docker.sock` | use `sudo docker` |
| Built in the wrong folder | `Dockerfile: no such file` | `cd` into the project folder |
| Typed the `.dockerignore` text without `printf` | `command not found`, empty file | use the full `printf '...' > .dockerignore` |
| "legacy builder is deprecated" | just a warning | ignore, or `sudo pacman -S docker-buildx` |
| `Temporary failure resolving 'archive.ubuntu.com'` | build couldn't reach the internet | same root cause as the next row |
| `Connection reset by peer` on `curl localhost:8080` | server was fine inside the container | `docker0` had no IP address, see "The long fight" |

</details>

## The long fight (it took me hours)

Honestly, this step did not go smoothly. The Dockerfile was easy. Getting Docker to actually work on my Arch machine was the painful part.

**Round 1: just getting it to build**
- `docker` gave `permission denied`, so I decided to just use `sudo docker` every time.
- The build said `Dockerfile: no such file`. I was in the wrong folder, then I hadn't even created the file yet.
- My `.dockerignore` command failed because I forgot `printf`.
- The "legacy builder is deprecated" warning scared me. It turned out to be harmless.
- Then the real one: `Temporary failure resolving 'archive.ubuntu.com'`. The build couldn't reach the internet, and `apt-get` failed. I had no idea why.

**Round 2: it builds, but the server is unreachable**
- The container started, but `curl localhost:8080/health` gave `Connection reset by peer`.
- I checked the bind address in `server.cpp`: it was already `INADDR_ANY`, so that wasn't it.
- I tried `127.0.0.1` instead of `localhost`: same reset.
- `docker ps` showed the port mapping `0.0.0.0:8080->8080` was fine, and the container was up.
- My own guess: maybe an old server was still running on 8080, like the 4221 mess earlier. I checked with `ss -lntp`: only `docker-proxy` was on 8080, so that wasn't it either.

**Round 3: tearing it apart layer by layer**
- `/proc/net/tcp` inside the container: the server was listening on `0.0.0.0:8080`.
- Sending a request from *inside* the container with `/dev/tcp`: **200 OK**. So my server was fine all along.
- Curling the container's own IP (`172.17.0.3`) from my machine: failed. So the problem was the Docker network, not my code.
- `ip_forward` was `1`, no firewall was running, `docker0` was `UP`... but then I noticed `docker0` had **no `inet` line**. The Docker bridge had no IP address. That also explained the DNS failure in the build.

**The fix:**

```bash
sudo ip addr add 172.17.0.1/16 dev docker0
curl -i localhost:8080/health      # 200 OK
```

Not permanent. If it comes back after a reboot, run it again.

**What I learned:** when something works locally but not through a layer, remove layers until it works, then add them back one at a time. My server was never broken. The thing under it was. My first suspects were my own code and a stale server on the port, and both were innocent.

## Remember

- Image = recipe, container = running instance.
- Multi-stage keeps the compiler out of the final image.
- Container files are temporary. When the container goes, `/data` goes too.
- Debug by removing layers until it works, then adding them back one at a time.
- `0.0.0.0` means every network interface, `127.0.0.1` means only this machine.