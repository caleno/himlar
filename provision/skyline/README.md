# Skyline dashboard

Skyline is the replacement for Horizon. This directory holds the bits that
cannot be done from puppet, the rest of the setup lives in

| what | where |
| --- | --- |
| puppet profile | `profile/manifests/openstack/skyline.pp` |
| config templates | `profile/templates/openstack/skyline/` |
| service configuration | `hieradata/common/modules/skyline.yaml` |
| role (public dashboard) | `hieradata/common/roles/skyline.yaml` |
| role (internal/admin) | `hieradata/common/roles/skyline-mgmt.yaml` |
| location overrides | `hieradata/{bgo,osl,test01,vagrant}/roles/skyline.yaml` |

Upstream docs:

* <https://docs.openstack.org/skyline-console/latest/>
* <https://docs.openstack.org/skyline-console/latest/install/source-install-rhel.html>
* <https://docs.openstack.org/skyline-apiserver/latest/>

Our console fork: <https://github.com/caleno/skyline-console>

## Moving parts, requirements and change surface

Written for review: what this adds, what it needs from outside, how the
secrets are handled, and what can move under us later.

### What gets installed and run

| part | comes from | pinned by | runs as | listens on |
| --- | --- | --- | --- | --- |
| `skyline-apiserver` | pypi | `==8.0.1` in hiera | `skyline` (gunicorn, 4 workers) | `127.0.0.1:28000` |
| `skyline-console` | wheel built from our fork | sha256 of the wheel file | nothing - static files only | - |
| `python3.11` | el9 AppStream | distro | - | - |
| `nginx` | el9 AppStream | distro | `nginx` | `<public1>:443`, `:80` redirect |
| virtualenv | built on the node | `/opt/skyline` | - | - |

Nothing is fetched at runtime: the api server talks only to keystone and the
other openstack APIs, and the console is bytes on disk. The only network
fetch is `pip` during a puppet run that installs or replaces a wheel.

Where each piece comes from, and what pins it:

```mermaid
flowchart LR
    subgraph offnode["Built off-node, once per console change"]
        direction TB
        fork["caleno/skyline-console"] --> bld["build-console.sh"]
        patch["nrec-console.patch"] --> bld
        logos["NREC logos and<br/>front image"] --> bld
        bld --> wheel["console wheel<br/>8.0.0.post1"]
    end

    hiera["profile::openstack::skyline<br/>and its hieradata"]
    pypi["PyPI<br/>skyline-apiserver 8.0.1"]
    rpm["el9 AppStream<br/>python3.11, nginx"]
    sec["Secrets repo<br/>api password, db password,<br/>secret key"]
    tls["TLS cert and DNS<br/>per location"]

    subgraph onnode["Written on the skyline node"]
        direction TB
        venv["/opt/skyline<br/>virtualenv"]
        conf["skyline.yaml<br/>0640, show_diff false"]
        pol["policy/*.yaml"]
        unit["systemd unit"]
        ngx["nginx.conf"]
    end

    wheel -- "pinned by sha256" --> venv
    pypi -- "pinned by version" --> venv
    rpm --> venv
    hiera --> conf
    hiera --> pol
    hiera --> unit
    hiera --> ngx
    sec --> conf
    tls --> ngx
```

### New files vs files already in the tree

29 files, ~2084 insertions. 20 are new and skyline-only (the profile, four
templates, the login image, the hieradata, the provision directory) - they do
nothing until a node gets the `skyline` role.

Nine files that already existed are touched, all additive:

