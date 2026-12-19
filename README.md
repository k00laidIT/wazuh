# wazuh

Wazuh decoders and rules for the infrastructure in a typical VMware and Veeam shop: backup, virtualization, network and storage. Each source lives in its own repo, and this one ties them together as git submodules, so you can get them all at once or pick only the ones you need.

Most of these are forks of community projects that already existed. Fixes go back upstream as pull requests where the upstream is active. Only vSphere started here, because nothing current existed for it.

## Sources

| Directory | Source | Repo | Based on | Rule IDs |
|---|---|---|---|---|
| `veeam/` | Veeam Backup & Replication 12.1 and 13.1 | [k00laidIT/veeam-wazuh](https://github.com/k00laidIT/veeam-wazuh) | fork of [mritsurgeon/wazuh](https://github.com/mritsurgeon/wazuh) | v13.1: 131000-133999 (v12.1: 100025-100508, see below) |
| `unifi/` | UniFi Network: CEF export, device syslog, gateway firewall | [k00laidIT/Wazuh-Unifi](https://github.com/k00laidIT/Wazuh-Unifi) | fork of [Halino/Wazuh-Unifi](https://github.com/Halino/Wazuh-Unifi) | 100100-100234 |
| `truenas/` | TrueNAS SCALE: middleware audit, syslog, alert poller, dashboard | [k00laidIT/wazuh-truenas](https://github.com/k00laidIT/wazuh-truenas) | fork of [secopsxsaiyan/wazuh-truenas](https://github.com/secopsxsaiyan/wazuh-truenas) | 100340-100395, 101443-101466 |
| `vsphere/` | VMware vCenter Server and ESXi syslog | [k00laidIT/wazuh-vsphere](https://github.com/k00laidIT/wazuh-vsphere) | new | v8: 140000-140999, v9 reserved: 141000-141999 |

Synology DSM has no directory here. [FarmhouseNetworking/Wazuh-Synology](https://github.com/FarmhouseNetworking/Wazuh-Synology) (MIT, rule IDs 127500-127565) works unmodified, so use it directly.

Each repo's README covers install steps, the product and Wazuh versions it was tested on, and its full rule list. Content that changes between product major versions sits in one directory per version (`v12.1/`, `v13.1/`, `v8/`), each with its own rule-ID range, so two versions can load side by side during an upgrade.

## Rule IDs

The v13.1 Veeam, UniFi, TrueNAS and vSphere ranges don't overlap, so you can load any combination of them on one manager.

The older Veeam v12.1 set, inherited from upstream, uses IDs 100025-100508. Those collide with every UniFi rule and most TrueNAS rules, so don't load v12.1 next to either of them. Use v13.1 instead (it covers VBR 13.1's full event ID list).

If you add rules of your own, pick IDs outside every range listed here, and outside Wazuh's built-in rules (below 100000).

## Getting the content

Clone everything:

```bash
git clone --recurse-submodules https://github.com/k00laidIT/wazuh.git
```

Or clone this repo and pull only the sources you want:

```bash
git clone https://github.com/k00laidIT/wazuh.git
cd wazuh
git submodule update --init vsphere unifi
```

Each submodule follows a branch (see `.gitmodules`). To move them all to the latest commit:

```bash
git submodule update --remote
```

Issues and pull requests for a source go to its own repo, not this one.

## License

The index in this repo is MIT licensed (see `LICENSE`). Each source keeps its own license; check its repo.
