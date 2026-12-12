# nvd-json-data-feeds

[![monitor-release](https://github.com/fkie-cad/nvd-json-data-feeds/actions/workflows/monitor_release.yml/badge.svg)](https://github.com/fkie-cad/nvd-json-data-feeds/actions/workflows/monitor_release.yml)
[![monitor-sync](https://github.com/fkie-cad/nvd-json-data-feeds/actions/workflows/monitor_sync.yml/badge.svg)](https://github.com/fkie-cad/nvd-json-data-feeds/actions/workflows/monitor_sync.yml)
[![validate-schema](https://github.com/fkie-cad/nvd-json-data-feeds/actions/workflows/validate_schema.yml/badge.svg)](https://github.com/fkie-cad/nvd-json-data-feeds/actions/workflows/validate_schema.yml)

Community reconstruction of the deprecated JSON NVD Data Feeds.
[Releases](https://github.com/fkie-cad/nvd-json-data-feeds/releases/latest) each day at 00:00 AM UTC.
Repository synchronizes with the NVD every 2 hours.

## Repository at a Glance

### Last Repository Update

```plain
2026-12-12T11:00:23.106022+00:00
```

### Most recent CVE Modification Timestamp synchronized with NVD

```plain
2026-12-12T10:19:08.297000+00:00
```

### Last Data Feed Release

Download and Changelog: [Click](https://github.com/fkie-cad/nvd-json-data-feeds/releases/latest)

```plain
2026-12-12T01:00:15.082904+00:00
```

### Total Number of included CVEs

```plain
445521
```

### CVEs added in the last Commit

Recently added CVEs: `34`

- [CVE-2026-148655](CVE-2026/CVE-2026-1486xx/CVE-2026-148655.json) (`2026-12-12T10:19:03.263`)
- [CVE-2026-148658](CVE-2026/CVE-2026-1486xx/CVE-2026-148658.json) (`2026-12-12T10:19:03.440`)
- [CVE-2026-148661](CVE-2026/CVE-2026-1486xx/CVE-2026-148661.json) (`2026-12-12T10:19:03.623`)
- [CVE-2026-148750](CVE-2026/CVE-2026-1487xx/CVE-2026-148750.json) (`2026-12-12T10:19:03.790`)
- [CVE-2026-148816](CVE-2026/CVE-2026-1488xx/CVE-2026-148816.json) (`2026-12-12T10:19:03.970`)
- [CVE-2026-149777](CVE-2026/CVE-2026-1497xx/CVE-2026-149777.json) (`2026-12-12T10:19:04.150`)
- [CVE-2026-150288](CVE-2026/CVE-2026-1502xx/CVE-2026-150288.json) (`2026-12-12T10:19:04.347`)
- [CVE-2026-150415](CVE-2026/CVE-2026-1504xx/CVE-2026-150415.json) (`2026-12-12T10:19:04.623`)
- [CVE-2026-150553](CVE-2026/CVE-2026-1505xx/CVE-2026-150553.json) (`2026-12-12T10:19:04.817`)
- [CVE-2026-150555](CVE-2026/CVE-2026-1505xx/CVE-2026-150555.json) (`2026-12-12T10:19:04.997`)
- [CVE-2026-150556](CVE-2026/CVE-2026-1505xx/CVE-2026-150556.json) (`2026-12-12T10:19:05.173`)
- [CVE-2026-150561](CVE-2026/CVE-2026-1505xx/CVE-2026-150561.json) (`2026-12-12T10:19:05.360`)
- [CVE-2026-150568](CVE-2026/CVE-2026-1505xx/CVE-2026-150568.json) (`2026-12-12T10:19:05.540`)
- [CVE-2026-150569](CVE-2026/CVE-2026-1505xx/CVE-2026-150569.json) (`2026-12-12T10:19:05.720`)
- [CVE-2026-150570](CVE-2026/CVE-2026-1505xx/CVE-2026-150570.json) (`2026-12-12T10:19:05.947`)
- [CVE-2026-150600](CVE-2026/CVE-2026-1506xx/CVE-2026-150600.json) (`2026-12-12T10:19:06.130`)
- [CVE-2026-150601](CVE-2026/CVE-2026-1506xx/CVE-2026-150601.json) (`2026-12-12T10:19:06.383`)
- [CVE-2026-150602](CVE-2026/CVE-2026-1506xx/CVE-2026-150602.json) (`2026-12-12T10:19:06.563`)
- [CVE-2026-150603](CVE-2026/CVE-2026-1506xx/CVE-2026-150603.json) (`2026-12-12T10:19:06.777`)
- [CVE-2026-150604](CVE-2026/CVE-2026-1506xx/CVE-2026-150604.json) (`2026-12-12T10:19:06.993`)
- [CVE-2026-150605](CVE-2026/CVE-2026-1506xx/CVE-2026-150605.json) (`2026-12-12T10:19:07.197`)
- [CVE-2026-150606](CVE-2026/CVE-2026-1506xx/CVE-2026-150606.json) (`2026-12-12T10:19:07.400`)
- [CVE-2026-150607](CVE-2026/CVE-2026-1506xx/CVE-2026-150607.json) (`2026-12-12T10:19:07.597`)
- [CVE-2026-150608](CVE-2026/CVE-2026-1506xx/CVE-2026-150608.json) (`2026-12-12T10:19:07.790`)
- [CVE-2026-92614](CVE-2026/CVE-2026-926xx/CVE-2026-92614.json) (`2026-12-12T10:19:08.010`)


### CVEs modified in the last Commit

Recently modified CVEs: `2`

- [CVE-2026-120972](CVE-2026/CVE-2026-1209xx/CVE-2026-120972.json) (`2026-12-12T10:19:01.653`)
- [CVE-2026-96516](CVE-2026/CVE-2026-965xx/CVE-2026-96516.json) (`2026-12-12T10:19:08.297`)


## Download and Usage

There are several ways you can work with the data in this repository:

### 1) Release Data Feed Packages

The most straightforward approach is to obtain the latest Data Feed release packages [here](https://github.com/fkie-cad/nvd-json-data-feeds/releases/latest).

Each day at 00:00 AM UTC we package and upload JSON files that aim to reconstruct the legacy NVD CVE Data Feeds.
Those are aggregated by the `year` part of the CVE identifier:

```
# CVE-<YEAR>.json
CVE-1999.json
CVE-2001.json
CVE-2002.json
CVE-2003.json
[...]
CVE-2023.json
CVE-2024.json
```

We also upload the well-known `Recent` and `Modified` feeds.
Furthermore, we provide the `All` feed, which contains a recent snapshot of all NVD records.
Once your local copy is synchronized and the last synchronization is no older than 8 days, you can rely on these to stay up to date:

```plain
CVE-Recent.json   # CVEs that were added in the previous eight days
CVE-Modified.json # CVEs that were modified or added in the previous eight days
```

Note that all feeds are distributed in `xz`-compressed format to save storage and bandwidth.
For decompression execute:

```sh
xz -d -k <feed>.json.xz
```

#### Automation using Release Data Feed Packages

You can fetch the latest releases for each package with the following static link layout:

```sh
https://github.com/fkie-cad/nvd-json-data-feeds/releases/latest/download/CVE-<YEAR>.json.xz
```

Example:

```sh
wget https://github.com/fkie-cad/nvd-json-data-feeds/releases/latest/download/CVE-2024.json.xz
xz -d -k CVE-2024.json.xz
```

### 2) Clone the Repository (with Git History)

As you can see by browsing this repository, there is a slight difference between the release packages format and the repository folder structure.
This is because we want to maintain explorability of the dataset.

Each CVE gets its own JSON file, e.g., `CVE-1999-0001.json`.
Here, each file is put into a folder layout that first sorts by CVE `year` identifier part and then by `number` part.
We mask (`xx`) the last two digits to create easily navigable folders that hold a maximum of 100 CVE JSON files:

```plain
.
├── CVE-1999
│   ├── CVE-1999-00xx
│   │   ├── CVE-1999-0001.json
│   │   ├── CVE-1999-0002.json
│   │   └── [...]
│   ├── CVE-1999-01xx
│   │   ├── CVE-1999-0101.json
│   │   └── [...]
│   └── [...]
├── CVE-2000
│   ├── CVE-2000-00xx
│   ├── CVE-2000-01xx
│   └── [...]
└── [...]
```

A byproduct of managing and continuously updating this dataset via Git is that we can track changes over time through the Git history.

If you are interested in having the NVD data as organized above, including the historical data of changes, just clone this repository (large!):

```sh
git clone https://github.com/fkie-cad/nvd-json-data-feeds.git
```

#### (Optional) Meta Files

Similar to the old official feeds, we provide meta files with each release. They can be fetched for each feed via:

```sh
https://github.com/fkie-cad/nvd-json-data-feeds/releases/latest/download/CVE-<YEAR>.meta
```

The structure is as follows:

```plain
lastModifiedDate:1970-01-01T00:00:00.000+00:00                          # ISO 8601 timestamp of last CVE modification
size:1000                                                               # size of uncompressed feed (bytes)
xzSize:100                                                              # size of lzma-compressed feed (bytes)
sha256:e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 # sha256 hexdigest of uncompressed feed
```

### 3) Clone the Repository (without Git History)

Don't need the history? Then create a shallow copy:

```sh
git clone --depth 1 -b main https://github.com/fkie-cad/nvd-json-data-feeds.git
```


## Update Timetable

* NVD Synchronization: `Bi-Hourly`, starting with `00:00:00Z`
* Release Packages: `Daily`, at `00:00:00Z`
* NVD Rebuilds: `Weekly`, at `Sun, 02:30:00Z`


## Motivation

On 2023-12-15, the NIST deprecated all [JSON-based NVD Data Feeds](https://nvd.nist.gov/vuln/data-feeds#divRetirementBanner-1).
The new [NVD CVE API 2.0](https://nvd.nist.gov/developers/vulnerabilities) is, without a doubt, a great way to obtain CVE information.
However, we from [Fraunhofer FKIE - Cyber Analysis and Defense](https://www.fkie.fraunhofer.de/en/departments/cad.html) believe that the API does not cover a variety of use cases.

The legacy NVD Data Feeds provided a convenient way to quickly obtain a complete, file-based offline database snapshot; just download the `CVE-<YEAR>.tar.gz`, decompress it, and use it as you please, e.g.:

- Put the JSON feed into a document-based database and quickly leverage upon that data in your software project, ...
- Parse and analyze it using your favorite programming language, ...
- Put it on a USB stick and transfer it to a system without internet access, or ...
- Query the file using `jq`!

Unfortunately, the new NVD API 2.0 adds complexity to this process.
We want to preserve ease of use by reconstructing these data sources.

## Bot Source Code

The source code running this repo is available here: [`nvd_json_bot`](https://github.com/fkie-cad/nvd_json_bot).

## Non-Endorsement Clause

This project uses and redistributes data from the NVD API but is not endorsed or certified by the NVD.