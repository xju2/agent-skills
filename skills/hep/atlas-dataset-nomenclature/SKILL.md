---
name: atlas-dataset-nomenclature
description: Parse, explain, construct, and validate ATLAS dataset names (Rucio DIDs) and software container image names following the ATLAS Dataset Nomenclature note (ATL-COM-GEN-2007-003, v6.1, 2024). Use when decoding MC or data dataset names, AMI tags (e/s/r/p...), DSIDs, physics containers, single- vs double-tag containers, user/group dataset names, or when writing code or rucio/AMI queries that build or check such names.
---

# ATLAS Dataset Nomenclature

Rules for naming ATLAS datasets, dataset containers and software container images, condensed from the ATLAS Dataset Nomenclature note (ATL-COM-GEN-2007-003, draft 6.1, January 2024; also circulated as ATL-COM-SOFT-2023-067). "Must" is a requirement, "should" a recommendation, "may" an option.

Use AMI reference tables, not this file, as the authority for currently valid values (projects, dataTypes, prodSteps, physics groups). Never invent DSIDs, AMI tags, run numbers or period names; if the user needs a real one, say it must be looked up in AMI or Rucio.

## Concepts

- Hierarchy: events ∈ files ∈ datasets ∈ dataset containers ∈ campaigns.
- A production task writes one **dataset** (name ends in `_tid<taskID>`); several tasks are grouped in a **dataset container** (same name without the `_tid` suffix). What physicists call "a dataset" in Rucio and AMI is usually the container.
- Rucio data identifier (DID) = `scope:name`. A DID is never reused, even after deletion.
- For central datasets the scope equals the `project` field, e.g. `mc20_13TeV:mc20_13TeV.…`.
- Official datasets are registered in Rucio and AMI; user and group datasets only in Rucio.
- Downstream code may parse names but must not depend on parsing them for metadata. Get metadata from AMI.

## General syntax

```
scope:project.[otherFields].dataType.[versionTag]
```

Character and length rules:

| Rule | Value |
|---|---|
| Allowed characters | `a-z A-Z 0-9 - _ .` and `:` (only between scope and name). `+` is forbidden. |
| `.` | Only separates fields. Decimals inside a field use `p` (`2p76TeV`, `mu3p5`). |
| `_` | Separates parts within a field; a field must not start or end with `_`. |
| `-` | Readability only, never to mean a sign/polarity. |
| Purely numeric fields | At most one (run number or DSID), fixed width, left zero-filled. |
| Case | Names are case-insensitive for uniqueness and lookup, but the registered case must be preserved. |
| Full name | ≤ 255 chars (scope not counted); official container names ≤ 150 chars; scope ≤ 25 chars. |

Field length limits:

| Field | Max length |
|---|---|
| project (incl. subproject) | 15 |
| datasetNumber (DSID) | 6, 7 or 8 digits |
| physicsShort | 50 |
| prodStep | 15 |
| dataType | 15 |
| AMITag | 32 |
| runNumber | 10 (8 digits normally, 10 if a timestamp) |
| streamName | 40 (calibration stream: 52) |
| periodName | 40 |
| contVersion | 25 |
| user nickname | 20 (scope `user.<nick>` ≤ 25) |

## Fields

**project** — `first[_subproject]`, at most one underscore, ≤ 15 chars. The two trailing digits of the first part are the beam year for data (`data18`) or the campaign start year / release major number for MC (`mc20`, `mc23`), which need not be the production year. The subproject is usually the energy (`13TeV`, `13p6TeV`, `2p76TeV`), or `1beam`, `cos`, `calib`. All datasets with the same project follow the same template. A project must be registered in AMI before use.

**dataType** — `FORMAT[_GROUP]`, ≤ 15 chars, one underscore at most. `FORMAT` is a single upper-case alphabetic word naming the file format; `GROUP` is upper case and identifies the group or derivation (`DAOD_PHYS`, `DAOD_EGAM7`, `DESDM_PHOJET`, `NTUP_COMMON`). Main formats:

| Format | Content |
|---|---|
| RAW | Detector bytestream |
| TXT | Generator text (intermediate) |
| EVNT | Generator output (4-vectors) |
| HITS | Geant4 simulation output |
| RDO | Digitization output / detector readout |
| ESD | Event Summary Data (low-level reco) |
| AOD | Analysis Object Data |
| DAOD | Derived AOD (many flavours) |
| DESD, DRAW | Event selections from ESD / RAW |
| NTUP | Plain ROOT ntuple |
| HIST | Histograms |
| COND | Conditions datasets only |
| PAC | Old software-release datasets only |

**versionTag** — `AMITag1[_AMITag2[...]][_tidNNNNNNNN[_SS]]`.
- AMITag = one lower-case letter + integer < 100000, not zero-padded (`r3486`). Each tag = one software release + transform configuration registered in AMI; the same input + output + tag must be reproducible.
- Tags are appended in processing order: input versionTag + `_` + new tag.
- `_tidNNNNNNN` marks the output of one ProdSys task (the note specifies a zero-filled 7-digit task ID; current task IDs have 8 digits); `_SS` (2 digits) marks a sub-task of a split task. The container drops the `_tid…` part.

