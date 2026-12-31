# ABRicate 2.12.0 runtime packaged from the upstream tag tarball.
# The base index digest is pinned for both native platforms. The tag archive
# SHA-256 is verified before extraction; review license and native metadata
# after any tag or checksum change.
FROM mambaorg/micromamba:1.5.10-bookworm-slim@sha256:e3797091302382ea841498bc93a7b0a50f7c1448333d5e946d2d1608d0c5f43d

ARG ABRICATE_VERSION=2.12.0
ARG ABRICATE_COMMIT=9e8475c97b091ef6b0ebc6c76a94095c77c5df28
ARG ABRICATE_TARBALL_SHA256=c9018fef6d4d81e24e73d5f6d514ea05710a7a0f0128a854a107071397d75f12
ARG BLAST_VERSION=2.16.0
ARG ANY2FASTA_VERSION=0.8.1
ARG PERL_VERSION=5.32.1

USER root

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            bzip2 \
            ca-certificates \
            curl \
            git \
            gzip \
            grep \
            sed \
            tar \
            unzip; then \
        break; \
      fi; \
      if [ "${attempt}" = "5" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

USER mambauser

ENV MAMBA_REMOTE_READ_TIMEOUT=300 \
    MAMBA_REMOTE_CONNECT_TIMEOUT=60 \
    MAMBA_REMOTE_MAX_RETRIES=5 \
    MAMBA_DOWNLOAD_THREADS=2

# Install the documented runtime dependencies from conda-forge and bioconda
# using the pinned BLAST, any2fasta and Perl versions used by this package.
RUN micromamba install -y -n base \
      -c conda-forge \
      -c bioconda \
      "blast=${BLAST_VERSION}" \
      "any2fasta=${ANY2FASTA_VERSION}" \
      "perl=${PERL_VERSION}" \
      "perl-bioperl-core>=1.7" \
      "perl-path-tiny" \
      "perl-list-moreutils" \
      "perl-json" \
      "perl-libwww-perl" \
 && micromamba clean -a -y

ENV PATH=/opt/abricate/bin:/opt/conda/bin:${PATH}

USER root

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

WORKDIR /tmp/build

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://codeload.github.com/tseemann/abricate/tar.gz/refs/tags/v${ABRICATE_VERSION}" \
      -o /tmp/abricate.tar.gz; \
    echo "${ABRICATE_TARBALL_SHA256}  /tmp/abricate.tar.gz" | sha256sum -c -; \
    mkdir -p /opt/abricate; \
    tar -xzf /tmp/abricate.tar.gz --strip-components=1 -C /opt/abricate \
      "abricate-${ABRICATE_VERSION}/bin" \
      "abricate-${ABRICATE_VERSION}/db" \
      "abricate-${ABRICATE_VERSION}/LICENSE" \
      "abricate-${ABRICATE_VERSION}/README.md" \
      "abricate-${ABRICATE_VERSION}/environment.yml"; \
    rm -f /tmp/abricate.tar.gz; \
    chmod 0755 /opt/abricate/bin/abricate /opt/abricate/bin/abricate-get_db; \
    mkdir -p /opt/abricate/share/doc/abricate /opt/abricate/share/licenses/abricate /opt/abricate/share/testdata/tinyamr; \
    cp /opt/abricate/LICENSE /opt/abricate/share/licenses/abricate/LICENSE; \
    cp /opt/abricate/README.md /opt/abricate/share/doc/abricate/README.md; \
    { \
      printf "upstream_repo=https://github.com/tseemann/abricate\n"; \
      printf "upstream_tag=v%s\n" "${ABRICATE_VERSION}"; \
      printf "upstream_commit=%s\n" "${ABRICATE_COMMIT}"; \
      printf "upstream_tarball=https://codeload.github.com/tseemann/abricate/tar.gz/refs/tags/v%s\n" "${ABRICATE_VERSION}"; \
      printf "upstream_tarball_sha256=%s\n" "${ABRICATE_TARBALL_SHA256}"; \
      printf "bioconda_package=bioconda::abricate=%s (available; image builds from the verified upstream tag tarball)\n" "${ABRICATE_VERSION}"; \
      printf "blast_package=bioconda::blast=%s\n" "${BLAST_VERSION}"; \
      printf "any2fasta_package=bioconda::any2fasta=%s\n" "${ANY2FASTA_VERSION}"; \
      printf "perl_package=conda-forge::perl=%s\n" "${PERL_VERSION}"; \
      printf "note=BLAST %s is pinned to the same tested crop as the previous package; ABRicate requires BLAST+ 2.7 or newer.\n" "${BLAST_VERSION}"; \
    } > /opt/abricate/share/doc/abricate/source.txt

RUN cat > /opt/abricate/share/testdata/tinyamr/sequences <<'EOF'
>tinyamr~~~tafA~~~TFA0001~~~beta_lactam TAF synthetic smoke marker
ATGGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATTAA
EOF

RUN cat > /opt/abricate/share/testdata/tinyamr/query.fa <<'EOF'
>taf_abricate_contig
NNNNNNNNNNNNATGGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATGCTTGTGATGAATTTGGTCATATTAAACTGATGAATCCGCAGCGTAGCACCGTTTGGTATTAANNNNNNNNNNNN
EOF

RUN cat > /opt/abricate/share/testdata/tinyamr/metadata.json <<'EOF'
{
  "name": "tinyamr",
  "fullname": "TAF synthetic test database",
  "description": "Synthetic test fixture for smoke checks",
  "url": "https://example.invalid/taf-tinyamr",
  "citation": "TAF synthetic smoke fixture",
  "license": "Synthetic test fixture",
  "message": "",
  "version": "1",
  "date": "2026-12-30"
}
EOF

RUN set -eux; \
    micromamba list -n base | grep -E "blast[[:space:]]+${BLAST_VERSION}[[:space:]]+" >/dev/null; \
    micromamba list -n base | grep -E "any2fasta[[:space:]]+${ANY2FASTA_VERSION}[[:space:]]+" >/dev/null; \
    abricate --version 2>&1 | grep -Fx "abricate ${ABRICATE_VERSION}" >/dev/null; \
    abricate --help 2>&1 | grep -F -- "--db-fasta" >/dev/null; \
    abricate --help 2>&1 | grep -F "gffseq" >/dev/null; \
    abricate-get_db --help 2>&1 | grep -F "Download databases for abricate" >/dev/null; \
    abricate --check 2>&1 | grep -F "OK." >/dev/null; \
    perl -MBio::SeqIO -MBio::Seq -MJSON -MPath::Tiny -MList::MoreUtils -MFile::Fetch -MLWP::Protocol::https -e 'print q(perl-deps-ok)' | grep -F "perl-deps-ok" >/dev/null; \
    blastn -version 2>&1 | grep -F "blastn: ${BLAST_VERSION}+" >/dev/null; \
    blastx -version 2>&1 | grep -F "blastx: ${BLAST_VERSION}+" >/dev/null; \
    makeblastdb -version 2>&1 | grep -F "makeblastdb: ${BLAST_VERSION}+" >/dev/null; \
    blastdbcmd -version 2>&1 | grep -F "blastdbcmd: ${BLAST_VERSION}+" >/dev/null; \
    command -v any2fasta >/dev/null; \
    { any2fasta -h 2>&1 || true; } | grep -iF "any2fasta" >/dev/null; \
    gzip --version 2>&1 | grep -F "gzip" >/dev/null; \
    unzip -v 2>&1 | grep -F "UnZip" >/dev/null; \
    bzip2 --version 2>&1 | grep -F "bzip2" >/dev/null; \
    for meta in /opt/abricate/db/*/metadata.json; do \
      perl -MJSON -0777 -e 'decode_json(<>)' "$meta"; \
    done; \
    test "$(find /opt/abricate/db -mindepth 2 -maxdepth 2 -name metadata.json | wc -l)" -eq 25

RUN set -eux; \
    abricate --setupdb > /tmp/taf-abricate-setupdb.log 2>&1; \
    abricate --list > /tmp/taf-abricate-list.tsv; \
    test "$(wc -l < /tmp/taf-abricate-list.tsv)" -eq 26; \
    for db in argannot bacmet2 bagel4 card clever cryptogenotyper disinfinder ecoh ecoli_vf fimtyper isescan megares mgedb ncbi ncbi_stress ncbi_virulence plasmidfinder resfinder resfinderfg serotypefinder tadb upec_expec_vf vfdb victors virulencefinder; do \
      grep -E "^${db}[[:space:]]" /tmp/taf-abricate-list.tsv >/dev/null; \
    done; \
    test -s /opt/abricate/db/card/sequences.aa; \
    test -s /opt/abricate/db/card/sequences.aa.pin; \
    rm -f /tmp/taf-abricate-setupdb.log /tmp/taf-abricate-list.tsv

RUN set -eux; \
    tmp=/tmp/taf-abricate-build-tiny; \
    rm -rf "${tmp}"; \
    mkdir -p "${tmp}/db/tinyamr"; \
    cp /opt/abricate/share/testdata/tinyamr/sequences /opt/abricate/share/testdata/tinyamr/metadata.json "${tmp}/db/tinyamr/"; \
    cp /opt/abricate/share/testdata/tinyamr/query.fa "${tmp}/query.fa"; \
    abricate --setupdb --datadir "${tmp}/db" > "${tmp}/setup.log" 2>&1; \
    abricate --datadir "${tmp}/db" --db tinyamr --minid 90 --mincov 90 "${tmp}/query.fa" > "${tmp}/out.tsv" 2> "${tmp}/run.log"; \
    test -s "${tmp}/out.tsv"; \
    grep -F "#FILE" "${tmp}/out.tsv" >/dev/null; \
    grep -F "tafA" "${tmp}/out.tsv" >/dev/null; \
    grep -F "tinyamr" "${tmp}/out.tsv" >/dev/null; \
    grep -F "beta_lactam" "${tmp}/out.tsv" >/dev/null; \
    grep -F "fullname: TAF synthetic test database" "${tmp}/run.log" >/dev/null; \
    grep -F "If you use the results of this search, please cite:" "${tmp}/run.log" >/dev/null; \
    abricate --datadir "${tmp}/db" --db tinyamr --quiet --outfmt gffseq "${tmp}/query.fa" > "${tmp}/out.gff3" 2>/dev/null; \
    grep -F "##FASTA" "${tmp}/out.gff3" >/dev/null; \
    abricate --datadir "${tmp}/db" --db tinyamr --quiet --outfmt fasta "${tmp}/query.fa" > "${tmp}/out.fa" 2>/dev/null; \
    grep -E "^>tafA_" "${tmp}/out.fa" >/dev/null; \
    cp /opt/abricate/share/testdata/tinyamr/sequences "${tmp}/custom.fa"; \
    abricate --db-fasta "${tmp}/custom.fa" --quiet "${tmp}/query.fa" > "${tmp}/db-fasta.tsv" 2>/dev/null; \
    grep -F "tafA" "${tmp}/db-fasta.tsv" >/dev/null; \
    abricate --translated --datadir "${tmp}/db" --db tinyamr --minid 90 --mincov 90 "${tmp}/query.fa" > "${tmp}/trans.tsv" 2> "${tmp}/trans.log"; \
    test -s "${tmp}/trans.tsv"; \
    grep -F "tafA" "${tmp}/trans.tsv" >/dev/null; \
    rm -rf "${tmp}"

RUN set -eux; \
    tmp=/tmp/taf-abricate-ldd; \
    rm -f "${tmp}"; \
    for exe in blastn blastx makeblastdb blastdbcmd; do \
      ldd "$(command -v "${exe}")" >> "${tmp}"; \
    done; \
    if grep -F "not found" "${tmp}"; then exit 1; fi; \
    rm -f "${tmp}"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=abricate