| file | what is added | effect without a skyline node |
| --- | --- | --- |
| `hieradata/common/common.yaml` | 4 address variables, 2 mgmt DNS host entries | inert |
| `hieradata/common/modules/keystone.yaml` | 3 `trusted_dashboards` urls | keystone will redirect to those hostnames after websso |
| `hieradata/common/roles/db-regional.yaml` | `skyline` + `skyline-mgmt` databases, granted to trp `.52`/`.53` | two unused databases exist |
| `hieradata/common/roles/identity.yaml` | `skyline` keystone user with `admin` in the service project; `member` and `reader` roles | **a real credential with admin in `services` exists before anything uses it** |
| `nodes.yaml` | `skyline` in the default vagrant nodeset | **every `vagrant up` builds one more vm** |
| `provision/dataporten/setup.sh` | grants `member`/`reader` to the federated demo group | changes dev environments on next run |
| `tests/01-demo-create-user-and-project.sh` | grants `member`/`reader` to the demo user | same |
| `hieradata/{vagrant,local1,local2,local3}/common.yaml` | three development passwords | dev only |
| `.gitignore` | `/provision/skyline/dist/` | none |

The two in bold are the ones worth a decision rather than a nod. Dropping the
`nodes.yaml` entry (and letting people opt in via `nodes.yaml.local`) and
deferring the keystone user until the first skyline node is deployed are both
one-line changes if that is preferred.

### What it needs provided

| requirement | where it comes from | if missing |
| --- | --- | --- |
| `skyline_api_password` | secrets repo | api server authenticates with an empty password; every login fails at the token exchange |
| `skyline_db_password` | secrets repo | db sync fails, service does not start |
| `skyline_secret_key` | secrets repo | session cookies signed with a predictable key |
| console wheel | built by `build-console.sh`, published to the package repo | puppet's pip step fails |
| DNS + TLS cert per address | location hieradata, cert in `/etc/pki/tls` | nginx refuses to start |
| `member`/`reader` on the user group | himlarcli, **outside this repo** | login works, every list page returns 403 |
| puppet run order | identity and db-regional before the skyline node | db sync and login fail until they have run |

### How the secrets are handled

* No real secret is in this repo. `hieradata/{vagrant,local*}/common.yaml`
  carry throwaway development values only; production values live in the
  secrets repo, which is gitignored here.
* `/etc/skyline/skyline.yaml` is the only file holding a secret. It is
  `0640 skyline:skyline` inside a `0750` directory, and the file resource
  sets `show_diff => false`, so the password and the signing key never appear
  in puppet's output, reports or logs.
* `gunicorn.py`, the systemd unit, `nginx.conf` and the policy files hold no
  secrets and are world-readable.
* One secret per purpose, used once: `skyline_api_password` feeds both the
  keystone user and `system_user_password`, so the account and the config
  cannot drift apart.
* The database grants are host-scoped to the node's trp address, not `%`.
* The api server binds `127.0.0.1` only. nginx is the sole public listener,
  and the firewall opens 80/443 to the same networks as the horizon node.
* The system user holds `admin` in the `services` project, not system scope.
  That is what the upstream install guide prescribes, and it is used for
  catalog, project, domain and neutron-extension reads plus the token
  exchange - see "The system user".

### What can change under us

| moving part | how it changes | what to do about it |
| --- | --- | --- |
| apiserver release | we pin `8.0.1`; upstream moves | bump deliberately, then re-run the policy check - a release can add or re-word rules, and may add a migration |
| skyline's bundled policy rules | change between releases | re-audit our overrides; this is how `add_image` and the designate recordset rules were found |
| our console fork | rebasing on upstream | `nrec-console.patch` may conflict; re-apply and regenerate |
| console build version | pbr derives it from git | pinned to `8.0.0.post1`; the wheel checksum, not the version, triggers reinstall |
| `python3.11` in el9 | distro lifecycle | the profile takes `python_package` as a parameter, so moving to 3.12 is a hiera change |
| nginx proxy locations | must match the catalog | keep `proxy_endpoints` and `service_mapping` in step when a service is added |
| `sso_identity_providers` | exists in newer apiservers, not 8.0.1 | closer fit for the Feide button than `sso_protocols`; revisit when the apiserver moves |
| `enforce_new_defaults` | false today, mirroring our services | granting `member`/`reader` is the prerequisite for flipping both |

### Where we sit in upstream's release series