**prodStep** and AMI tag letters (≤ 15 chars; other prodSteps are deprecated):

| prodStep | Meaning | In → out | Tag letter |
|---|---|---|---|
| evgen | Event generation | none/EVNT/TXT → EVNT/TXT | `e` |
| simul | Detector simulation | EVNT → HITS | `s` (also `a` for AtlFast) |
| digit | Digitization | HITS → RDO/RAW | `d` |
| recon | Reconstruction | HITS/RDO/RAW → ESD/AOD/DESD/DAOD/HIST/DRAW | `r` ProdSys reco, `f` Tier0 first pass, `c` calibration, `x` express |
| deriv | Derivation (group production) | EVNT/ESD/AOD → DAOD/DESD/NTUP | `p` |
| merge | Merge only | same format in and out | `t` ProdSys, `m` Tier0 (also uses f/r/c/p) |
| evtpick | Event picking | RAW/AOD → DRAW/DAOD | `n` |
| daq | Data acquisition (SFO) | → RAW | none |
| PhysCont | Physics container (data) | — | — |

(The `a` tag for fast simulation is common usage, not in the note's table.)

## Official dataset templates

### Monte Carlo (formed by DEfT / ProdSys)

```
project.datasetNumber.physicsShort.prodStep.dataType.versionTag
mc15_13TeV.300402.Pythia8B_A14_CTEQ6L1_Bs_mu3p5mu3p5.simul.HITS.e4397_s2608
```

- `datasetNumber` (DSID or ProcessID): 6–8 digits, uniquely identifies the physics process and its job-options file. Since mc16, one DSID ↔ one physicsShort.
- `physicsShort`: ≤ 50 chars, controlled by PMG; must include generator, shower/tune, PDF and process (e.g. `PhPy8EG_A14_ttbar_hdamp258p75_nonallhad`).

### Real data, primary (formed by Tier0)

```
project.runNumber.streamName.prodStep.dataType.versionTag
data15_13TeV.00284484.physics_Main.merge.DAOD_SUSY10.f644_m1518_p2425
```

- `runNumber`: 8 digits zero-filled (10 if a timestamp replaced it).
- `streamName`: `type_name`, ≤ 40 chars. Types: `physics`, `express` (both luminosity-accounted), `calibration`, `monitoring`, `debug`, `debugrec`. Never changed from the input dataset.
- versionTag may be absent for RAW: `data18_13TeV.00348885.physics_Main.daq.RAW`.

### Physics containers (data periods)

```
project.periodName.streamName.PhysCont.dataType.contVersion
data15_13TeV.periodA1.physics_Main.PhysCont.AOD.t0pro17_v02
data16_13TeV.periodB.physics_Main.PhysCont.DAOD_SUSY3.grp16_v01_p337
```

- `periodName` ≤ 40 chars, defined by Data Preparation.
- `contVersion` = `{t0pro|repro|pro|grp}NN_vMM[_AMITag]`, ≤ 25 chars. `t0pro` = Tier0 (f tags), `repro` = reprocessing (r tags), `pro` = mix, `grp` = physics-group container (usually p tags, adds the AMI tag). `NN` = reprocessing ordinal (01–99), `MM` = selection version (01–99).

### Calibration

Using physics data: primary-data template with `calibration_…` as stream, e.g. `data08_cosmag.00092094.calibration_IDTracks.daq.RAW`.

Using dedicated data (RAW only):
```
dataNN_calib.xxxxxxxx.calibration_DetectorPart-meta-information.daq.RAW
data08_calib.00654321.calibration_LArElec-Pedestal-Medium-EM.daq.RAW
```
The part after `calibration_` is ≤ 38 chars (whole stream ≤ 50).

## Other conventions

**User and group datasets** — `scope:scope.otherFields`, where scope is `user.<nickname>` or `group.<groupName>` (groupName from the AMI physics-group table, not a dataTypeGroup). `otherFields` is free but must be unique in the scope and the name ≤ 255 chars; follow a consistent scheme, especially for groups. Example: `user.jdoe:user.jdoe.mc20_13TeV.410470.ntuple.v1`. Users need a Rucio nickname first; writing to a group scope needs the VOMS role.

**Conditions** — `project.internalCondNumber.datasetUsage.COND`, no version. Projects: `condR2_data` (since Run 2), `cond09_mc`. `datasetUsage` ≤ 30 chars (`lar`, `gen`, `fastsim`). Example: `condR2_data:condR2_data.000030.gen.COND`.

**Database releases** — `ddo.NNNNNN.[otherFields].vDBReleaseVersion`, e.g. `ddo:ddo.000001.Atlas.Ideal.DBRelease.v290601`.

**Software release datasets (obsolete)** — `sit.nnnnnn.AtlasSWReleaseGroupName.[arch_compiler].PAC.vMMmmp[cc]`, e.g. `sit.000001.AtlasProduction.x86_64_slc6_gcc48_opt.PAC.v20015600` (release 20.1.5.6).

**Application-internal datasets** — a subsystem may only append suffixes, e.g. PanDA's `_disNN`, `_subNN`; short-lived.

**Software container images** (OCI name, registered in AMI):
```
repositoryUser/repositoryName:cacheName.AMItag-counter
atlas/athsimulation:23.0.19.sw20-0          # Docker Hub
atlas/athena/athsimulation:23.0.19.sw20-0   # CERN GitLab registry
```
`cacheName` is the ATLAS release number; the AMI tag is a `sw` tag describing the software stack (arch, platform, compiler, owner, payload, prodstep, geometry, conditions tag, release, DBRelease, ...); `counter` increments on rebuilds. Covers central release, analysis release and centrally produced user images, not ad-hoc user images.

## Single-tag vs double-tag containers

Each merge step appends a tag, so names grow long:

```
mc16_13TeV.364157.<physicsShort>.merge.AOD.e5340_e5984_s3126_s3136_r10201_r10210   # double-tag
mc16_13TeV.364157.<physicsShort>.recon.AOD.e5340_s3126_r10201                      # single-tag container
```

The single-tag container drops merge tags and replaces `merge` with the last real step. Files inside keep the full double-tag dataset name. For resimulation (new `s` tag applied to existing HITS), the single-tag container also drops the original simulation tag: `…simul.HITS.e1234_s4321`.

## Decoding a name: procedure

1. Split off `scope:` if present. Split the name on `.`.
2. Field 1 = project. `user.`/`group.` → user/group dataset (free form); `cond*` → conditions; `ddo` → DB release; `sit` → software release.
3. Six fields with a numeric field 2:
   - `mc*` / `valid*` project → MC: DSID, physicsShort, prodStep, dataType, versionTag.
   - `data*` project → primary data: runNumber, streamName, prodStep, dataType, versionTag.
4. Field 2 starting with `period` and field 4 `PhysCont` → physics container; parse contVersion.
5. Split the versionTag on `_`; map each tag letter to its step (table above). Mark likely merge tags: `t`, `m`, and a tag repeating the previous tag's letter (e.g. `e5340_e5984`, `s3126_s3136`). This is a heuristic: resimulation also repeats `s`, so confirm in AMI. A trailing `tid…` means a task dataset, not a container.
6. Report what the tags imply (e.g. `e…_s…_r…_p…` = generated, full-sim, reconstructed, derived) and say that release, configuration and conditions for each tag must be looked up in AMI (web UI or pyAMI).

Regex for official MC/data names (sanity check only, AMI is the real check):

```python
import re
OFFICIAL = re.compile(
    r"^(?P<project>[A-Za-z]+\d{2}(?:_[A-Za-z0-9]+)?)\."
    r"(?P<id>\d{6,10}|period[A-Za-z0-9]+)\."
    r"(?P<desc>[A-Za-z0-9][A-Za-z0-9_-]*[A-Za-z0-9])\."
    r"(?P<prodstep>[A-Za-z]+)\."
    r"(?P<datatype>[A-Z]+(?:_[A-Z0-9]+)?)"
    r"(?:\.(?P<version>[a-z0-9_]+))?$"
)
```

## Validating or constructing a name

Check, in order: allowed characters; no leading/trailing `_` in any field; `.` only as separator; field count matches the template; project format and ≤ 15; dataType `FORMAT[_GROUP]` upper case and ≤ 15; prodStep from the approved list; AMI tags `[a-z][1-9]\d*` in processing order; zero-filled run number or DSID; total ≤ 255 (official container ≤ 150). Then state which values still need confirming in AMI (project, dataType, prodStep, AMI tags). AMI itself checks only three things on registration: six fields, project registered, dataType registered. ProdSys checks only total length.

For user datasets, prefer keeping the input's project, DSID/run and tags inside `otherFields` so provenance stays readable, e.g. `user.jdoe.<DSID>.<short-desc>.<dataType>.<tags>.<myTag>_v1`, and stay under 255 characters (Rucio rejects longer names; grid tools often append suffixes, so leave margin).

## References

- ATLAS Dataset Nomenclature, ATL-COM-GEN-2007-003 (internal, CDS record 1070318).
- AMI reference tables: projects `https://atlas-ami.cern.ch/?subapp=projectAdd`, dataTypes `https://atlas-ami.cern.ch/?subapp=dataTypeAdd`.
- TWiki DatasetDataType: `https://twiki.cern.ch/twiki/bin/view/Atlas/DatasetDataType`.
- Changes to the convention go through the ATLAS Offline Activity Coordination Board (OAB).
