# QuestDB for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[QuestDB](https://github.com/questdb/questdb)
— a time-series database with a web console and REST
API for SQL queries and data ingestion — for
TerraMaster NAS devices running TOS 7.0+.

Single container, no external database. Packaged from
the official QuestDB container image,
`questdb/questdb:10.2.0`. Tables and configuration
are stored in the TOS data folder. Only the web
console port is published; the PostgreSQL wire
protocol and InfluxDB line protocol interfaces are
disabled.

## License

QuestDB is licensed under the **Apache License
2.0**; see `upstream-LICENSE.txt`.

## First run

Open the app from the TOS desktop. There is no login
by default and the connection is unencrypted HTTP, so
anyone who can reach the port can query, insert and
delete data. Authentication can be enabled by setting
`http.user` and `http.password` in `conf/server.conf`
inside the TOS data folder and restarting. Use it
only on a trusted LAN, never expose it to the
internet. The first download is about 149 MB.

## Package contents

The submitted package
(`questdb-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `questdb-fe2131art.lang`
and `questdb-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both packages
deterministically; the resulting sha256 values match
the submitted release assets.

## Links

- Upstream: https://github.com/questdb/questdb
- Official site: https://questdb.com/docs/
