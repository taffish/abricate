taf-abricate 1.4.0-r1

Purpose:
  ABRicate runtime for screening assembled contigs against antimicrobial
  resistance, virulence, plasmid, metal-resistance, and related gene databases.

Usage:
  taf-abricate -- --help
  taf-abricate -- --version
  taf-abricate contigs.fa > abricate.tsv
  taf-abricate -- --db vfdb contigs.fa > vfdb.tsv
  taf-abricate -- --summary sample1.tsv sample2.tsv > summary.tsv
  taf-abricate abricate-get_db --help

Common workflows:
  taf-abricate -- --list
  taf-abricate contigs.fa > ncbi.tsv
  taf-abricate -- --db card --minid 90 --mincov 80 contigs.fa > card.tsv
  taf-abricate -- --fofn assemblies.txt --db resfinder > resfinder.tsv

Packaged commands:
  abricate          Default ABRicate command.
  abricate-get_db   User-initiated database download/update helper.
  blastn/blastx     BLAST+ search commands used by ABRicate.
  makeblastdb        BLAST database indexing helper.
  blastdbcmd         BLAST database metadata helper.
  any2fasta          Input conversion helper.

Upstream help and version:
  taf-abricate -- --help
  taf-abricate -- --version
  taf-abricate abricate --help
  taf-abricate abricate-get_db --help
  taf-abricate blastn -version

Inputs:
  contigs.fa              Assembled contigs in FASTA or compatible format.
  contigs.fa.gz           Gzipped input accepted through any2fasta.
  GenBank/EMBL records    Converted by upstream any2fasta.
  --fofn FILE             File containing input filenames.

Key outputs:
  stdout                  Default tab-separated ABRicate report.
  --csv                   Comma-separated report.
  --summary reports.tsv   Gene presence/absence summary matrix.
  --list                  Installed database table.

Bundled databases:
  The image includes the ABRicate 1.4.0 bundled database snapshot and runs
  abricate --setupdb during image build. Normal screening does not need a
  separate database download.

  List available bundled databases:
    taf-abricate -- --list

  Common database names include:
    ncbi, card, resfinder, argannot, megares, vfdb, ecoli_vf,
    plasmidfinder, bacmet2, victors, ecoh, upec_expec_vf

Updating databases:
  abricate-get_db is available, but it downloads external databases and should
  be run only when the user intentionally wants a mutable local database.

  Project-local example:
    mkdir -p abricate-db
    taf-abricate abricate-get_db --db ncbi --dbdir "$PWD/abricate-db" --force
    taf-abricate -- --datadir "$PWD/abricate-db" --db ncbi contigs.fa > ncbi.tsv

  For databases outside the current working tree, make the host path visible to
  Docker, Podman, or Apptainer and pass the mounted path to --datadir.

Platform and resources:
  Native container builds are declared for linux/amd64 and linux/arm64.
  BLAST+ is pinned to 2.16.0 to retain linux-aarch64 support.
  Use --threads N to control ABRicate/BLAST thread count.

Boundaries:
  ABRicate screens assembled contigs, not raw FASTQ reads.
  It does not detect AMR-associated SNPs or infer phenotype by itself.
  Bundled databases are snapshots; report both software and database versions.
  Smoke tests are offline tiny-fixture checks and do not update databases.

Detailed documentation:
  https://github.com/tseemann/abricate
  https://github.com/tseemann/abricate#citation
  https://bioconda.github.io/recipes/abricate/README.html

Wrapper options:
  taf-abricate --help       Show this TAFFISH help.
  taf-abricate --version    Show TAFFISH wrapper version.
  taf-abricate --compile    Compile the TAFFISH wrapper.
  taf-abricate -- --help    Pass option-leading arguments to abricate.

License:
  TAFFISH app packaging: Apache-2.0.
  Upstream ABRicate: GPL-2.0-only.
  Bundled database snapshots retain their source terms and citation needs.
