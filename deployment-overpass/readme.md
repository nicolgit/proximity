# Local Overpass API with WSL containers

This setup runs a local instance of **Overpass API** using `wslc`, imports OpenStreetMap data for all of Europe, and keeps the local database synchronized using incremental OSM updates for the same region.

> Overpass Turbo is the web-based query interface. This container runs **Overpass API**, the backend service that exposes the `/api/interpreter` endpoint.

## Prerequisites

Install:

- WSL 2.9.3 or later
- The built-in `wslc` container CLI

Verify the installation:

```powershell
wsl --update
wsl --version
wslc version
```

To start WSL containers, run the commands below from PowerShell. Verify with `wslc run --rm hello-world`.

---

## 1. WSL container configuration

The container uses the `wiktorn/overpass-api:latest` image. The database is stored in the `overpass-db` directory relative to the directory from which `wslc` is executed, so it remains available across container restarts and updates.

The initial import downloads `https://download.geofabrik.de/europe-latest.osm.pbf` and converts it before importing it into Overpass. Europe requires substantially more disk space, memory, and import time than a single-country extract; allow space for the download, conversion, and expanded database.

The image saves the PBF download as `/db/planet.osm.bz2` despite its format. The preprocessing command must explicitly read that file as PBF (`-F pbf`), write the converted XML/BZip2 data to a separate file, and replace the download only after successful conversion. Both files occupy disk space during conversion.

The local database is persisted in `.\overpass-db` when the command is executed from the `deployment-overpass` directory.

Do not remove this directory unless you want to rebuild the database from scratch.

If an existing Italy-only database is present, changing the download and update URLs does not turn it into a Europe database. Stop and remove the container, move or delete the existing `overpass-db` directory, and start again to import Europe into a new database. Do not apply Europe replication diffs using the old Italy replication state.

---

## 2. Start Overpass API

Start the container:

```powershell
New-Item -ItemType Directory -Force -Path (Join-Path $PWD "overpass-db")
wslc run -d --restart unless-stopped --name overpass-for-proximity `
  -p 8080:80 `
  -v "$((Get-Location).Path)\overpass-db:/db" `
  -e OVERPASS_MODE=init `
  -e OVERPASS_PLANET_URL=https://download.geofabrik.de/europe-latest.osm.pbf `
  -e "OVERPASS_PLANET_PREPROCESS=osmium cat /db/planet.osm.bz2 -F pbf -f osm.bz2 -o /db/planet.converted.osm.bz2 --overwrite && mv /db/planet.converted.osm.bz2 /db/planet.osm.bz2" `
  -e OVERPASS_DIFF_URL=https://download.geofabrik.de/europe-updates/ `
  -e OVERPASS_UPDATE_SLEEP=3600 `
  -e OVERPASS_META=no `
  -e OVERPASS_COMPRESSION=lz4 `
  -e OVERPASS_RULES_LOAD=10 `
  -e OVERPASS_STOP_AFTER_INIT=false `
  wiktorn/overpass-api:latest
```

Monitor initialization:

```powershell
wslc logs -f overpass-for-proximity
```

The first startup can take a significant amount of time because the Europe dataset must be downloaded, converted, and imported into the Overpass database.

Once initialization is complete, the local API is available at:

```text
http://localhost:8080/api/interpreter
```

### Troubleshooting initialization

An `Empty reply from server` response during initialization means the HTTP service may not have started yet. Check `wslc logs -f overpass-for-proximity` and wait for `Overpass container ready to receive requests` before testing the API.

The large `/db/planet.osm.bz2` file is the initial download, not the finished database. Removing it after a successful import is normal; the database remains in `/db/db`, with `/db/init_done` marking completed initialization.

Repeated `No database directory. Initializing` messages together with `Failed to process planet file` indicate a failed import and a restart loop, not normal cleanup. In particular:

```text
When reading from STDIN you need to use the --input-format/-F option
to specify the file format. Or are you missing a file name argument?
```

means the preprocessing command did not supply the input file. Use the complete environment value shown in the start command above.

After correcting the container configuration, recreate it with:

```powershell
wslc stop overpass-for-proximity
wslc remove overpass-for-proximity
# Run the complete wslc run command from section 2 again
```

**If initialization is incomplete, recreating the container starts the Europe download again from the beginning.** A plain `wslc restart` does not apply changed environment variables. Do not delete the `overpass-db` directory to fix a preprocessing command.

Use `curl -sS` instead of `curl -s` when diagnosing requests so connection errors are visible.

---

## 3. Test the API

For example, search for the city of Rome:

