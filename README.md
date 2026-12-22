# Vortex Loader

## Run locally

Run `./run.sh`, then open <http://localhost:8000>. Set `PORT` to use a different
port, for example `PORT=8080 ./run.sh`.

Serve the page over localhost rather than opening `index.html` directly; the
Vortex loader needs a secure origin for its service worker. It also needs access
to the configured Vortex relay and backend.
