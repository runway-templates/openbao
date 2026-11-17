# openbao

[OpenBao](https://openbao.org) template for Runway. Secrets manager: store
secrets, issue dynamic credentials, and encrypt data. Open-source fork of
HashiCorp Vault.

Single node with Raft storage on a volume. OpenBao 2.7.1.

**No manual init or unseal.** OpenBao unseals itself on every start with a
static seal key, and sets up an admin login on the first start.

> [!TIP]
> Found a problem, or have an idea for this template?
> [Open an issue](https://github.com/runway-templates/schema/issues/new/choose) in the schema repository.
> Issues for all templates are tracked there. Pull requests are welcome right here.

## Deploy

Deploy OpenBao with one click [from your browser](https://ui.runway.horse/deploy/templates),
or with the Runway CLI:

```sh
runway app create --app=my-openbao --plan=free-launch
runway app deploy template --app=my-openbao --template=openbao
```

To change an [input](#inputs), add it as `key=value` at the end of the second command.

Once the app is up, this prints the connection details for your other apps:

```sh
runway app show --app=my-openbao
```

## Inputs

| Input | Default | Notes |
| --- | --- | --- |
| `image_tag` | `2.7.1` | 2.7 current, 2.6 previous line. Do not downgrade |

## Outputs

`URL`

## Connecting

This one **is** routed. It gets a public HTTPS URL:

```
https://<app>.pqapp.dev
```

`<app>` is your app name. Every request except `/v1/sys/health` needs a
token.

The admin password is in the app config as `OPENBAO_ADMIN_PASSWORD`:

```sh
runway app config ls --app <app>
```

- Web UI: `https://<app>.pqapp.dev/ui/`, method "Username", user `admin`.
- CLI:

  ```sh
  export BAO_ADDR=https://<app>.pqapp.dev
  bao login -method=userpass username=admin
  ```

The `admin` user can do everything. Create narrower policies and auth
methods for your apps; do not hand them the admin login.

## Notes

- **Back up `BAO_STATIC_SEAL_CURRENT_KEY`.** It encrypts the root key on the
  volume. If it is lost or changed, OpenBao cannot unseal and all data is
  gone. There are no recovery keys.
- **Auto-unseal is a static key.** The seal key lives in the app config, next
  to the data. This is simpler than a KMS, but anyone with access to the app
  config and the volume can read all secrets.
- **First start runs self-init** (`initialize` in the config): it adds an
  `admin` policy, enables `userpass`, and creates the `admin` user. The root
  token it used is revoked. The `admin` policy has `sudo` on every path, so
  you do not need a root token.
- **`OPENBAO_ADMIN_PASSWORD` is only read on the first start.** Changing it
  later does nothing. Use `bao write auth/userpass/users/admin/password`.
- **Backups:** `bao operator raft snapshot save backup.snap`.
- **Runs with lockdown.** The volume is mounted at `/openbao`. On every
  start, the image entrypoint writes `BAO_LOCAL_CONFIG` to
  `/openbao/config/local.json`, so edit the app config, not the file. Raft
  data lives in `/openbao/data`. The start command only creates these two
  dirs, since the entrypoint does not.
- `disable_mlock` is on: containers cannot lock memory, and Raft recommends
  it anyway.
- Uses about 30–60 MB RAM when lightly used, so it fits the free plan.

## License

OpenBao is MPL-2.0. This template is maintained by Runway.