`8.0.x` is the 2025.1 series, which upstream now carries as
`unmaintained/2025.1`; the maintained branches are `stable/2025.2` (the `9.0.x`
tags) and later. We pin `8.0.1`, the last release in our series.

That leaves one inconsistency worth a decision before this goes much further:
the console is built from our fork of **master**, which is several series ahead
of an `8.0.x` api server. It works - every api the console calls exists in
8.0.1, and the policy rules our overrides name are all still registered - but
it is not a pairing upstream tests. The tidy options are to base the fork on
`unmaintained/2025.1` to match the api server, or to move both to a maintained
series. Neither belongs in this PR.

### What 8.0.1 brought us

Taken deliberately, not as a drive-by bump. It is the same series, so no new
dependencies and no behaviour changes beyond fixes:

* **security** - `/api/v1/query` and `/api/v1/query_range` pass a PromQL
  expression straight to Prometheus. Before 8.0.1 any authenticated user could
  call them; the results were filtered by their `project_id` label, but the
  caller writes the expression and can rewrite that label. They are now
  restricted to `system_admin_roles` / `system_reader_roles`. We never set
  `prometheus_endpoint`, so it stays at the `http://localhost:9091` default and
  there is nothing behind it on our nodes - but the endpoint was reachable, and
  this closes it. (LP#2172655)
* **a database migration** - primary keys on `revoked_token` and `settings`,
  for MySQL/Percona deployments that require them for DML. This is what made
  the old `creates`-stamp guard on the db sync a bug: see above.
* glance fixes that matter to a multi-region install - the image endpoint was
  resolved in the wrong region, and image filters were silently dropped so
  every request listed all images visible to the service user. (LP#2165992)
* orphaned projects no longer raise a `KeyError` in resource listings.
  (LP#2153555)

Checked against 8.0.1 before bumping: the migration chain applies on a fresh
database and on one left at the 8.0.0 revision; all 17 everyday user actions
are still allowed and all 8 intended denials still denied with
`user + member + reader`; and every rule our policy files override is still
registered by the release.

### Backing it out

Remove the `skyline` role from the nodes and the entry in `nodes.yaml`.
Everything else is additive and inert, with the three exceptions noted above:
the keystone user, the two databases and the `trusted_dashboards` urls remain
until removed explicitly.

## How it hangs together

Skyline is two pieces:

* **skyline-apiserver** — a python (gunicorn/uvicorn) service. It authenticates
  against keystone, hands out a JWT session cookie and answers `/api/v1/*`.
  It also decides which policy rules the logged in user passes, which is what
  the console uses to decide what to show.
* **skyline-console** — a static javascript bundle, shipped as a python wheel
  and served by nginx. nginx also reverse proxies every openstack API under
  `/api/openstack/<region>/<service>/`.

```mermaid
flowchart LR
    browser(["Browser"])
    nginx["nginx<br/>public address :443<br/>:80 redirects"]
    static["console static files<br/>served out of the venv"]
    api["skyline-apiserver<br/>gunicorn, 127.0.0.1:28000"]
    apis["Nova, Glance, Neutron,<br/>Cinder, Swift, Designate"]
    ks["Keystone"]
    db[("MariaDB on db-regional<br/>revoked tokens")]

    browser -- https --> nginx
    nginx -- "/" --> static
    nginx -- "/api/openstack/skyline/" --> api
    nginx -- "/api/openstack/REGION/SERVICE/" --> apis
    api -- "login, token exchange,<br/>projects, domains, catalog" --> ks
    api -- session revocation --> db
    api -. "policy answers gate<br/>menus and buttons" .-> browser
```

The profile manages, on the skyline node:

```
/opt/skyline                               virtualenv with both wheels installed
/etc/skyline/skyline.yaml                  from profile::openstack::skyline::config (hiera, deep merged)
/etc/skyline/gunicorn.py                   bind = <bind_address>:<bind_port>
/etc/skyline/alembic.ini                   only used by the one-off db sync
/etc/skyline/policy/<service>_policy.yaml  from profile::openstack::skyline::policies
/etc/systemd/system/skyline-apiserver.service
/etc/nginx/nginx.conf
```

### Why a virtualenv

Skyline requires python >= 3.10 and el9 still ships 3.9 as the system python,
so the install guide's `python3 -m pip install` does not work for us. The
profile builds a virtualenv from the `python3.11` appstream package instead,
which also keeps skyline's pinned fastapi/pydantic/sqlalchemy out of the
system python where the openstack clients live.

Wheels are declared in `profile::openstack::skyline::wheels`:

```yaml
profile::openstack::skyline::wheels:
  skyline-apiserver:
    source:  'skyline-apiserver==8.0.1'    # pypi name, url or local path
    version: '8.0.1'                       # drop to stop checking the version
  skyline-console:
    source:  'https://repo.example/skyline_console-8.0.0-py3-none-any.whl'
    version: '8.0.0'
```

How puppet decides to (re)install depends on where the wheel comes from:

* **A path** (a wheel we built): the wheel checksum is recorded in
  `/opt/skyline/.wheel-<name>.sha256` and it is reinstalled, forcibly,
  whenever the file contents change. The version is irrelevant, which matters
  because ours does not change between builds - see below.
* **Anything else** (a pypi name or url): `pip show <name>` has to report
  `version`, so rolling out a new release means bumping `version` in hiera.

Note on versions: pbr takes the version from git, and `build-console.sh`
applies our patch to the working tree without committing it. Two builds of
the same upstream commit therefore carry the *same* version even though the
bundle differs, and pip will not replace a wheel whose version is already
installed. Renaming the file does not help either - the version lives in the
wheel metadata, not the file name, and pip reads the metadata.

So the script pins `PBR_VERSION` (default `8.0.0.post1`, override with
`NREC_CONSOLE_VERSION`). The file name is then stable, hiera needs no edit
per build, and the checksum above is what actually triggers the reinstall.

The install guide tells you to run `skyline-nginx-generator` to produce
`nginx.conf`. We do not: it needs to talk to keystone on every puppet run and
it would fight puppet over the file. Instead the same config is rendered from
`profile::openstack::skyline::proxy_endpoints`, which is filled from the
`endpoint__*__public` values we already keep in hiera. If a new service is
added to the catalog it has to be added there **and** to `service_mapping` in
`hieradata/common/modules/skyline.yaml`.

### The system user

Skyline needs a keystone account of its own, separate from whoever is logged
in. The api server authenticates with it to

* read the service catalog, to tell the browser where each api lives
  (`get_endpoints`, `get_regions`)
* list the neutron extensions, which is how the network menu decides what to
  show (`nc.list_extensions`)
* list the projects a user may scope to, and the domains
  (`kc.projects.list(user=...)`, `kc.domains.list`)
* exchange a websso or password token for a project scoped one
  (`get_project_scope_token`)

Those are administrative reads across identity and neutron, so it gets
`admin` in the service project - the same thing the upstream install guide
does with `openstack role add --project service --user skyline admin`.

Puppet creates it on the identity node through
`profile::openstack::resource::users`
(`hieradata/common/roles/identity.yaml`):

```yaml
profile::openstack::resource::users::users:
  skyline:
    enabled:  true
    email:    'skyline@localhost'
    password: "%{hiera('skyline_api_password')}"
    domain:   "%{hiera('keystone__default__domain')}"

profile::openstack::resource::users::user_roles:
  "skyline@%{hiera('keystone__service__project')}":
    roles:    'admin'
```

`keystone_user` and `keystone_user_role` are idempotent, so the first puppet
run on the identity node creates the account and every later run is a no-op.
Nothing is created by hand and nothing needs re-running; if the secret
changes, the next run resets the password to match.

The same secret feeds the api server, so the two cannot drift:

| key in `modules/skyline.yaml` | value |
| --- | --- |
| `system_user_name` | `skyline` |
| `system_user_password` | `%{hiera('skyline_api_password')}` |
| `system_project` | `keystone__service__project`, ie. `services` |
| `system_project_domain`, `system_user_domain` | `keystone__default__domain`, ie. `Default` |

Note our service project is `services`; upstream's default is `service`.

**Production** - add `skyline_api_password` to the secrets repo *before*
running puppet on the identity node. Nothing invents it for you, and with an
empty password the api server starts but every login fails on the token
exchange.

**Vagrant and local\*** - a development value is already in
`hieradata/<env>/common.yaml` (`skyline_api_password: 'skyline_pass'`), so the
account comes up with the rest of the environment and there is nothing to do.
Use a throwaway password there, never the production one. To create or
recreate it by hand while testing, on the identity node:

```
source ~/openrc
openstack --insecure user create --or-show --domain Default \
  --password skyline_pass skyline
openstack --insecure role add --project services --user skyline admin
```

And to check the credentials the api server will use actually work:

```
openstack --insecure --os-username skyline --os-password skyline_pass \
  --os-project-name services --os-user-domain-name Default \
  --os-project-domain-name Default token issue
```

## Mimicking the Horizon setup

Horizon's user facing behaviour comes from three places, and each one has an
equivalent here.

### 1. Policy overrides — `profile::openstack::skyline::policies`

Same mechanism, same hiera shape (`openstacklib::policy::base`) as
`profile::openstack::dashboard::policies`, only the path changes from
`/etc/openstack-dashboard/<service>_policy.yaml` to
`/etc/skyline/policy/<service>_policy.yaml`.

The api server re-reads these files when they change, so no restart is needed.
Skyline asks itself the same questions the console asks, so a denied rule
removes the button from the UI instead of producing a failed API call.

One translation was needed: horizon used `rule:system_admin` to mean "nobody,
because the dashboard never holds a system scoped token". Skyline does not
register a `system_admin` rule, so an unresolved rule would only be denied by
accident — we use `!` instead, which means the same thing explicitly.

### 2. Services that are not offered — `service_mapping` / `extension_mapping`

Skyline hides a menu entry when the service behind it has no endpoint. By
listing only the services we run in `service_mapping`, and by leaving
`extension_mapping` empty, the following disappear without touching the
console: Load Balancers, Certificates, VPNs, Firewalls, QoS Policies, Share
File Storage, Key Manager, Orchestration, Databases, Containers and the
ironic parts of the compute menu.

### 3. Panels horizon unregisters — the console patch

`profile/files/openstack/horizon/overrides.py` unregisters a handful of panels.
The skyline menu is compiled into the bundle, so the equivalent lives in
`nrec-console.patch`, applied when the wheel is built:

| horizon (overrides.py) | skyline |
| --- | --- |
| Network → Networks | menu gated on `create_network` |
| Network → Routers | menu gated on `create_router` |
| Network → Floating IPs | menu gated on `create_floatingip` |
| Network → Network Topology | menu gated on `create_network` |
| Compute → API Access | no such panel in skyline |
| Identity → Users | admin console only, admin role required |
| Identity → Application Credentials | menu gated on `keystone:identity:create_application_credential` |
| Settings → Change Password | no such panel in skyline |
| DNS → Reverse DNS | `hidden: true` |
| `AssociateIP.allowed = NO` | `os_compute_api:os-floating-ips:add` denied |

The entries that are gated on a policy rule are the interesting ones: what is
visible is then decided by hiera, per location, without rebuilding anything.
`hidden: true` is used where there is no sensible rule to hang it on (Ports,
Reverse DNS) and where horizon has no panel to begin with.

Known difference from horizon: horizon *unregisters* a panel, which also kills
its url. Hiding a skyline menu entry leaves the route in the bundle, so someone
who types the url still reaches the page — but with the policy overrides above
they get an empty list and no buttons. Removing the routes as well would mean
patching `src/pages/*/routes/index.js`, which conflicts on every rebase, so we
do not.

## Building the console

```
./build-console.sh [build directory]
```

Clones the fork, applies `nrec-console.patch`, drops in the NREC logos from
`profile/files/openstack/horizon/img/` and runs `make package`. Upload the
resulting wheel to the package repo and point
`profile::openstack::skyline::wheels` at it.

### Branding

The console is a webpack bundle, so logos are decided at build time. The
script copies ours over the upstream ones and the patch points the login page
at them:

| skyline asset | ours | where it shows |
| --- | --- | --- |
| `cloud-logo.svg`, `cloud-logo-white.svg` | `logo.svg` | header, once logged in |
| `nrec-logo.svg` | `logo.svg` | login page, above the form |
| `nrec-logo-splash.svg` | `logo-splash.svg` | login page, right hand panel |
| `nrec-partner-{uio,uib,neic,naic}.*` | `uio_emb.png`, `uib_emb.png`, `logo_neic.png`, `logo_naic.svg` | login page footer |
| `nrec-login-full.jpg` | `openstack/skyline/skyline-full-front.jpeg` | login page, right hand image |
| `favicon.ico` | `favicon.ico` | browser tab |

`logo_neic.png` is NeIC, one of the partners - it is not the NREC logo and
belongs only in the partner row. The front image is copied to `.jpg` rather
than `.jpeg` because webpack only matches `/\.(png|gif|jpg)$/` and a `.jpeg`
import fails the build; it is still a jpeg, only the extension differs. The login footer carries the same links and
the same four partner logos, at the same heights, as horizon's
`_login_form_footer.html`.

The build host needs node 16 (lts/gallium) and yarn, which is why this is not
done on the skyline node itself. It also builds on newer node with
`NODE_OPTIONS=--openssl-legacy-provider` (webpack 4 uses an md4 hash that
OpenSSL 3 refuses by default), but node 16 is what the build is specified
against, so prefer it for anything you intend to ship.

When the fork moves, the patch may stop applying - it did once already, when
upstream reformatted the destructuring in `updateMenuItemByAllowed` and added
`domainManager` to it. `git apply --3way` resolves most of it; fix whatever is
left by hand, keeping upstream's version of the surrounding code, then
regenerate with `git diff > nrec-console.patch` and check it against a clean
clone (`git apply --check`), because a 3-way apply leaves the index mid-merge
and makes an in-place check meaningless.

## Trying it in vagrant

The skyline node is part of the default nodeset, so:

```
# build the console wheel and put it where the vm can see it
./provision/skyline/build-console.sh
cp /tmp/skyline-build/skyline-console/dist/*.whl provision/skyline/dist/

# the whole repo is rsynced to /opt/himlar in the vm, and
# provision/skyline/dist/ is gitignored
vagrant up vagrant-skyline-01
```

The wheel file name is stable across builds (the script pins `PBR_VERSION`),
so `hieradata/vagrant/roles/skyline.yaml` needs no edit per rebuild - puppet
notices a new build from the wheel checksum. Then browse to
<https://skyline.iaas.intern/> (vagrant's `domain_frontend`), resolved to
`192.168.0.253` by the dns record in `hieradata/vagrant/common.yaml`.

It depends on `vagrant-identity-01` (creates the skyline service user and the
`member`/`reader` roles) and `vagrant-db-regional-01` (creates the database),
so bring those up first if you are starting from scratch.

The name is `skyline.iaas.intern`, from `domain_frontend` - not
`skyline.vagrant.iaas.intern`, which is `domain_public`. Horizon is
`dashboard.iaas.intern` for the same reason.

**`SEC_ERROR_BAD_SIGNATURE` in the browser is usually the browser, not the
node.** Our leaves are signed by the intermediate in `provision/ca`, and that
CA is generated per host and gitignored - so regenerating it leaves your
browser trusting a root whose key no longer matches, and every himlar vhost
reports a bad signature at once. Delete the old NREC/himlar root under
Firefox's Authorities and re-import `provision/ca/certs/ca.cert.pem`. Worth
checking before chasing the node, because it looks identical to a broken
chain: if horizon is broken too, it is not the dashboard you just deployed. On
the node itself, the chain is fine when

```
openssl verify -CAfile /etc/pki/tls/certs/cachain.pem \
  /etc/pki/tls/certs/skyline.iaas.intern.cert.pem
```

prints OK and the server sends two certificates:

```
openssl s_client -connect skyline.iaas.intern:443 \
  -servername skyline.iaas.intern </dev/null 2>/dev/null | grep -c 'BEGIN CERTIFICATE'
```

Logging in:

* `sso_enabled` is **true** in the vagrant hieradata, so the login page offers
  dataporten. For a local keystone user instead, set it back to false, or
  follow `provision/dataporten/` to make the Feide path work - and check
  `sso_protocols` against what keystone actually registered.
* The user needs `reader` to list anything and `member` to create anything.
  `tests/01-demo-create-user-and-project.sh` grants all three now; an
  environment built before that change has a `demo` user with `user` only,
  and every list page will answer 403 until you re-run the script or grant
  the roles by hand.

Re-running puppet on an **existing** skyline node after this change does two
things worth knowing: pip replaces the api server with 8.0.1, and the db sync
then applies the migration 8.0.1 added. The old `creates` stamp would have
skipped it; the revision guard does not. Watch for

```
Running upgrade 000 -> 001, add primary keys to skyline tables
```

Useful on the node:

```
systemctl status skyline-apiserver
journalctl -u skyline-apiserver -f
tail -f /var/log/skyline/skyline*.log
/opt/skyline/bin/pip list | grep skyline
```

## Feide/dataporten

The dataporten setup itself is unchanged: same registered application, same
keystone redirect URI, same identity provider, mapping and protocol. Skyline
does not need an application of its own, because the OIDC redirect goes to
keystone, not to the dashboard. See `provision/dataporten/` and the vagrant
howto in the iaas docs.

Four things are skyline specific:

1. **The callback url** must be trusted by keystone. Skyline builds it as
   `https://<host>/api/openstack/skyline/api/v1/websso`, where horizon uses
   `/dashboard/auth/websso/`. Both are already listed in
   `keystone::federation::trusted_dashboards`, and because the entries are
   built from `public__address__skyline` they resolve per location - in
   vagrant that is `skyline.iaas.intern`, so there is nothing to add.
2. **`sso_protocols`** must name the federation protocol *registered in
   keystone*, which is not necessarily the auth method name. Check with
   `openstack federation protocol list --identity-provider dataporten`.
   `provision/dataporten/setup.sh` registers `oidc`; production uses
   `openid`. Skyline redirects straight to
   `<keystone>/auth/OS-FEDERATION/websso/<protocol>`, so a wrong name is a
   404 rather than a fallback to something sensible.
3. **`sso_enabled`** is false in the vagrant hieradata so local keystone
   logins keep working. Flip it (and `sso_protocols`) when testing dataporten.
   Newer api servers than the 8.0.1 we pin also have `sso_identity_providers`,
   which takes a `name`/`protocol`/`label` per provider and is a closer match
   for horizon's `websso_choices` + `websso_idp_mapping` (a labelled "Feide"
   button rather than a generic protocol one). It does not exist in 8.0.1, so
   `sso_protocols` is the only lever until the apiserver moves.
4. **The browser needs to resolve the skyline host**, same as the howto's
   `/etc/hosts` entries for the horizon and access nodes.

### The roles a federated user ends up with

`provision/dataporten/setup.sh` maps federated users into the `demo` group and
gives that group a single role:

```
openstack role add --group demo --group-domain dataporten \
  --project demo --project-domain dataporten user
```

Skyline's bundled policies are the new-style ones, which check `role:reader`
to list and `role:member` to change. Our `user` role satisfies neither.
Horizon does not care because our services still run the old policy defaults,
where the same rules are a project id match with no role requirement - so the
same account works in horizon and comes up crippled in skyline.

**Confirmed in vagrant**: with `user` alone, Instances and Images answer

```json
{ "message": "You don't have access to get instances.", "status": 403 }
```

and granting `reader` fixes it. That 403 never reaches nova or glance - the
console makes it up in `getDataWithPolicy` before calling anything - so it
looks like an auth failure while being purely a policy decision. Adding
`reader` restores listing; `member` (or the legacy `_member_`) is what
restores creating.

Role changes take effect on open sessions **immediately**, with no logout: we
run `keystone::token_provider: 'fernet'`, and a fernet token stores only a
minimal payload, so keystone re-derives the role list from current
assignments every time it validates one.

So a federated login looks fine until you open Instances or Volumes. For
testing, grant the group the roles it lacks:

```
openstack role add --group demo --group-domain dataporten \
  --project demo --project-domain dataporten reader
```

### We use RBAC, not policy overrides

The decision is to grant the standard roles rather than rewrite the rules.
The alternative - overriding the role checks in our own policy files - was
rejected: nova and cinder would be two base rules each, but neutron, glance
and designate inline the check in every rule, so it means carrying ~160
overrides and re-auditing them on every skyline upgrade. `member` and
`reader` are the standard project roles and where upstream is heading
anyway.

What that means in practice:

| role | who has it | what it is for |
| --- | --- | --- |
| `user` | our own, granted today | our existing policies and horizon's `keystone_default_role` |
| `member` | add | new-style rules that change things (create, delete, update) |
| `reader` | add | new-style rules that list things |
| `admin` | service accounts, operators | unchanged; skyline's `system_admin_roles` |
| `admin_view` | operators | unchanged; skyline's `system_reader_roles`, ie. read-only admin console |

`user` stays: horizon, our policy files and himlarcli all reference it, and
retiring it is a separate migration.

Done in himlar:

* `profile::openstack::identity::roles_extra` creates `member` and `reader`.
  Keystone's own bootstrap would have, but we run with
  `keystone::bootstrap::bootstrap: false`, so nothing did - they very likely
  do not exist in keystone yet.
* `provision/dataporten/setup.sh` grants all three to the federated `demo`
  group. Granting is an idempotent PUT, so it also fixes an environment that
  already has the `user` assignment.
* `tests/01-demo-create-user-and-project.sh` grants all three to the local
  `demo` user.

**Still to do, outside himlar**: himlarcli assigns the roles for real
federated users, so the group a Feide login lands in needs `member` and
`reader` there too. Until that happens, production skyline logins will list
nothing, exactly as vagrant did before.

Worth knowing for later: our services still run `enforce_new_defaults: false`,
and skyline's config mirrors that. Granting `member`/`reader` is the
prerequisite for flipping both to the new defaults; the roles can be granted
long before that, and are harmless until then.

### Worth re-checking while testing

`setup.sh` registers the identity provider with remote id
`https://auth.feideconnect.no`, which is the old dataporten hostname, while
`keystone::federation::openidc::openidc_provider_metadata_url` points at
`auth.dataporten.no`. The remote id has to match the `iss` dataporten
actually sends (`remote_id_attribute` is `OIDC-iss`), so this is worth
verifying rather than assuming.

## Adding a skyline node

1. Give it a name that resolves to the `skyline` role, e.g. `bgo-skyline-01`
   (`bgo-skyline-mgmt-01` for the internal one).
2. Add a node file under `hieradata/nodes/<location>/` with mgmt `.52`,
   trp `.52` and the public address, see the vagrant node file for an example.
3. Add the public address and the DNS records (`skyline.nrec.no`,
   `skyline-bgo.nrec.no`, `skyline-osl.nrec.no`) in the location hieradata.
4. Make sure the certificate for that name is in place at
   `/etc/pki/tls/{certs,private}/<name>.{cert,key}.pem`.
5. Run puppet on the identity node first (creates the `skyline` service user)
   and on `db-regional` (creates the `skyline` database).

Secrets needed in the secrets repo:

```
skyline_api_password:   # keystone password for the skyline service user
skyline_db_password:    # mariadb password, same user for both databases
skyline_secret_key:     # signing key for the session cookie, keep it secret
```

The vagrant/local hieradata has development values for these.

