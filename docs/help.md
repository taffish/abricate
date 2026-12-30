taf-abricate 2.2.0-r1

Purpose:
  Command-line wrapper for ABRicate 2.2.0, which matches assembled
  nucleotide sequences against bundled or user-provided reference databases
  with BLAST+. The image includes BLAST+ 2.16.0, any2fasta 0.8.1, Perl
  dependencies, and a prebuilt snapshot of 14 bundled databases.

Usage:
  taf-abricate --help
  taf-abricate --version
  taf-abricate abricate --help
  taf-abricate abricate [options] contigs.fa > abricate.tsv
  taf-abricate -- --db ncbi contigs.fa > abricate.tsv

Common workflows:
  taf-abricate abricate --list
  taf-abricate -- --db card --minid 90 --mincov 80 contigs.fa > card.tsv
  taf-abricate -- --outfmt json contigs.fa > abricate.json
  taf-abricate -- --outfmt gffseq contigs.fa > abricate.gff3
  taf-abricate -- --outfmt fasta contigs.fa > hits.fa
  taf-abricate -- --scores --outfmt tsv contigs.fa > scores.tsv
  taf-abricate -- --summary --count report.tsv > summary.tsv
  taf-abricate -- --fofn assemblies.txt --db resfinder > resfinder.tsv
  taf-abricate -- --db-fasta genes.fa contigs.fa > custom.tsv
  taf-abricate -- --translated --db ncbi contigs.fa > translated.tsv
Output formats:
  --outfmt tsv     Tab-separated (default).
  --outfmt csv     Comma-separated.
  --outfmt bed     BED6 columns.
  --outfmt gff     GFF3 region features.
  --outfmt gffseq  GFF3 with sequence-region lines and input FASTA.
  --outfmt json    JSON array with one object per hit.
  --outfmt fasta   Matched query nucleotide sequences.
  --scores         Append EVALUE and BITSCORE columns or fields.
Summary mode:
  --summary combines one or more ABRicate reports (TSV or CSV input).
  --identity uses %IDENTITY instead of %COVERAGE.
  --count outputs hit counts (0, 1, 2, ...).
  --fofn with --summary includes listed samples with zero hits.
  --minid and --mincov in --summary only filter existing report rows.
  --summary accepts --outfmt tsv or csv.

Databases:
  Bundled: ncbi (default), card, resfinder, argannot, megares, ecoh,
  plasmidfinder, vfdb, ecoli_vf, victors, bacmet2, upec_expec_vf,
  virulencefinder, cryptogenotyper.
  Each bundled database includes metadata.json; ABRicate prints metadata
  and a citation reminder to stderr. Use --quiet to suppress it.
  --db-fasta FILE searches a temporary nucleotide or protein FASTA database
  (auto-detected) and cannot be combined with --db.
  --translated searches the protein index (.aa) built by --setupdb.
  Use --datadir DIR for custom or updated database directories and run
  --setupdb --datadir DIR once to build their indices.
Packaged commands:
  taf-abricate abricate ...          Default ABRicate command.
  taf-abricate abricate-get_db ...   User-initiated database download helper.
  taf-abricate blastn ...            BLAST+ nucleotide search.
  taf-abricate blastx ...            BLAST+ translated search.
  taf-abricate makeblastdb ...       BLAST+ database builder.
  taf-abricate blastdbcmd ...        BLAST+ database inspector.
  taf-abricate any2fasta ...         Sequence format converter.
  Use explicit names for helpers; default invocations pass arguments to
  abricate. A leading -- ends wrapper option parsing.

Inputs and boundaries:
  Inputs are assembled nucleotide FASTA, GenBank, or EMBL records, optionally
  gz or bz2 compressed; --fofn FILE reads input filenames from a text file.
  Raw FASTQ reads and point-mutation interpretation are outside ABRicate scope.
  Reports go to stdout; metadata, progress, and errors go to stderr.
  Database updates require network access and are never automatic.
  Preserve original notices and the source terms recorded in each metadata.json
  (for example CARD and VFDB). Native containers target linux/amd64 and
  linux/arm64.
Upstream help:
  taf-abricate abricate --help
  taf-abricate abricate-get_db --help
  taf-abricate blastn -help
  taf-abricate makeblastdb -help

Wrapper options:
  taf-abricate --help       Show this TAFFISH help.
  taf-abricate --version    Show TAFFISH wrapper version.
  taf-abricate --compile    Compile the TAFFISH wrapper.

License:
  TAFFISH packaging: Apache-2.0.
  Upstream ABRicate: GPL-2.0-only.
  Bundled database snapshots retain their source database terms.
