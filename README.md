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
2026-12-03T09:00:27.624982+00:00
```

### Most recent CVE Modification Timestamp synchronized with NVD

```plain
2026-12-03T08:17:42.810000+00:00
```

### Last Data Feed Release

Download and Changelog: [Click](https://github.com/fkie-cad/nvd-json-data-feeds/releases/latest)

```plain
2026-12-03T01:00:15.051040+00:00
```

### Total Number of included CVEs

```plain
437143
```

### CVEs added in the last Commit

Recently added CVEs: `81`

- [CVE-2026-59325](CVE-2026/CVE-2026-593xx/CVE-2026-59325.json) (`2026-12-03T08:17:39.867`)
- [CVE-2026-59384](CVE-2026/CVE-2026-593xx/CVE-2026-59384.json) (`2026-12-03T08:17:39.990`)
- [CVE-2026-60047](CVE-2026/CVE-2026-600xx/CVE-2026-60047.json) (`2026-12-03T08:17:40.127`)
- [CVE-2026-60048](CVE-2026/CVE-2026-600xx/CVE-2026-60048.json) (`2026-12-03T08:17:40.277`)
- [CVE-2026-60049](CVE-2026/CVE-2026-600xx/CVE-2026-60049.json) (`2026-12-03T08:17:40.410`)
- [CVE-2026-60050](CVE-2026/CVE-2026-600xx/CVE-2026-60050.json) (`2026-12-03T08:17:40.543`)
- [CVE-2026-60051](CVE-2026/CVE-2026-600xx/CVE-2026-60051.json) (`2026-12-03T08:17:40.670`)
- [CVE-2026-60052](CVE-2026/CVE-2026-600xx/CVE-2026-60052.json) (`2026-12-03T08:17:40.810`)
- [CVE-2026-85519](CVE-2026/CVE-2026-855xx/CVE-2026-85519.json) (`2026-12-03T08:17:40.950`)
- [CVE-2026-86548](CVE-2026/CVE-2026-865xx/CVE-2026-86548.json) (`2026-12-03T08:17:41.080`)
- [CVE-2026-87725](CVE-2026/CVE-2026-877xx/CVE-2026-87725.json) (`2026-12-03T08:17:41.197`)
- [CVE-2026-88253](CVE-2026/CVE-2026-882xx/CVE-2026-88253.json) (`2026-12-03T08:17:41.320`)
- [CVE-2026-88254](CVE-2026/CVE-2026-882xx/CVE-2026-88254.json) (`2026-12-03T08:17:41.437`)
- [CVE-2026-88766](CVE-2026/CVE-2026-887xx/CVE-2026-88766.json) (`2026-12-03T08:17:41.550`)
- [CVE-2026-88767](CVE-2026/CVE-2026-887xx/CVE-2026-88767.json) (`2026-12-03T08:17:41.670`)
- [CVE-2026-88768](CVE-2026/CVE-2026-887xx/CVE-2026-88768.json) (`2026-12-03T08:17:41.780`)
- [CVE-2026-89149](CVE-2026/CVE-2026-891xx/CVE-2026-89149.json) (`2026-12-03T08:17:41.890`)
- [CVE-2026-89181](CVE-2026/CVE-2026-891xx/CVE-2026-89181.json) (`2026-12-03T08:17:42.003`)
- [CVE-2026-89233](CVE-2026/CVE-2026-892xx/CVE-2026-89233.json) (`2026-12-03T08:17:42.120`)
- [CVE-2026-90883](CVE-2026/CVE-2026-908xx/CVE-2026-90883.json) (`2026-12-03T08:17:42.240`)
- [CVE-2026-91823](CVE-2026/CVE-2026-918xx/CVE-2026-91823.json) (`2026-12-03T08:17:42.357`)
- [CVE-2026-92350](CVE-2026/CVE-2026-923xx/CVE-2026-92350.json) (`2026-12-03T08:17:42.470`)
- [CVE-2026-92351](CVE-2026/CVE-2026-923xx/CVE-2026-92351.json) (`2026-12-03T08:17:42.590`)
- [CVE-2026-92352](CVE-2026/CVE-2026-923xx/CVE-2026-92352.json) (`2026-12-03T08:17:42.700`)
- [CVE-2026-92353](CVE-2026/CVE-2026-923xx/CVE-2026-92353.json) (`2026-12-03T08:17:42.810`)


### CVEs modified in the last Commit

Recently modified CVEs: `1`

- [CVE-2026-18743](CVE-2026/CVE-2026-187xx/CVE-2026-18743.json) (`2026-12-03T08:17:37.240`)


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