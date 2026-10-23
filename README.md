# SNMP measurements for WeeWX

Fetch measurements from network devices using SNMP v1, v2c or v3 and add them to
an existing WeeWX station's LOOP stream. Each configured device has a polling
thread; OIDs, observation names, units and conversions are explicit. An optional
separate archive stores these observations without replacing the weather driver.

Copyright 2022, 2023 Johanna Roedenbeck. Runtime code is GPL-3.0-or-later;
the installer is GPL-3.0-only. See [LICENSE](LICENSE) and source headers.

This repository mirrors upstream source. Install the separately repaired catalog
archive **0.4.post1** below for the maintained WeeWX 5 distribution.
A branch download does not contain those catalog repairs.

## Install

An existing WeeWX station is required. Replace `/path/to/weewx.conf`
with its configuration file before running the commands.

The catalog release requires Python >=3.10,<3.15 and WeeWX >=5.5,<6.

Before running the commands, activate the existing virtual environment that
runs your WeeWX service. Both `python` and `weectl` must come from that
environment. For an OS-packaged WeeWX installation, use compatible distribution
packages instead, or migrate WeeWX and its service to a virtual environment
first. Installing into an unrelated virtual environment will not supply the
running service with dependencies.

Use the dependency versions exercised with this catalog archive. It uses the
PySNMP 4 API, not the API in current PySNMP major releases. Install into the
activated environment:

```sh
python -m pip install 'pysnmp==4.4.12' 'pyasn1==0.4.8' 'pysmi==1.6.3' 'pyasyncore==1.0.5' 'pyasynchat==1.0.5'
```

Use the explicit dependencies above for the catalog archive. The mirror's
`requirements.txt` is a legacy source list, includes standard-library
`threading`, and does not constrain the PySNMP API.

The `pyasyncore` and `pyasynchat` packages replace removed standard-library
modules on newer Python versions. SNMPv3 authentication/privacy also depends on
the algorithms available in that environment.

Use the `weectl` from your WeeWX Python environment:

```sh
weectl extension install https://github.com/weewx-packages/catalog/releases/download/snmp/v0.4.post1/snmp-0.4.post1.tar.gz --config=/path/to/weewx.conf
```

Stock WeeWX 5 accepts this fixed URL or a downloaded copy of the same archive.
No catalog integration is required. Restart WeeWX yourself after configuration
changes.

## Add one measurement

The installer registers `user.snmp.SNMPservice` in `data_services` and
`user.snmp.SNMParchive` in `archive_services` under `[Engine][[Services]]`, and
adds `snmp_binding` with schema `user.snmp.schema`. Keep your station driver and
the other services. Before the first restart, configure devices and observations.
For example, if your device exposes a temperature in tenths of a degree Celsius
at the ENTITY-SENSOR-MIB OID below:

```ini
[SNMP]
    data_binding = None
    [[Cabinet]]
        host = 192.0.2.10
        port = 161
        protocol_version = 2c
        community = YOUR_READ_COMMUNITY
        [[[loop]]]
            [[[[iso.3.6.1.2.1.99.1.1.1.4.1]]]]
                name = extraTemp1
                conversion = lambda x:float(x)/10.0
                unit = degree_C
                group = group_temperature
```

Leave `query_interval` unset in this release; the
[configuration reference](docs/configuration.md) explains the polling limit.
Replace host, community, OID and conversion with your device's values. OID
scaling varies by device; this example does not assert sensor compatibility.
`data_binding = None` disables the extra archive while retaining LOOP injection.
To create `snmp.sdb`, use `data_binding = snmp_binding` after declaring all desired
observations. Back up an existing database before changing its columns. New
fields do not automatically extend an existing schema.

See the [configuration reference](docs/configuration.md) for SNMPv3, multiple
devices, all options, UPS examples and original protocol/MIB links. The source
[example-weewx.conf](example-weewx.conf) is a merge example with placeholders.

## Operate the service

Restart WeeWX and inspect its logs for each `SNMP-<name>` thread and observation
updates. The host must reach each configured UDP SNMP endpoint. The service
contains no general-purpose diagnostic CLI; use an SNMP client to establish the
OID and scale before mapping it. No real network device was queried here.
Do not substitute an unpinned PySNMP installation without checking its API.

Upstream source and [OID notes](https://github.com/roe-dl/weewx-snmp/wiki/OIDs):
[roe-dl/weewx-snmp](https://github.com/roe-dl/weewx-snmp).

<!-- Documentation updated 2026-10-23 by weewx-packages. -->
