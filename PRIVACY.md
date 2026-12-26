# Privacy Policy — zepp-life

Last updated: 2026-12-26

zepp-life is a local command line tool for your Zepp Life data. It syncs
daily activity and body measurements into a local SQLite database that
you inspect on your own machine. This policy describes what data
zepp-life processes, what it sends anywhere, and what it never does.

## In short

- zepp-life has no accounts of its own, no analytics, no telemetry and
  no tracking. The author of zepp-life receives none of your data.
- In `export_file` mode zepp-life is fully offline: no keyring access
  and no network requests at all.
- In `cloud_session` mode the only network requests are the Zepp cloud
  syncs described below, made only to the Zepp/Huami cloud endpoints,
  and only when you run `setup` or `sync`.

## Data stored locally

zepp-life keeps the following on your machine, in the platform
configuration and data directories for the app:

- `config.json`: the configured source (`cloud_session` or
  `export_file`), the export folder path in export mode, and the sync
  cursor. Your Zepp token is **never** stored in this file.
- `zepp_life.db`: a SQLite database holding the activity and body
  measurements imported or downloaded so far. It stays there until you
  delete it; deleting the database file removes your local copy.
- Your credentials, in the system keyring only (see below).

`daily`, `body` and `doctor` are read-only: they read these local
files (and, for `doctor`, check the keyring) and never use the network.

## Optional Zepp cloud sync

Cloud mode is off unless you configure it with `zepp-life setup`. It
exists to fetch data that Zepp already holds about you: daily activity
summaries and body measurements (weight) from the Zepp cloud.

### Credentials

- The credential is your Zepp app token (the `apptoken` cookie of your
  Zepp account session), supplied by you. It is read from the terminal
  with echo turned off — never as a command line flag, never from piped
  input, never printed.
- It is stored only in your operating system's keyring (service
  `zepp-life-mcp`, accounts `zepp_auth_token` and `zepp_auth_user_id`),
  alongside your Zepp user id. zepp-life never writes it to disk files,
  logs or error messages, and never puts it in a URL.
- It is sent only as an `apptoken` request header over HTTPS to the
  Zepp/Huami endpoints below. Redirects are not followed, so the header
  cannot travel to another host.
- To revoke it, replace it with `zepp-life setup --replace-token`,
  delete the keyring entries, or revoke the session in your Zepp
  account.

### Data sent to and received from the cloud

When you run a cloud `sync`, zepp-life contacts only:

- `https://api-mifit.huami.com` — authentication probe and the daily
  activity summary endpoint (`/v1/data/band_data.json`);
- `https://api-mifit.zepp.com` — the body measurements endpoint.

What zepp-life sends per sync:

- the `apptoken` header and your user id, to identify the session;
- the requested date window (`from_date` / `to_date`) for activity —
  from the stored sync cursor (default `2020-01-01`) or your date
  flags, to today — or a single bounded request of at most 200 records
  for body measurements;
- standard connection metadata inherent to any HTTPS request (source
  IP address, timestamps, user agent), which the service necessarily
  observes and may log under its own policies.

What zepp-life receives is your activity summaries and body
measurements, stored in the local SQLite database described above. The
cursor advances only when a sync completes in full; a failed sync
writes nothing.

### Persistence, sharing, retention and deletion

- **Sharing:** requests go only to the Zepp/Huami cloud endpoints above,
  and only in cloud mode. zepp-life shares your data with no one else;
  the author receives nothing.
- **Local retention:** the downloaded health data persists in your
  local `zepp_life.db` until you delete it. Deleting the database and
  configuration files, and the keyring entries, removes everything
  zepp-life has stored.
- **Cloud retention and deletion:** the data on Zepp's servers was
  collected by Zepp under your Zepp account, not by zepp-life. How long
  Zepp/Huami retains it and how you exercise deletion rights there is
  governed by Zepp's own privacy policy and your account settings;
  zepp-life cannot delete data held by Zepp.

## Export-file mode

With `--source export-file`, zepp-life imports activity CSV files from
a folder you choose, entirely offline: no keyring, no prompt, no
network. The absolute path of that folder is the only configuration
stored for this mode, and imported rows land in the same local SQLite
database.

## Distribution channels

Binaries are downloaded from GitHub Releases. GitHub may process
standard download/request metadata (such as IP address) under GitHub's
own privacy policy; zepp-life receives none of it.

## Changes to this policy

If this policy changes, the updated version will be published at this
URL with a new "Last updated" date.

## Contact

Questions about this policy: open an issue at
https://github.com/vmvarela/zepp-life/issues
