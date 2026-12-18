# Docker Compose setup for DBCA CKAN

## Install Dependencies
- docker
- git
- ahoy (https://github.com/ahoy-cli/ahoy)

## Configure extensions that will be worked on
 - Add any extensions you will be modifying in the file `src/dbca_install_extensions.sh`

## Init and build local dev environment
- ahoy init
  - This will clone the extensions from `dbca_install_extensions.sh` to the `src` folder which will be a mounted folder to the ckan docker containers
  - Copy the `.env.dbca` to `.env` which is the env file uses for the CKAN docker containers
    - Update the `.env` file to. The extension https://github.com/okfn/ckanext-envvars reads this file on CKAN startup and require to be in a certain format. Please read the readme file https://github.com/okfn/ckanext-envvars#ckanext-envvars
      - Enable plugins via `CKAN__PLUGINS`
      - Add/Update CKAN core configuration values
      - Add/Update CKAN extensions configuration values
      - Any updates to this file will recreate the container service to use the updates values when `ahoy up` is used
- ahoy build (Build the projects docker images)
- ahoy up (Starts the projects container services)
  - The first time the CKAN Dev containers are created the mapped volume will look in the `src:/srv/app/src_extensions` folder to install any extensions cloned from the `ahoy init` step and will pip install the extension and any any requirements file if they exists
- To see the list of available commands with short descriptions run ahoy
```
ahoy
NAME:
   ahoy - Creates a configurable cli app for running commands.
USAGE:
   ahoy [global options] command [command options] [arguments...]

COMMANDS:
   attach              Attach to a running container
   build               Build project.
   cli                 Start a shell inside container.
   db-dump             Dump data out into a file. `ahoy db-dump local.dump`
   db-import           Pipe in a postgres dump file.  `ahoy db-import local.dump`
   down                Delete project (CAUTION).
   generate-extension  Generates a new CKAN extension into the src directory
   info                Print information about this project.
   init                Initialise the codebase on first-time setup (ahoy init)
   logs                Show Docker logs.
   open                Open the site in your default browser
   ps                  List running Docker containers.
   recreate            Recreate a local container | ahoy recreate ckan
   restart             Restart Docker containers.
   run                 Run command inside container.
   stop                Stop Docker containers.
   up                  Build project.

GLOBAL OPTIONS:
   --verbose, -v               Output extra details like the commands to be run. [$AHOY_VERBOSE]
   --file value, -f value      Use a specific ahoy file.
   --help, -h                  show help
   --version                   print the version
   --generate-bash-completion

VERSION:
   2.0.2-homebrew

[fatal] Missing flag or argument.
```

## Testing SAML login locally (Pygmy, optional)

By default local dev uses `CKAN_SITE_URL=http://localhost:$CKAN_PORT_HOST` (`5000` unless
you've overridden `CKAN_PORT_HOST` locally, e.g. to avoid a port conflict) — no extra
tooling required, matches upstream `ckan-docker` convention.

Xloader's worker-to-CKAN calls (resource fetch + job-status callback) already work
without any of this, via `CKANEXT__XLOADER__SITE_URL=http://ckan-dev:5000` in `.env` /
`.env.dbca`, which points those calls directly at the `ckan-dev` compose service instead
of round-tripping through `CKAN_SITE_URL`.

The one thing `localhost` can't do is SAML login testing, since the IdP's registered
callback URL won't match `localhost`. To test SAML locally:

1. Install and run [Pygmy](https://github.com/pygmystack/pygmy). Pygmy runs its own
   `amazeeio-haproxy` + `amazeeio-dnsmasq` containers, which route `*.docker.amazee.io`
   traffic (port 80, no port needed) to whichever container asks for it — this is
   different from plain DNS/`extra_hosts`, and needs a container to actually register
   with Pygmy's proxy (see step 2).
2. Layer `docker-compose.pygmy.yml` on top of the normal dev stack to register
   `ckan-dev` with Pygmy's proxy:

   ```sh
   docker compose -f docker-compose.dev.yml -f docker-compose.pygmy.yml up -d
   ```

   This joins `ckan-dev` to Pygmy's `amazeeio-network` and sets `LAGOON_ROUTE` so its
   haproxy picks it up. Requires the `amazeeio-network` Docker network to already exist
   (i.e. Pygmy running) — that's why this isn't in `docker-compose.dev.yml` itself;
   referencing a non-existent external network would break `docker compose up` for
   everyone without Pygmy installed.
3. In `.env`, switch `CKAN_SITE_URL` to the commented-out amazee alternative
   (`http://$LAGOON_LOCALDEV_URL`, no port) if you need CKAN's own site URL to match
   what you're browsing (e.g. for SAML, where the IdP checks the callback domain).
4. When done, bring the stack back up with just `docker-compose.dev.yml` (no
   `-f docker-compose.pygmy.yml`) to leave `ckan-dev` off Pygmy's network again, and
   switch `CKAN_SITE_URL` back to `localhost` — it's a Salsa-internal dependency, not
   something the client or other developers need for normal work.

**Gotcha (fixed, but worth knowing):** `ckan-dev-worker` shares `.env` with `ckan-dev`,
so it also inherits `LAGOON_LOCALDEV_URL`/`HTTP_PORT` — and it has an exposed port via
the `ckan-dev` base image, which is enough for Pygmy's `docker-gen` to register it as a
duplicate route candidate too, breaking haproxy's config for *every* project on the
machine. This happens whenever Pygmy is running, even without ever using
`docker-compose.pygmy.yml`. `docker-compose.dev.yml` blanks both vars for
`ckan-dev-worker` to prevent it — leave that in place.

## Releasing to master (ckanext-dbca pin)

`ckan-docker` and `ckanext-dbca` ship together: master is built from a
`develop -> master` release PR, and the image installs whatever ref
`ckan/setup/dbca_requirements.sh` pins. A branch pin would mean a later rebuild,
e.g. for a CKAN security patch, silently picks up whatever landed on that branch
since, so master must ship a released tag.

1. Release the extension first — see "Releasing a new version of ckanext-dbca" in
   the ckanext-dbca README: merge its `develop -> main` PR and tag the merge commit
   (`1.0.0`, no `v` prefix).

2. Pin that tag in `ckan/setup/dbca_requirements.sh`:

       pip3 install -e git+https://github.com/dbca-wa/ckanext-dbca.git@${CKANEXT_DBCA_REF:-1.0.0}#egg=ckanext-dbca

3. Check it before raising the release PR:

       .github/scripts/check-ckanext-dbca-pin.sh

   It verifies the pin is not a branch, is reachable from ckanext-dbca `main`, and
   that the extension's `develop` is level with `main`. The same script runs as the
   "Release checks" workflow on every PR into master.

Only the production image uses the pin. `Dockerfile.dev` sets
`CKANEXT_DBCA_REF=develop`, so the dev image tracks the extension's develop branch,
and local work uses the checkout mounted at `src/ckanext-dbca` regardless.

## How to implement the security patch for the CKAN
- Run the GH action to generate the image, if not already done. see this https://salsadigital.atlassian.net/wiki/spaces/CKAN/pages/3499819055/CKAN+patching#Upgrade-Salsa-CKAN-Base-Images.
- Update the image version with latest in below files.
   - ckan/Dockerfile
   - ckan/Dockerfile.dev
- Run the build and make sure all patches are applied cleanly ckan/patches

## Updating the Solr image

Production Solr runs `ghcr.io/dbca-wa/ckan-docker-solr`, built by CI from `solr/Dockerfile`. That file starts from the upstream [`ckan/ckan-solr`](https://hub.docker.com/r/ckan/ckan-solr/tags) image and applies Ubuntu security updates on top. Local dev doesn't use it: `docker-compose.yml` runs `ckan/ckan-solr:${SOLR_IMAGE_VERSION}` from `.env`.

To move to a newer upstream image:

1. Find the tag on [Docker Hub](https://hub.docker.com/r/ckan/ckan-solr/tags). Use the CKAN line and the `-spatial` variant, pinned to the Solr minor version, e.g. `2.11-solr9.11-spatial`. Don't use the rolling `2.11-solr9-spatial` tag.
2. Check it before changing anything:
   ```
   docker pull ckan/ckan-solr:2.11-solr9.11-spatial
   docker run --rm --entrypoint java ckan/ckan-solr:2.11-solr9.11-spatial -version
   ```
3. Update the `FROM` line in `solr/Dockerfile` and open a PR to `develop`.
4. Build and test it locally:
   ```
   docker build -t dbca-solr:test solr
   docker run --rm -d --name dbca-solr-test -p 8983:8983 dbca-solr:test
   curl -s 'http://localhost:8983/solr/ckan/admin/ping'
   docker rm -f dbca-solr-test
   ```
   The ping should return `"status":"OK"`.
5. Merge to `develop`. CI builds and pushes `ghcr.io/dbca-wa/ckan-docker-solr:develop` and runs Trivy on it. Deploy that to data-test, then check that search still returns datasets.
6. Release to production with a `develop` → `master` PR, then a new GitHub release on `master`. Don't reuse an existing tag: CI builds images per tag, and the old tag's images are already in use. When CKAN itself hasn't changed, add a suffix to the current version (e.g. `2.11.8-1` after `2.11.8`).
7. CI builds all three images under the new tag: `ghcr.io/dbca-wa/ckan-docker-ckan`, `ckan-docker-ckan-worker` and `ckan-docker-solr`. Point the production Solr deployment at `ckan-docker-solr:<new tag>` and roll it out. CKAN and the worker are only rebuilt, so moving them to the new tag is optional. Check search still returns datasets.

A reindex is only needed when the schema or the Lucene major version changes. Check before releasing:
```
docker run --rm --entrypoint sh <image> -c 'ls /opt/solr/server/solr-webapp/webapp/WEB-INF/lib | grep lucene-core'
```
If the Lucene major version (`9.x`) and `managed-schema` are the same as in production, the existing index carries over. A Lucene patch or minor bump within 9.x doesn't need one. Otherwise run `ckan search-index rebuild` in the CKAN pod after deploying.

The Solr container sets `JAVA_TOOL_OPTIONS=-XX:-UseBASE64Intrinsics` in the cluster (Java4Shell, CVE-2026-114938). Keep it until the image's Java is 17.0.21.1 or later.
