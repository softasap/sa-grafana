sa-grafana
==========


[![CI](https://github.com/softasap/sa-grafana/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/softasap/sa-grafana/actions/workflows/ci.yml)


Usage:
----------------------------------

Simple:

```YAML

- {
    role: "sa-grafana",
    grafana_admin_user: grafana,
    grafana_admin_password: GrAfAnA!,
    option_grafana_tools: true

  }


```

Advanced:

```YAML

vars:

  grafana_custom_properties:
    - {regexp: "^;allow_sign_up =(.*)", line: "allow_sign_up=false"}


roles:
  - {
      role: "sa-grafana",
      grafana_admin_user: grafana,
      grafana_admin_password: GrAfAnA!,

      option_grafana_tools: true
      grafana_tools_dir: /opt/grafana_tools,


      grafana_properties: "{{grafana_custom_properties}}"

    }


```

Wrapping into subfolder: 
------------------------


```
  location /grafana/ {

    proxy_set_header        Host $host;
    proxy_set_header        X-Real-IP $remote_addr;
    proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header        X-Forwarded-Proto $scheme;

    proxy_pass          http://localhost:3000;
    proxy_read_timeout  90;

    rewrite  ^/grafana/(.*)  /$1 break;
  }
```


Installing on Debian / Ubuntu
----------------------------------

The role adds the official Graf Labs APT repository (current official
endpoint `https://apt.grafana.com stable main`, signing key dearmored into
`/etc/apt/keyrings/grafana-archive-keyring.gpg`) and installs the `grafana`
package from the `stable` suite — the legacy retired
`packages.grafana.com/oss/deb` / packagecloud paths are no longer used.

APT Repository (manual equivalent)
----------------------------------

Add the following line to your /etc/apt/sources.list.d/grafana.list file.
```bash
deb [signed-by=/etc/apt/keyrings/grafana-archive-keyring.gpg] https://apt.grafana.com stable main
```
Use the above line even if you are on Ubuntu or another Debian version. There is also a `beta` suite if you want beta or release candidates.

```bash
deb [signed-by=/etc/apt/keyrings/grafana-archive-keyring.gpg] https://apt.grafana.com beta main
```

Then add the signing key. This allows you to install signed packages.

```bash
$ wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana-archive-keyring.gpg > /dev/null
```
Update your Apt repositories and install Grafana

```bash
$ sudo apt-get update
$ sudo apt-get install grafana
```

On some older versions of Ubuntu and Debian you may need to install the apt-transport-https package which is needed to fetch packages over HTTPS.

```bash
$ sudo apt-get install -y apt-transport-https
```

Installing on RHEL / CentOS
----------------------------------

The role imports the official signing key and drops
`/etc/yum.repos.d/grafana.repo` pointing at the current official RPM
endpoint `https://rpm.grafana.com` (replacing the retired
`packages.grafana.com/oss/rpm` baseurl), then installs the `grafana`
package.

Installing on Alpine Linux
----------------------------------

grafana is packaged in the alpine `community` repository — the role
installs the distro package (openrc service `grafana`, config
`/etc/grafana.ini`). There is no official Grafana apk repository.

Version policy
----------------------------------

The role tracks the official repos (apt.grafana.com / rpm.grafana.com
`stable` suite, alpine `community`) instead of pinning a version —
upgrades ride the tracked suite. The `stable` suite resolves to grafana
13.4.x as of December 2026 (upstream latest 13.4.1, 2026-12-22).

Package details
----------------------------------

Installs binary to /usr/sbin/grafana-server
Installs Init.d script to /etc/init.d/grafana-server
Creates default file (environment vars) to /etc/default/grafana-server
Installs configuration file to /etc/grafana/grafana.ini
Installs systemd service (if systemd is available) name grafana-server.service
The default configuration sets the log file at /var/log/grafana/grafana.log
The default configuration specifies an sqlite3 db at /var/lib/grafana/grafana.db
Start the server (init.d service)
Start Grafana by running:

```bash
$ sudo service grafana-server start
```

This will start the grafana-server process as the grafana user, which was created during the package installation. The default HTTP port is 3000 and default user and group is admin.

To configure the Grafana server to start at boot time:

```bash
$ sudo update-rc.d grafana-server defaults 95 10
```

Start the server (via systemd)
----------------------------------

To start the service using systemd:

```bash
$ systemctl daemon-reload
$ systemctl start grafana-server
$ systemctl status grafana-server
```

Enable the systemd service so that Grafana starts at boot.


```bash
sudo systemctl enable grafana-server.service
```


Environment file
----------------------------------

The systemd service file and init.d script both use the file located at /etc/default/grafana-server for environment variables used when starting the back-end. Here you can override log directory, data directory and other variables.

Logging
----------------------------------

By default Grafana will log to /var/log/grafana

Database
----------------------------------

The default configuration specifies a sqlite3 database located at /var/lib/grafana/grafana.db. Please backup this database before upgrades. You can also use MySQL or Postgres as the Grafana database, as detailed on the configuration page.

Configuration
----------------------------------

The configuration file is located at /etc/grafana/grafana.ini. Go the Configuration page for details on all those options.

 Ideas for dashboards:
 ----------------------------------

MYSQL:   https://github.com/percona/grafana-dashboards

Ideas for Tools
----------------------------------

SHELL: https://github.com/hagen1778/grafana-import-export
PYTHON: https://github.com/m110/grafcli  

Dashboard import/export tooling
----------------------------------

With `option_grafana_tools: true` (default) the role installs `jq` and
templates two helper scripts into `grafana_tools_dir` (default
`/opt/grafana_tools`): `export` (pulls dashboards and datasources through
the API for `grafana_organization` using `grafana_api_key` at
`grafana_endpoint`) and `import` (re-uploads exported JSON back).
Credentials default to placeholders — set `grafana_api_key` before use.

Testing
----------------------------------

Two molecule scenarios (Poetry environment, `poetry run molecule ...`):

* `default` — libvirt matrix: `generic/rocky9`, `cloud-image/ubuntu-24.04`,
  `debian/trixie64`, `generic/alpine319`. Verifier asserts package,
  service running+enabled (systemd / openrc), listener on 3000, the
  `/api/health` endpoint answering `"database": "ok"`, installed version
  and templated `grafana.ini` settings.
* `docker` — CI-friendly Ubuntu containers
  (geerlingguy systemd images, safe cgroup-v2 recipe). Same verifier
  surface minus openrc.

Select the role under test with `MOLECULE_TEST_ROLE` (defaults to
`sa-grafana`), e.g. from a consumer checkout:
`MOLECULE_TEST_ROLE=sa-grafana poetry run molecule test -s default`.

Molecule installation notes live in `molecule/default/INSTALL.rst`.

Usage with ansible galaxy workflow
----------------------------------

If you installed the `sa-prometheus-exporters` role using the command


`
   ansible-galaxy install softasap.sa-prometheus-exporters
`

the role will be available in the folder `library/softasap.sa-prometheus-exporters`
Please adjust the path accordingly.

```YAML

     - {
         role: "softasap.sa-nginx"
       }

```  



Copyright and license
---------------------

Code is dual licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) and the [MIT License] (http://opensource.org/licenses/MIT). Choose the one that suits you best.

Reach us:

Subscribe for roles updates at [FB] (https://www.facebook.com/SoftAsap/)

Join gitter discussion channel at [Gitter](https://gitter.im/softasap)

Discover other roles at  http://www.softasap.com/roles/registry_generated.html

visit our blog at http://www.softasap.com/blog/archive.html