```bash
curl -sS --max-time 60 -X POST http://localhost:8080/api/interpreter \
  --data-urlencode 'data=[out:json];node["place"="city"]["name"="Roma"];out;'
```

A successful response should contain one or more OSM elements describing Rome.

If the command reports `curl: (52) Empty reply from server`, the API has not returned an HTTP response; this is not an empty query result. Check initialization and container restarts as described above. In PowerShell, use `curl.exe` and place the command on one line instead of using Bash's `\` line continuation.

---

## 4. Check the database freshness

Overpass exposes the timestamp of the OpenStreetMap data currently loaded in the database.

Run:

```bash
curl -s -X POST http://localhost:8080/api/interpreter \
  --data-urlencode 'data=[out:json];out;'
```

Look for:

```json
"osm3s": {
  "timestamp_osm_base": "2026-11-11T07:42:18Z"
}
```

`timestamp_osm_base` represents the timestamp of the OSM data currently available to the Overpass API.

If `jq` is installed, retrieve only the timestamp:

```bash
curl -s -X POST http://localhost:8080/api/interpreter \
  --data-urlencode 'data=[out:json];out;' \
  | jq -r '.osm3s.timestamp_osm_base'
```

Example:

```text
2026-11-11T07:42:18Z
```

Ideally, this timestamp should be reasonably close to the current UTC time.

If the container has been stopped for several days, the timestamp may initially be older while Overpass downloads and applies the missing incremental updates.

---

## 5. Automatic updates

The container periodically retrieves incremental OSM changes from:

```text
https://download.geofabrik.de/europe-updates/
```

The update interval is configured by `OVERPASS_UPDATE_SLEEP`, set to `3600` seconds in the start command. This means that the container checks for updates every hour; new diffs become available according to Geofabrik's publication schedule.

The local replication state is persisted together with the database, so restarting the container does not normally require downloading and importing Europe again.

---

## 6. Force a database update

To trigger the Overpass update process manually:

```powershell
wslc exec -it overpass-for-proximity /app/bin/update_overpass.sh
```

The script retrieves the missing replication diffs and applies them to the existing database.

You should see messages related to downloading and applying updates.

After it completes, check the database timestamp again:

```bash
curl -s -X POST http://localhost:8080/api/interpreter \
  --data-urlencode 'data=[out:json];out;' \
  | jq -r '.osm3s.timestamp_osm_base'
```

The timestamp should advance toward the current OSM dataset timestamp.

---

## 7. Check replication state

The container stores the current OSM replication state in:

```text
/db/replicate_id
```

Inspect it with:

```powershell
wslc exec overpass-for-proximity cat /db/replicate_id
```

The update mechanism uses this state to determine which incremental changes must be downloaded next.

---

## 8. Check update logs

The persistent Overpass update log is available at:

```text
/db/changes.log
```

Display the latest entries with:

```powershell
wslc exec overpass-for-proximity tail -50 /db/changes.log
```

To monitor the container itself:

```powershell
wslc logs -f overpass-for-proximity
```

---

## 9. Update the container image

To update Overpass API itself:

```powershell
wslc pull wiktorn/overpass-api:latest
wslc stop overpass-for-proximity
wslc remove overpass-for-proximity
# Run the complete wslc run command from section 2 again
```

`wslc pull` downloads the current image; recreate the container to apply it.

The Overpass database is preserved because it is stored in the `overpass-db` directory relative to the directory from which `wslc` is executed.

Old unused container images can be removed with:

```powershell
wslc image prune
```

---

## Quick reference

### Start

```powershell
# Run the complete wslc run command from section 2
```

### Stop

```powershell
wslc stop overpass-for-proximity
```

### Restart

```powershell
wslc restart overpass-for-proximity
```

### Follow logs

```powershell
wslc logs -f overpass-for-proximity
```

### Check OSM data timestamp

```bash
curl -s -X POST http://localhost:8080/api/interpreter  --data-urlencode 'data=[out:json];out;'
```

### Force an update

```powershell
wslc exec -it overpass-for-proximity /app/bin/update_overpass.sh
```

### Check replication state

```powershell
wslc exec overpass-for-proximity cat /db/replicate_id
```

### Check update log

```powershell
wslc exec overpass-for-proximity tail -50 /db/changes.log
```

### Update the container image

```powershell
wslc pull wiktorn/overpass-api:latest
wslc stop overpass-for-proximity
wslc remove overpass-for-proximity
# Run the complete wslc run command from section 2 again
```

## Persistence

The `overpass-db` directory contains the persistent Overpass database and synchronization state.

**Do not delete it** during normal container updates or restarts.
