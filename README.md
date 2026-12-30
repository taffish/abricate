# ABRicate

ABRicate summarizes database matches for assembled sequences in tabular reports.

> If you use TAFFISH in your research, please [cite the TAFFISH paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `abricate` · `1.4.0-r1` · [Upstream](https://github.com/tseemann/abricate) · [TAFFISH Hub](https://taffish.github.io/en/apps/abricate/1.4.0-r1/)

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**ABRicate 1.4.0** runs on Perl 5.32.1. The default command is `abricate`. The image also includes BLAST+ 2.16.0, `any2fasta` 0.8.1 and a fixed database snapshot.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install abricate 1.4.0-r1
```

## Data and Databases

### Bundled Databases

The image includes the database snapshot packaged with ABRicate `1.4.0` and
runs `abricate --setupdb` at image build time so the bundled databases are
ready for normal use.

List available bundled databases:

```sh
taf-abricate -- --list
```

Common choices include:

- `ncbi`
- `card`
- `resfinder`
- `argannot`
- `megares`
- `vfdb`
- `ecoli_vf`
- `plasmidfinder`
- `bacmet2`
- `victors`
- `ecoh`
- `upec_expec_vf`

The default upstream database is `ncbi`.

<details>
<summary>Updating or Customizing Databases</summary>

The bundled databases are useful for reproducible offline screening, but they
are snapshots. For a production analysis, record both the ABRicate software
version and the database name/date shown by `abricate --list`.

ABRicate provides `abricate-get_db` for user-initiated database updates. This
helper downloads from external database providers and requires network access.
It is not run automatically by this app and is not used in smoke tests.

Project-local updated database example:

```sh
mkdir -p abricate-db
taf-abricate abricate-get_db --db ncbi --dbdir "$PWD/abricate-db" --force
taf-abricate -- --datadir "$PWD/abricate-db" --db ncbi contigs.fa > ncbi.tsv
```

Persistent personal database example:

```sh
DBROOT="$HOME/.local/share/taffish/databases/abricate"
mkdir -p "$DBROOT"
cd "$DBROOT"
taf-abricate abricate-get_db --db ncbi --dbdir "$PWD" --force
```

When using a database outside the current working tree, make sure the selected
container backend can see that host path. If needed, mount it explicitly and
pass the mounted path to `--datadir`:

```sh
TAFFISH_DOCKER_RUN_ARGS="-v $HOME/.local/share/taffish/databases/abricate:/abricate-db:ro" \
  TAFFISH_CONTAINER_BACKEND=docker \
  taf-abricate -- --datadir /abricate-db --db ncbi contigs.fa > ncbi.tsv
```

Use `TAFFISH_PODMAN_RUN_ARGS` for Podman and `TAFFISH_APPTAINER_RUN_ARGS` for
Apptainer.

Custom database directories follow upstream ABRicate layout:

```text
my-db-root/
  tinyamr/
    sequences
```

The `sequences` FASTA headers should ideally use:

```text
>DB~~~ID~~~ACC~~~RESISTANCES description
```

Then build BLAST indices and run:

```sh
taf-abricate -- --setupdb --datadir "$PWD/my-db-root"
taf-abricate -- --datadir "$PWD/my-db-root" --db tinyamr contigs.fa > tinyamr.tsv
```

</details>

## Quick Start

Check the database entries visible to this installation.

```sh
taf-abricate-v1.4.0-r1 abricate --list
```

Read the status and any missing-resource notices in the terminal.

## Usage

### Basic Usage

The default upstream command is `abricate`:

```sh
taf-abricate contigs.fa > abricate.tsv
taf-abricate -- --db vfdb contigs.fa > vfdb.tsv
taf-abricate -- --db card --minid 90 --mincov 80 contigs.fa > card.tsv
taf-abricate -- --summary sample1.tsv sample2.tsv > summary.tsv
```

Because this is a command-mode TAFFISH tool, helper commands in the same image
can be called explicitly:

```sh
taf-abricate abricate --list
taf-abricate abricate-get_db --help
taf-abricate blastn -version
taf-abricate makeblastdb -version
taf-abricate any2fasta -h
```

Use `taf-abricate -- ...` when passing option-leading arguments to the default
`abricate` command. For helper executables, prefer the explicit command form
shown above.

### TAFFISH help

```sh
taf-abricate-v1.4.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/abricate/1.4.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Inputs

ABRicate screens assembled contigs, not raw reads. Inputs accepted by the
upstream `any2fasta` conversion path include FASTA, GenBank, EMBL, and common
compressed forms such as `.gz`, `.bz2`, and `.zip`. The `--fofn` option accepts
a file of input filenames.

Typical inputs:

- assembled contig FASTA from a bacterial isolate or metagenome-assembled genome
- gzipped contig FASTA
- GenBank or EMBL records that can be converted by `any2fasta`
- a file-of-filenames for batch screening

### Outputs

By default ABRicate writes a tab-separated report to stdout. Important columns
include:

- `#FILE`, `SEQUENCE`, `START`, `END`, `STRAND`
- `GENE`, `COVERAGE`, `%COVERAGE`, `%IDENTITY`
- `DATABASE`, `ACCESSION`, `PRODUCT`, `RESISTANCE`

Use `--csv` for comma-separated output and `--summary` to combine one or more
ABRicate reports into a gene presence/absence matrix.

## Technical Details

Release: [v1.4.0-r1](https://github.com/taffish/abricate/tree/v1.4.0-r1) · [Package manifest](https://github.com/taffish/abricate/blob/edf81d31bd6cb54f04e82fe0c951d5dda74fc98d/taffish.toml) · Image: `ghcr.io/taffish/abricate:1.4.0-r1`

<details>
<summary>Package overview</summary>

`taf-abricate` packages ABRicate `1.4.0`, a command-line tool for screening
assembled contigs against antimicrobial resistance, virulence, plasmid, metal
resistance, and related gene databases using BLAST.

This app provides the ABRicate runtime, its helper downloader, BLAST+, any2fasta,
the required Perl modules, and the ABRicate bundled database snapshot from the
packaged upstream release.

</details>

<details>
<summary>Package Identity</summary>

- name: `abricate`
- command: `taf-abricate`
- TAFFISH version: `1.4.0-r1`
- kind: `tool`
- container: `ghcr.io/taffish/abricate:1.4.0-r1`
- native platforms: `linux/amd64`, `linux/arm64`
- upstream: ABRicate `1.4.0`
- upstream source: <https://github.com/tseemann/abricate>
- upstream release: <https://github.com/tseemann/abricate/releases/tag/v1.4.0>
- runtime install source: `bioconda::abricate=1.4.0`
- BLAST runtime: `bioconda::blast=2.16.0`
- upstream license: `GPL-2.0-only`

BLAST is pinned to `2.16.0` because the newer Bioconda `blast=2.17.0` package
is not currently published for `linux-aarch64`; ABRicate requires BLAST+ 2.7 or
newer, so 2.16.0 keeps both native TAFFISH platforms available while satisfying
the upstream runtime requirement.

</details>

<details>
<summary>Installation notes and alternatives</summary>

```sh
taf install abricate
```

Then run:

```sh
taf-abricate --help
taf-abricate -- --help
taf-abricate -- --version
taf-abricate -- --list
```

</details>

<details>
<summary>Scope and Boundaries</summary>

This app supports the ABRicate command-line workflow:

- database listing and setup with bundled or user-provided ABRicate databases
- contig screening with BLASTN/BLASTX-backed searches
- file-of-filenames batch input
- TSV/CSV reports and `--summary` matrices
- explicit database update helper when the user requests it

This app does not:

- screen raw FASTQ reads directly
- call AMR-associated SNPs or chromosomal point mutations
- infer antimicrobial phenotype by itself
- replace AMRFinderPlus, ResFinder, CARD RGI, or a full microbial annotation flow
- automatically download or mutate production databases during normal runs

ABRicate is a DNA-sequence matching tool. Absence of an ABRicate hit is not
proof that a sample lacks antimicrobial resistance, especially for mechanisms
driven by point mutations, expression changes, incomplete assemblies, or
database coverage.

</details>

<details>
<summary>Testing</summary>

The smoke test covers:

- TAFFISH metadata parsing through `taf check`
- upstream version/help/dependency checks
- bundled database list and prebuilt BLAST indices
- ABRicate `--check`
- BLAST+, any2fasta, Perl module, gzip, bzip2, unzip, and git availability
- an offline tiny custom database built with `--setupdb`
- a real ABRicate positive screening path
- `--summary`
- gzipped input through `--fofn`, `--csv`, and `--nopath`

Smoke tests are offline and self-contained. They do not download production
databases and do not validate sensitivity or specificity on clinical datasets.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-2.0-only; bundled database snapshots retain their source database terms and citation requirements.

The TAFFISH app packaging code and documentation are licensed as Apache-2.0.
The upstream ABRicate software is GPL-2.0-only. Bundled database snapshots and
external database updates retain their source database terms and citation
requirements.

Upstream asks users to cite ABRicate itself and the database selected with
`--db`. See the upstream citation guidance:

- ABRicate: <https://github.com/tseemann/abricate>
- upstream README citation section: <https://github.com/tseemann/abricate#citation>
- Bioconda package record: <https://bioconda.github.io/recipes/abricate/README.html>

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
