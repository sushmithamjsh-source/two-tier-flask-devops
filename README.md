# Two-Tier Flask App with CI/CD

![CI](https://github.com/sushmithamjsh-source/two-tier-flask-devops/actions/workflows/ci.yml/badge.svg)

A containerized Flask web application backed by MySQL, with an automated pipeline
that tests the code and scans both the source and the container image on every push.

Built as a hands-on DevOps project. The application itself is deliberately small,
so the focus stays on containerization, automation, and security.

---

## Architecture

Two containers on a private Docker network. Only the application is reachable from
the host; the database is not exposed.

```
browser ──▶ localhost:5000 ──▶ [ flask container ]
                                      │  private network, hostname "mysql"
                                      ▼
                               [ mysql container ]
                                      │
                                      ▼
                            named volume "mysql-data"
```

The volume sits outside both containers, so data survives rebuilds and container
recreation.

---

## Tech stack

| Layer | Choice |
| --- | --- |
| Application | Flask (Python 3.12) |
| WSGI server | Gunicorn, 2 workers |
| Database | MySQL 8.0 |
| Containers | Docker, Docker Compose |
| CI | GitHub Actions |
| Security scanning | Bandit (source), Trivy (image) |
| Testing | pytest |

---

## Running it locally

Requires Docker and Docker Compose.

```bash
git clone https://github.com/sushmithamjsh-source/two-tier-flask-devops.git
cd two-tier-flask-devops

cp .env.example .env     # then set a database password in .env

docker compose up -d
```

The app is then at http://localhost:5000.

```bash
docker compose ps        # check both containers are healthy
docker compose logs -f   # follow the logs
docker compose down      # stop (data is kept)
docker compose down -v   # stop and delete the data
```

### Running the tests

```bash
pip install -r requirements-dev.txt
pytest -v
```

---

## CI pipeline

Every push to `main` triggers two jobs, running in parallel:

| Job | Steps |
| --- | --- |
| `test` | Install dependencies, run pytest |
| `security` | Bandit on the source, build the image, Trivy on the image |

The tests use Flask's test client, so they need no running container and no
database — they import the application and call it directly. That keeps the
feedback loop at a few seconds.

---

## Security

### Scanning

| Tool | Scope |
| --- | --- |
| Bandit | Python source, for insecure patterns |
| Trivy | The built image, for known CVEs in installed packages |

The first Bandit run reported three findings. All three were investigated and
triaged as false positives:

| Finding | Location | Decision |
| --- | --- | --- |
| B104 — binding to all interfaces | `app.py` | Required for a containerized service to be reachable. Suppressed with a targeted `# nosec B104`. |
| B101 — assert used (x2) | `test_app.py` | Asserts are the point of a test file. Test files excluded from the scan. |

Suppressions are narrow and name the specific check, rather than disabling the
scanner or silencing a whole line.

### Design choices

- **The container runs as a non-root user.** A flaw in the application does not
  give an attacker administrative rights inside the container.
- **The database port is not published.** Only the application container can reach
  MySQL, over the private network. Nothing on the host can.
- **Secrets stay out of version control.** Credentials live in `.env`, which is
  gitignored; `.env.example` documents the required variables without values.
- **Dependencies are pinned** to exact versions, so builds are reproducible.

---

## Other decisions worth noting

- **Dependencies are installed before the application code is copied.** Docker
  caches each layer, so putting the slow `pip install` above the frequently
  changing source means editing the app rebuilds in seconds rather than
  reinstalling every package.
- **The app waits for a database healthcheck**, not just for the container to
  start. MySQL needs 30–60 seconds before it accepts connections; without this the
  application would start too early and crash. A fixed `sleep` would be both
  slower and less reliable.
- **The application retries its database connection** on startup rather than
  failing immediately, so a brief database restart does not take the app down.
- **Gunicorn replaces Flask's development server**, which is single-threaded and
  explicitly not intended for production use.

---

## Production caveats

This runs on a single machine with Compose. For a real deployment:

- Use a managed database rather than a database container
- Store secrets in a secret manager, not a `.env` file
- Add integration tests against a real database alongside the unit tests
- Fail the build on HIGH or CRITICAL Trivy findings, rather than reporting them

---

## Roadmap

- [x] Containerize the application
- [x] Run both tiers with Docker Compose
- [x] Automated tests in CI
- [x] Security scanning in CI
- [ ] Deploy to AWS EC2
- [ ] Jenkins pipeline for deployment

---

## Screenshots

The application:

![The app running](docs/app.png)

The pipeline, both jobs passing:

![The pipeline](docs/pipeline.png)
