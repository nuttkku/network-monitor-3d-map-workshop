# network-monitor-3d-map-workshop

## Docker: WSL only, stop containers when done (owner rule, 2027-01-02)
Applies to the owner's workstations. Production and KKU servers keep their own Docker setup: never stop containers on a server because of this rule.
- Docker Desktop is being retired. Use Docker Engine inside WSL2 (`docker` / `docker compose` from the WSL shell). Don't start, install or depend on Docker Desktop, and don't add scripts or docs that need it.
- When you finish testing, stop what you started: `docker compose down`. Add `-v` only for throwaway test data, never for volumes that hold real data.
- At the start of a session run `docker ps`. Stop containers that look unused (not part of the current task and not something the owner asked to keep running).
  Stop them, don't delete them: `docker stop` / `docker compose stop`, not `docker rm`, `down -v` or `prune`. If you can't tell whose a container is, list it and ask.
