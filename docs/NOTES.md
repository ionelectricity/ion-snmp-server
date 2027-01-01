# Notes

The README describes the agent; this file says what changed in each version, how it was tested, and what is still open. The newest version comes first.

## 0.3.0: channels and relay groups by id, on ion-lan 0.3

Written 2026-12-31 by kiro-web sampaio96 "December marathon b2b10242", for the unit `open-github-issues/integration-ion-snmp-server` of the December marathon, on the branch `marathon/integration-ion-snmp-server`.

### What changed

- **ion-lan from ion-lan-python.** ion-lan was split on 2026-12-29 ([ion-lan#6](https://github.com/ionelectricity/ion-lan/issues/6)) and archived: the Python package is now in [ion-lan-python](https://github.com/ionelectricity/ion-lan-python), and the device simulator in [ion-lan-simulator](https://github.com/ionelectricity/ion-lan-simulator), which ion-lan-python has as a git submodule. The dependency is `ion-lan>=0.3,<0.4`. ion-lan 0.3.0 is on the branch of [ion-lan-python#2](https://github.com/ionelectricity/ion-lan-python/pull/2), which builds on #1 (the simulator submodule), until both are merged, so the README's clone commands name that branch.
- **Ids ([ion-lan#7](https://github.com/ionelectricity/ion-lan/issues/7)).** ion-lan 0.3 names channels and relay groups by id (`channel1` to `channel4`, `group1` to `group4`), and a reading holds its channels and groups in mappings keyed by id. The agent follows, as the shared design in the marathon's notes (`notes/open-github-issues/ion-lan-strings-design.md`) asks of the integrations:
  - `ionChannelName` is the channel's id (`channel1`, was `Channel 1`), `ionRelayGroupName` the group's (`group2`, was `Group 2`), and `ionRelayGroupChannels` lists ids (`channel1,channel2`, was `1,2`).
  - `ionChannelGroup` (column 3) is the id of the channel's group, a DisplayString such as `group1`, instead of its number (Unsigned32, 1..4). Its Zabbix item stores text, kept only when it changes, like the other text items.
  - The rows keep numeric indexes: the number in the id, so `channel3` is row 3 and `group2` is row 2. SNMP addresses rows with numbers, as Modbus addresses registers, and the design keeps the Modbus addresses (its item 8). `state.CHANNEL_ROWS` and `state.GROUP_ROWS` are the only code that turns an id into a number; the rest works with ids.
  - Log messages name ids: `its relay groups changed: group1: channel1; group2: channel2, channel3`.
  - Phases (L1 to L3) and tariffs keep their numbers, as in ion-lan 0.3.
- **December names (BRANDS.md).** iON Circuits for the relay, with its full name, the iON 4-Circuit Smart Relay, at the top of the README, in the package's description and in the MIB's; "relay" alone stays where the text means any relay. HANblue® for the meter reader in the README, the docstrings, the log messages and the Zabbix template's names and descriptions. Two exceptions:
  - The MIB is 7-bit ASCII, so it writes HANblue without the sign, as it writes Semitronica without the accent, and so do the objects' descriptions it is written from (the Zabbix items' descriptions quote them).
  - Zabbix lets a template's technical name, which the trigger expressions name, hold only letters, digits, spaces, dots, dashes and underscores. It is `iON Circuits and HANblue by SNMP`, and the name Zabbix shows is `iON Circuits and HANblue® by SNMP`. The tags stay `relay` and `hanblue`.

  Identifiers keep their names: the `[hanblue N]` sections, `hanblue_interval`, the MIB's objects, the item keys and the uuids, so that importing the template again updates the old one.
- **The repository's name.** The repository is `ionelectricity/ion-snmp-server` (renamed on 2026-12-29: a server says so). `pyproject.toml` gives `Source` and `Issues` instead of `Homepage`, as ion-modbus-server and ion-prometheus-exporter do, and the MIB's CONTACT-INFO, the template's setup link and the README's commands follow. The distribution and the command keep the name `ion-snmp`, which says neither smart-relay nor contactor, as `ion-modbus` and `ion-prometheus` kept theirs.
- **Version** 0.3.0, which `ionAgentVersion` and the template's vendor version show. The MIB has a new revision, 202612310000Z, which lists the changes. Nothing was released, so nothing is kept for compatibility: `ionChannelGroup` changed its syntax in place.
- **Tests.** The samples and the assertions take ids. Three new tests: `test_values_name_channels_and_groups_by_id`, which checks that every value naming a channel or a group is an id of the right kind, that each row's index is the number in its id, and that the channel and group tables agree; `test_the_frequency_is_channel1s`, which takes the relay's frequency from channel1 by id, whatever the order of the reading's mapping; and `test_names_zabbix_accepts`, which checks the template's technical name, its tags, its keys and that its names say HANblue®. The reader's test of a HANblue® without a meter reading checks the label of its messages.

### How to test

```bash
git clone --recurse-submodules -b marathon/open-github-issues-ion-lan-strings-python https://github.com/ionelectricity/ion-lan-python.git ../ion-lan-python
python3 -m venv .venv && .venv/bin/pip install -e '.[test]' ../ion-lan-python
ION_LAN_SIMULATOR=../ion-lan-python/ion-lan-simulator/simulator/ion_sim.py .venv/bin/python -m pytest
```

After a change to `src/ion_snmp/objects.py`, write the MIB and the template again, as before.

This sandbox had no net-snmp either. As in November, Amazon Linux 2023's own packages of net-snmp 5.9.3 (`net-snmp`, `net-snmp-utils`, `net-snmp-libs` and `net-snmp-agent-libs`, release 5.9.3-2.amzn2023.0.4) were downloaded, unpacked with `rpm2archive` (not installed), and run through small wrappers that set `LD_LIBRARY_PATH` and `MIBDIRS`. `snmptranslate -M +DIR` replaces `MIBDIRS` with the default list plus DIR, so the wrappers also add the unpacked standard MIBs to such a list.

### What was tested (2026-12-31)

- 80 tests pass with ion-lan 0.3.0 from ion-lan-python#2 at f79ce5f and the simulator at its submodule's commit, 9245318, on Python 3.9.25, 3.11.15, 3.12.13 and 3.14.4, with none skipped: the 77 of 0.2.0, ported to ids, and the three new ones. They include the reader against the simulator (groups 1,1,1,2, a fault with its cause, demand management, local control, a regroup at runtime with its log message, a relay that stops answering, a HANblue® without a meter reading), the handler run as snmpd runs it, snmpd 5.9.3 with SNMPv2c, SNMPv3 SHA/AES and SHA-512/AES, SETs refused, `snmptranslate` reading the MIB, and the template's JavaScript under Node.js 24.24.0. ruff 0.17.6 is clean (`ruff check .`).
- The 80 also pass on Python 3.11.15 with ion-lan-python#3 (088fde0), which only changes ion-lan's messages and docs to the product names, and passed (79 then) with #2's earlier head, 226db74.
- Before the change, the same 77 tests passed with ion-lan 0.2.0 from ion-lan-python's `main` (Python 3.11.15). The code of `main` with ion-lan 0.3.0 fails 26 of them.
- `pip install` of this package into an environment with ion-lan 0.2.0 stops with "Could not find a version that satisfies the requirement ion-lan<0.4,>=0.3", because no index has an ion-lan 0.3. The README installs both folders in one command, so pip takes ion-lan from its folder.
- `mypy --strict src/ion_snmp` finds nothing new: its one error, in `__main__.py` (`exc_info`), is on `main` too.
- By hand, as the README sets it up: the `ion-snmp` command under snmpd's `pass_persist`, with `--log-file`, a simulated relay started with `--groups 1,1,2,2` (group1: channel1, channel2; group2: channel3, channel4) and a simulated HANblue®, walked with `snmpwalk` and the MIB. It served `ionChannelName.1.3 = channel3`, `ionChannelGroup.1.3 = group2`, `ionRelayGroupName.1.2 = group2` and `ionRelayGroupChannels.1.2 = channel3,channel4`. After a regroup through the simulator's test interface (`{"groups": [1, 2, 2, 3]}`), the group rows were `channel1`, `channel2,channel3` and `channel4`, and the log said `Relay 1 (Kitchen at 127.0.0.1): its relay groups changed: group1: channel1; group2: channel2, channel3; group3: channel4`.

### What wasn't tested

- A real relay or HANblue®: none was available.
- A running Zabbix: the renamed template wasn't imported, so these are untested: that the import updates the template of 0.2.0 in place (it should, by uuid), that the old template's *…: Group* items go unsupported between the agent's upgrade and the import (they should: they are numeric, and the agent now sends text), and what Zabbix does with their history when their type changes.
- PRTG's MIB Importer, and Debian's or Ubuntu's packaged snmpd.

### Open for Gonçalo

- **Numeric row indexes.** The issue says no driver may index channels or groups with integers. In SNMP the index is part of each OID, and this agent keeps numbers there, the number in the id (`ionChannelVoltage.1.3` is `channel3`), while every value says the id. The alternative is to index the channel and group tables by the ids themselves (`INDEX { ionRelayIndex, IMPLIED ionChannelId }`), which makes an OID end in the id's characters (`ionChannelVoltage.1."channel3"` with the MIB loaded, `.1.99.104.97.110.110.101.108.51` without it). Every OID of those two tables would change, and Zabbix's item keys and PRTG would show the dotted numbers. Default: numbers, as the Modbus server keeps its addresses.
- **`ionChannelGroup` is now text.** It used to hold the number of the group's row, the usual SNMP way to point at a row of another table. It now holds the id (`group2`), as the issue asks of every value that names a group. Say if it should point at the row instead.
- **HANblue® in every Zabbix item name**, such as *HANblue® Main meter: Voltage*, as the product-names change put the sign on every mention in ion-lan-python. Say if the sign should be only in the template's name and description.
- **Names on PyPI.** Neither `ion-lan` nor `ion-snmp` is registered on PyPI, so anyone could register them. Then a `pip install ./ion-snmp-server` without the ion-lan folder, in an environment without ion-lan 0.3, would fetch and run a stranger's `ion-lan`. The README installs both folders in one command, which is safe, and this was so before 0.3 too. Registering placeholder projects for both names would close it.
- The open items of 0.2.0 below are still open.

## 0.2.0: the enterprise number and relay groups

Written 2026-11-30 by the sub-agent "py-readonly" of the Kiro Web thread "November marathon: pip-npm-drivers", on the branch `marathon/pip-npm-drivers`. Its commands are for ion-lan 0.2 in the old ion-lan repository, which is archived now.

### What changed

- **Enterprise number** (7e56785): every object moved from 32473, RFC 5612's number for documentation, to Semitrónica's IANA Private Enterprise Number, 67518: `objects.py`, the MIB, the Zabbix template, the README and the tests.
- **Relay groups** (96c722d), following ion-lan 0.2.0 and the relay's firmware, which replaced its build variants and per-channel modes with relay groups:
  - Removed: `ionRelayVariant`, `ionRelayNeutralCurrent`, `ionChannelMode`, and the L1/L2/L3/N channel names.
  - New table `ionRelayGroupTable` (`ionObjects 4`), indexed by relay and group: `ionRelayGroupName` (Group 1 to Group 4), `ionRelayGroupChannels` (such as `1,2,3`), `ionRelayGroupOn`, `ionRelayGroupMode` (schedule(1), manualOverride(2), managed(3), scheduleOverride(4), localControl(5), timetable(6), fault(7), unknown(8)), `ionRelayGroupModeCause` (empty when there is none) and `ionRelayGroupLocked`. The mode numbers are fixed in `objects.py`, not taken from the order of ion-lan's `RelayMode`.
  - New `ionChannelGroup` (column 3, where the channel's relay state was; `ionChannelRelayOn` moved to 4, which `ionChannelMode` had; voltage and the rest keep their numbers), `ionRelayControllerVersion` (the measuring chip's firmware; `ionRelayFirmwareVersion` is now the network side's, as ion-lan 0.2.0 reports them) and `ionMeterPhasePowerFactor`.
  - The meter tables moved one place to make room: meters `.5`, phases `.6`, tariffs `.7`. Nothing was released, so nothing was kept for compatibility. The MIB has a single revision, 202611300000Z.
  - A group's rows stay while its relay doesn't answer, with their names and channels, but their state has no instances. When an installer regroups the channels, the rows follow at the next reading, and the reader logs the new layout once at INFO.
  - The MIB's conformance groups are now `ionAgentObjectsGroup`, `ionRelayObjectsGroup` and `ionMeterObjectsGroup`, so that they don't read as relay groups. Long enumerations and MANDATORY-GROUPS wrap to fit 80 columns.
  - Zabbix template: a sixth discovery rule, *Relay group discovery* (items such as *Relay Kitchen, Group 1: Mode*), the value map for `ionRelayGroupMode` in place of the two old ones, and two trigger prototypes on the mode: *Protection tripped* (High, fault) and *Switched on the panel* (Warning, localControl). 8 items, 6 rules, 56 item prototypes, 11 trigger prototypes and 1 trigger.
  - Package 0.2.0, needing `ion-lan>=0.2,<0.3`, with the `Private :: Do Not Upload` classifier. Still read only: snmpd refuses every SET.
- **Tests** (a84a863): the snmpd test reads the group table through snmpd, and a second SNMPv3 user with SHA-512, which the README tells installers to create, when snmpd is net-snmp 5.8 or newer. net-snmp's tools print an empty string as `= ""`, without a type, which the test's parser now reads.

### How to test

```bash
git clone -b marathon/pip-npm-drivers https://github.com/ion-intelligent-electricity/ion-lan.git ../ion-lan
python3 -m venv .venv && .venv/bin/pip install -e '.[test]' -e ../ion-lan/python
ION_LAN_SIMULATOR=../ion-lan/simulator/ion_sim.py .venv/bin/python -m pytest
```

After a change to `src/ion_snmp/objects.py`, write the MIB and the template again (`python -m ion_snmp.mib > mibs/SEMITRONICA-ION-MIB.txt`, `python -m ion_snmp.zabbix > templates/zabbix_ion_snmp.yaml`); the tests fail while they are out of date.

This sandbox has no net-snmp installed and no root. For the snmpd and MIB tests, Amazon Linux 2023's own packages of net-snmp 5.9.3 (`net-snmp`, `net-snmp-utils`, `net-snmp-libs`, `net-snmp-agent-libs` and the libraries they need) were found with `dnf` (its cache in scratch), downloaded, turned into tarballs with `rpm2archive` and unpacked, not installed, into `/projects/sandbox/ref/tmp/py-readonly/root`. Small wrappers in `/projects/sandbox/ref/tmp/py-readonly/bin` set `LD_LIBRARY_PATH` and `MIBDIRS`, and the tests run with that folder first on `PATH`. The tests start snmpd themselves, on a free local port, and stop it.

### What was tested (2026-11-30)

- 77 tests pass on Python 3.9.25, 3.11.15 and 3.12.13, against ion-lan's branch at ae3e533, with none skipped: the objects, pass_persist, the configuration, the reader against the simulator (groups 1,1,1,2, a fault with its cause, demand management, local control, a regroup at runtime, a relay that stops answering), the handler run as snmpd runs it, snmpd 5.9.3 with SNMPv2c, SNMPv3 SHA/AES and SHA-512/AES, SETs refused, `snmptranslate` reading the MIB, and the template's JavaScript under Node.js 22. ruff is clean.

### What wasn't tested

- A real relay or HANblue: none was available.
- A running Zabbix: the template wasn't imported. The tests check its structure, its uuids, its keys and OIDs against the objects, and its JavaScript step, but not Zabbix's own import. In particular, how Zabbix's SNMP walk shows an empty `ionRelayGroupModeCause` is untested.
- PRTG's MIB Importer, and Debian's or Ubuntu's packaged snmpd (this was Amazon Linux's build of net-snmp, unpacked, not installed).

### Open for Gustavo

- **Table layout.** The relay groups table sits right after the channels, so the meter tables moved from `.4`-`.6` to `.5`-`.7`. Nothing was released, and the enterprise number changed anyway, so every OID was new already. If you'd rather keep the October numbers for the meter tables, the groups table can move to `.7` instead.
- **Two triggers on the mode** (a tripped protection, High; a switch on the panel, Warning). Say if a switch on the panel shouldn't be a problem at all, or if a single *Locked* trigger would be better.
- **No pending state.** The group table leaves out whether a switch command or a mode change is under way (`pending`, `mode_pending`): they last seconds, and Zabbix walks once a minute. They are one column each if wanted.
- From October, still open: whether PRTG and other systems need anything beyond the MIB, and where installers get CA files and client certificates (`TODO(sampaio96)` in the README).
