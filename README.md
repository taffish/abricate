# ABRicate

ABRicate 2.12.0 matches assembled nucleotide sequences against reference gene databases and writes tabular, BED, GFF3, JSON, or FASTA results.

> If you use TAFFISH in your research, please [cite the TAFFISH paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `abricate` · `2.12.0-r1` · [Upstream](https://github.com/tseemann/abricate) · [TAFFISH Hub](https://taffish.github.io/en/browse/)

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

ABRicate 2.12.0 is a Perl command-line tool that screens assembled nucleotide contigs against nucleotide or protein reference databases using BLAST+ 2.16.0. The `abricate` entry point provides database listing and setup, matching, report summaries, seven output formats, ad hoc `--db-fasta` searches, translated search with `--translated`, and optional `--scores`. The `abricate-get_db` helper downloads selected databases when you explicitly request it.

The image also ships `blastn`, `blastx`, `makeblastdb`, `blastdbcmd`, `any2fasta` 0.8.1, and Perl dependencies. A fixed snapshot of 25 databases is included with prebuilt BLAST indices, translated indices, and each database's `metadata.json` notice: `ncbi`, `card`, `resfinder`, `argannot`, `megares`, `ecoh`, `plasmidfinder`, `vfdb`, `ecoli_vf`, `victors`, `bacmet2`, `upec_expec_vf`, `virulencefinder`, `cryptogenotyper`, `serotypefinder`, `disinfinder`, `fimtyper`, `ncbi_stress`, `ncbi_virulence`, `resfinderfg`, `mgedb`, `tadb`, `clever`, `bagel4`, and `isescan`. Twenty use nucleotide searches (blastn); five protein databases (`victors`, `bacmet2`, `clever`, `bagel4`, `isescan`) use translated blastx searches. The wrapper does not read raw FASTQ reads or call point mutations.

## Installation

This release is prepared for indexing on TAFFISH Hub. Once indexed, install it after updating TAFFISH. New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`. Docker, Podman, and Apptainer are supported on `linux/amd64`; Docker and Podman are supported on `linux/arm64`.

```sh
taf update
taf install abricate 2.12.0-r1
```

The first run uses the prebuilt bundled database indices and does not download data. No database update runs automatically.

## Data and Databases

The image contains the database snapshot bundled in upstream ABRicate 2.12.0. Each database directory contains `sequences` and a `metadata.json` file with its full name, version, source URL, citation, license, and date. ABRicate prints these fields and a citation reminder to stderr; `--quiet` suppresses both progress and metadata output.

| `--db` | Database | Type | Version in metadata | Recorded license terms |
| --- | --- | --- | --- | --- |
| `ncbi` | NCBI AMRFinderPlus Reference Gene Catalog | `nucl` | `2026-11-02` | Public Domain (United States Government Work) |
| `card` | Comprehensive Antibiotic Resistance Database | `nucl` | `4.0.2` | Free for academic, government, and non-profit use; commercial licence required (McMaster University) |
| `resfinder` | ResFinder Database | `nucl` | `2.7.0 (eb6c21a)` | Apache-2.0 |
| `argannot` | ARG-ANNOT (Antibiotic Resistance Gene-ANNOTation) | `nucl` | `V6 (July 2019)` | Free for academic and research use |
| `megares` | MEGARes | `nucl` | `3.00` | GPL-3.0 |
| `ecoh` | EcOH (E. coli O and H Antigen Database) | `nucl` | `70a6c54 (2019-02-26)` | BSD-3-Clause |
| `plasmidfinder` | PlasmidFinder Database | `nucl` | `2.2.0 (07648fd)` | Apache-2.0 |
| `vfdb` | Virulence Factor Database (VFDB) | `nucl` | `setB` | Free for academic and non-profit research use |
| `ecoli_vf` | E. coli Virulence Factors (PHAC-NML) | `nucl` | `d3b3b2f (2017-08-11)` | Apache-2.0 |
| `victors` | VICTORS Virulence Factors Database | `prot` | `2026-12-29` | CC BY 4.0 |
| `bacmet2` | BacMet2 (Antibacterial Biocide and Metal Resistance Genes Database) | `prot` | `2.0` | CC BY 3.0 |
| `upec_expec_vf` | UPEC/ExPEC Virulence Factor Database | `nucl` | `5746beb (2026-03-31)` | MIT |
| `virulencefinder` | VirulenceFinder Database | `nucl` | `2.1.0 (065b8d1)` | Apache-2.0 |
| `cryptogenotyper` | CryptoGenotyper Reference Database | `nucl` | `78f3b21 (2025-08-30)` | Open source (Public Health Agency of Canada) |
| `serotypefinder` | SerotypeFinder Database | `nucl` | `1.1.0 (d9be114)` | Apache-2.0 |
| `disinfinder` | DisinFinder Database | `nucl` | `2.0.1 (09fc831)` | Apache-2.0 |
| `fimtyper` | FimTyper Database | `nucl` | `1dd6cdd` | Apache-2.0 |
| `ncbi_stress` | NCBI AMRFinderPlus Stress Response Genes | `nucl` | `2026-11-02` | Public Domain (United States Government Work) |
| `ncbi_virulence` | NCBI AMRFinderPlus Virulence Genes | `nucl` | `2026-11-02` | Public Domain (United States Government Work) |
| `resfinderfg` | ResFinderFG Database | `nucl` | `2.0 (7fabc3f)` | Open source (https://github.com/RemiGSC/ResFinder_FG_Construction) |
| `mgedb` | MobileElementFinder Database (MGEdb) | `nucl` | `1.1.1 (b35177f)` | AGPL-3.0 |
| `tadb` | Toxin-Antitoxin Database (TADB 2.0) | `nucl` | `2.0 (20171013)` | Free for academic and research use |
| `clever` | CLEVER Antibiotic Resistance Gene Database | `prot` | `2.0 (2026-07-26)` | Open source (https://github.com/bengtssonpalme/CLEVER) |
| `bagel4` | BAGEL4 Bacteriocin Database | `prot` | `1.2 (85c0552)` | Open source (https://github.com/annejong/BAGEL4) |
| `isescan` | ISEScan Transposase Database | `prot` | `62c3af5 (2020-04-09)` | Apache-2.0 |

The default database is `ncbi`. List the installed databases and their sequence counts with:

```sh
taf-abricate abricate --list
```

### Custom and updated databases

`abricate-get_db` downloads or refreshes one selected database into a user-owned parent directory. It requires network access and is not run automatically. Review the selected database's terms before downloading or redistributing it.

```sh
mkdir -p work/abricate-db
taf-abricate abricate-get_db --db ncbi --dbdir "$PWD/work/abricate-db" --force
taf-abricate -- --datadir "$PWD/work/abricate-db" --db ncbi contigs.fa > ncbi.tsv
```

For recurring use, choose a personal database path such as `$HOME/.local/share/taffish/databases/abricate` or a site-wide path such as `/srv/taffish/databases/abricate`. A site administrator can run `abricate-get_db` once into that directory, make the completed database read-only for ordinary users, and let users reuse it read-only through `--datadir` without downloading again. Mount that host directory read-only when the container needs access, for example with `-v /srv/taffish/databases/abricate:/abricate-db:ro` in the backend run arguments and `--datadir /abricate-db`.

For a custom database, create one subdirectory per database under a parent directory and put the FASTA records in a file named `sequences`:

```text
my-db-root/
  tinyamr/
    sequences
    metadata.json   # optional; used for stderr notices
```

Run `--setupdb --datadir my-db-root` to build the BLAST indices and translated indices, then select it with `--db tinyamr`. A database outside the current working tree must be visible inside the container; mount it explicitly with the backend run-args variable if needed (`TAFFISH_DOCKER_RUN_ARGS`, `TAFFISH_PODMAN_RUN_ARGS`, or `TAFFISH_APPTAINER_RUN_ARGS`).

For a one-off ad hoc database without installing it under `--datadir`, pass `--db-fasta genes.fa`. ABRicate detects nucleotide versus protein FASTA, indexes it in a temporary directory, and removes the temporary files after the run. `--db-fasta` cannot be combined with `--db`.

## Quick Start

Prepare an assembled nucleotide FASTA file (for example `contigs.fa`) in a writable working directory and run the default `ncbi` database:

```sh
taf-abricate-v2.12.0-r1 abricate --db ncbi --outfmt tsv contigs.fa > abricate.tsv
```

Read the tab-separated report starting with `#FILE`, `SEQUENCE`, `START`, `END`, `STRAND`, and `GENE`. Database metadata and progress messages are printed to stderr; add `--quiet` to suppress them. An empty report with only the header row means no hits passed the default identity and coverage thresholds.

## Usage

### Match contigs with a bundled database

```sh
taf-abricate-v2.12.0-r1 abricate --db card --minid 90 --mincov 80 contigs.fa > card.tsv
taf-abricate-v2.12.0-r1 abricate --db vfdb contigs.fa > vfdb.tsv
```

Use `--threads N` to set the BLAST thread count. Accepted inputs are nucleotide FASTA, GenBank, or EMBL files, optionally compressed with gzip or bzip2. Multiple positional files can be supplied; `--fofn FILE` reads filenames from a text file and ignores positional files.

### Output formats and scores

`--outfmt` selects one of `tsv` (default), `csv`, `bed`, `gff`, `gffseq`, `json`, or `fasta`. `--csv` is equivalent to `--outfmt csv`. `--noheader` suppresses the TSV/CSV header or the initial `##gff-version 3` line. `--nopath` writes only the basename in the `FILE` column. `--scores` appends `EVALUE` and `BITSCORE` to TSV/CSV output, adds attributes to GFF/GFF3, and adds fields to JSON objects.

```sh
taf-abricate-v2.12.0-r1 abricate --outfmt json contigs.fa > abricate.json
taf-abricate-v2.12.0-r1 abricate --outfmt gffseq contigs.fa > abricate.gff3
taf-abricate-v2.12.0-r1 abricate --outfmt fasta contigs.fa > hits.fa
taf-abricate-v2.12.0-r1 abricate --scores --outfmt tsv contigs.fa > scores.tsv
```

`gffseq` writes `##sequence-region` lines for each input sequence, GFF3 `region` features, and a `##FASTA` block containing the input sequences. `fasta` writes the matched query nucleotide sequences with strand-aware headers.

### Summarize reports

`--summary` reads one or more ABRicate reports (TSV or CSV; the delimiter is detected) and writes a presence/absence matrix. By default present cells contain `%COVERAGE`; `--identity` uses `%IDENTITY`, and `--count` writes hit counts instead. With `--fofn samples.txt` and one or more reports, samples with zero hits are retained. `--minid` and `--mincov` in summary mode filter existing report rows only; they cannot recover rows absent from the input reports. Summary mode accepts only `--outfmt tsv` or `--outfmt csv`.

```sh
taf-abricate-v2.12.0-r1 abricate --summary report1.tsv report2.tsv > summary.tsv
taf-abricate-v2.12.0-r1 abricate --summary --count report.tsv > counts.tsv
taf-abricate-v2.12.0-r1 abricate --summary --fofn samples.txt all.tsv > summary.tsv
```

### Custom FASTA and translated search

`--db-fasta FILE` searches a temporary database made from any nucleotide or protein FASTA file. `--translated` translates the query and searches the protein index (`.aa`) generated for a nucleotide database by `--setupdb`. For bundled databases these indices are already present. For a custom database, run `--setupdb --datadir DIR` first; a protein database already uses `blastx`.

```sh
taf-abricate-v2.12.0-r1 abricate --db-fasta genes.fa contigs.fa > custom.tsv
taf-abricate-v2.12.0-r1 abricate --translated --db ncbi contigs.fa > translated.tsv
```

Both `--db` and `--db-fasta` cannot be provided together.

### Database maintenance and helper commands

```sh
taf-abricate-v2.12.0-r1 abricate --list
taf-abricate-v2.12.0-r1 abricate --setupdb --datadir "$PWD/my-db-root"
taf-abricate-v2.12.0-r1 abricate-get_db --help
taf-abricate-v2.12.0-r1 blastn -version
taf-abricate-v2.12.0-r1 makeblastdb -help
taf-abricate-v2.12.0-r1 any2fasta -h
```

Use explicit command names for helper programs (`abricate`, `abricate-get_db`, `blastn`, `blastx`, `makeblastdb`, `blastdbcmd`, `any2fasta`) without a separator, for example `taf-abricate-v2.12.0-r1 abricate --list`. A leading `--` ends wrapper option parsing and forwards subsequent arguments to the default `abricate` command: `taf-abricate-v2.12.0-r1 -- --help` and `taf-abricate-v2.12.0-r1 -- --version` query the native program, while `taf-abricate-v2.12.0-r1 --help` and `taf-abricate-v2.12.0-r1 --version` query the TAFFISH wrapper. The explicit form `taf-abricate-v2.12.0-r1 abricate --help` also queries native help.

See the [TAFFISH Hub entry](https://taffish.github.io/en/browse/) for structured parameters and previews once this release is indexed.

## Inputs and Outputs

| Item | Format or path | Notes |
| --- | --- | --- |
| Input sequences | FASTA, GenBank, or EMBL; optional `.gz` or `.bz2` | Nucleotide records converted by `any2fasta`; raw FASTQ is not accepted. |
| `--fofn FILE` | Plain text, one filename per line | Replaces positional files, or supplies the zero-hit sample list with `--summary`. |
| `--datadir DIR` | Directory containing database subdirectories | Each database is `DIR/<name>/sequences` plus optional `metadata.json`. |
| `--db-fasta FILE` | Nucleotide or protein FASTA | Temporary BLAST database; cannot be combined with `--db`. |
| Standard output | TSV/CSV/BED/GFF/GFF3/JSON/FASTA or summary table | Default report columns: `#FILE`, `SEQUENCE`, `START`, `END`, `STRAND`, `GENE`, `COVERAGE`, `COVERAGE_MAP`, `GAPS`, `%COVERAGE`, `%IDENTITY`, `DATABASE`, `ACCESSION`, `PRODUCT`, `RESISTANCE`. |
| Standard error | Progress, metadata, citation reminder, warnings, errors | Suppress routine progress and metadata with `--quiet`; errors use an `ERROR:` prefix and exit status 1. |

Exit status is 0 on success and non-zero for invalid options, unreadable inputs, missing indices, unsupported `--outfmt`, missing required arguments, or a failing BLAST subprocess. ABRicate writes reports to stdout unless a helper writes its own files; reports redirect cleanly to a file. When `--summary` processes duplicate report filenames it skips the duplicate with a warning. `--nopath` merges distinct source paths that share a basename in summary mode.

## Technical Details

Release: `2.12.0-r1` · Upstream tag: [`v2.12.0`](https://github.com/tseemann/abricate/tree/v2.12.0) · Package: `abricate` · Command: `taf-abricate` · Image: `ghcr.io/taffish/abricate:2.12.0-r1`.

<details>
<summary>Package identity and provenance</summary>

- Upstream repository: <https://github.com/tseemann/abricate>
- Upstream tag: `v2.12.0`; commit `9e8475c97b091ef6b0ebc6c76a94095c77c5df28`
- Upstream tag archive: `https://codeload.github.com/tseemann/abricate/tar.gz/refs/tags/v2.12.0`; SHA-256 `c9018fef6d4d81e24e73d5f6d514ea05710a7a0f0128a854a107071397d75f12`
- Upstream `abricate` version: `2.12.0`; `abricate-get_db` and bundled databases come from the same tag archive
- Runtime dependencies: BLAST+ `2.16.0` (bioconda), any2fasta `0.8.1` (bioconda), Perl `5.32.1` (conda-forge), BioPerl core, Path::Tiny, List::MoreUtils, JSON, LWP::Protocol::https
- Base image: `mambaorg/micromamba:1.5.10-bookworm-slim` (index digest `sha256:e3797091302382ea841498bc93a7b0a50f7c1448333d5e946d2d1608d0c5f43d`)
- Declared platforms: `linux/amd64`, `linux/arm64`
- The upstream 2.12.0 tag has no GitHub Release at packaging time; Bioconda `abricate 2.12.0` was published on 2026-12-31, but this package builds from the verified upstream tag archive with the pinned dependencies above. See `release.md` in the source repository for the local release record.

</details>

<details>
<summary>Bundled programs and wrapper behavior</summary>

The wrapper uses command mode (`command_mode = true`). The default program is `abricate`; explicit program names in the image (`abricate`, `abricate-get_db`, `blastn`, `blastx`, `makeblastdb`, `blastdbcmd`, `any2fasta`, and standard shell tools) are available as `taf-abricate <program> ...`. A leading `--` forwards all following arguments to the default `abricate` command. The wrapper itself provides `--help`, `--version`, and `--compile` for the TAFFISH launcher.

`abricate-get_db` requires network access and is run only when selected explicitly. The bundled database indices, including translated `.aa` indices for nucleotide databases, are created during image build with `abricate --setupdb`; no database download occurs during image build. Database `metadata.json` files are copied verbatim from upstream and retain their recorded source terms.

</details>

<details>
<summary>Backend and test scope</summary>

The package declares native `linux/amd64` and `linux/arm64` images. The native `linux/arm64` image (Docker image ID `sha256:64672642cd686c87cba368e40516cfe7826883d551f60051312793f869b5f2fd`, 1,495,334,834 B inspect size) was built and verified on Docker and Podman with isolated synthetic fixtures: 132 runtime records (71 wrapper records covering all 55 interface tasks, negatives, host branches, and selected provider/protein-database probes; 61 direct-container native comparisons) passed on Docker, 19 wrapper commands passed on Podman with an actual writable host bind, read-only root with non-root UID 65532 passed on both engines, and all seven offline Index smoke checks passed in fresh containers on both engines. Native `linux/amd64` was built and verified separately on the xjp runner (image ID `sha256:817b7f1d58c34e86d38a8ca921e8d0a932a9e48d3220d491c2ea1a67bbdccd12`, 1,440,581,679 B inspect size): Docker, Podman, and an Apptainer SIF built from the same OCI archive (SHA-256 `ac7b5cc1654a6d0e062538835be6114fe27726e501ea1720297e482d7fc4527b`) each passed seven offline smoke tests, read-only/non-root or contained-bind checks, and 23 wrapper commands (69 total, including the 25-database list, helper help, `--db clever` scan, and `makeblastdb` actual writable host-bind outputs). Smoke checks are offline and use a small synthetic database to verify setup, matching, metadata output, summary modes, formats, custom FASTA, translated search, compressed input, and file lists, while helper/provider probes verify selected database downloads. They do not download production databases or validate biological sensitivity or specificity.

</details>

## Troubleshooting

**No hits in the report** — confirm the input FASTA contains assembled nucleotide sequences and that `--minid`/`--mincov` are not stricter than expected. The report header alone is a valid zero-hit result.

**Metadata and progress appear on stderr** — ABRicate 2.12.0 prints database metadata and a citation reminder to stderr. Use `--quiet` to suppress routine stderr messages; redirect stdout to keep a clean report file.

**Custom database not found** — check that `--datadir` contains `<name>/sequences`, run `--setupdb --datadir <dir>` once, and select `--db <name>`. For containers, ensure the host directory is visible inside the container.

**`--translated` index missing** — run `abricate --setupdb` with the database directory once, or use a bundled database whose `.aa` index is already built. Do not combine `--db` with `--db-fasta`.

**`abricate-get_db` error wording** — upstream help and errors may display literal suffixes such as `--db=s` or `--debug!`, and a missing parent directory error mentions `--outdir`; the accepted option names are `--db`, `--dbdir`, `--debug`, `--force`, and `--help`.

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream ABRicate is licensed under `GPL-2.0-only` (upstream `LICENSE` is included in the image). The bundled database snapshots retain their own source terms as recorded in each database's `metadata.json`; notable terms include CARD (free for academic, government, and non-profit use; commercial use requires a licence from McMaster University), VFDB and ARG-ANNOT (free for academic/non-profit or academic/research use as recorded), MEGARes (GPL-3.0), mgedb (AGPL-3.0), TADB (free for academic and research use as recorded), VICTORS (CC BY 4.0), BacMet2 (CC BY 3.0), VirulenceFinder/ResFinder/PlasmidFinder/SerotypeFinder/DisinFinder/FimTyper/E. coli VF/ISEScan (Apache-2.0), EcOH (BSD-3-Clause), UPEC/ExPEC VF (MIT), NCBI AMRFinderPlus/NCBI Stress/NCBI Virulence (Public Domain), ResFinderFG/CLEVER/BAGEL4 (open source as recorded in metadata.json), and CryptoGenotyper (open source, Public Health Agency of Canada). Review the selected database's metadata and terms before use or redistribution.

Cite the ABRicate software and the selected database according to upstream guidance:

- Seemann T. ABRicate. <https://github.com/tseemann/abricate>
- Upstream citation section: <https://github.com/tseemann/abricate#citation>
- Each `db/<name>/metadata.json` in the image contains the database citation, version, URL, license, and owner notice.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
