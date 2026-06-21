FROM mambaorg/micromamba:1.5.10-bookworm-slim

ARG ABRICATE_VERSION=1.4.0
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

RUN micromamba install -y -n base \
      -c conda-forge \
      -c bioconda \
      "abricate=${ABRICATE_VERSION}" \
      "blast=${BLAST_VERSION}" \
      "any2fasta=${ANY2FASTA_VERSION}" \
      "perl=${PERL_VERSION}" \
 && micromamba clean -a -y

ENV PATH=/opt/conda/bin:${PATH}

USER root

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN set -eux; \
    mkdir -p /opt/abricate/share/doc/abricate /opt/abricate/share/licenses/abricate /opt/abricate/share/testdata/tinyamr; \
    { \
      printf "upstream_repo=https://github.com/tseemann/abricate\n"; \
      printf "upstream_tag=v%s\n" "${ABRICATE_VERSION}"; \
      printf "runtime_package=bioconda::abricate=%s\n" "${ABRICATE_VERSION}"; \
      printf "blast_package=bioconda::blast=%s\n" "${BLAST_VERSION}"; \
      printf "any2fasta_package=bioconda::any2fasta=%s\n" "${ANY2FASTA_VERSION}"; \
      printf "perl_package=conda-forge::perl=%s\n" "${PERL_VERSION}"; \
      printf "note=BLAST %s is pinned because BLAST 2.17.0 is not currently published for linux-aarch64 on Bioconda.\n" "${BLAST_VERSION}"; \
    } > /opt/abricate/share/doc/abricate/source.txt; \
    if [ -f /opt/conda/share/licenses/abricate/LICENSE ]; then \
      cp -a /opt/conda/share/licenses/abricate/LICENSE /opt/abricate/share/licenses/abricate/LICENSE; \
    else \
      printf "ABRicate is distributed as GPL-2.0-only. See https://github.com/tseemann/abricate\n" > /opt/abricate/share/licenses/abricate/LICENSE-note.txt; \
    fi; \
    if [ -d /opt/conda/db ]; then \
      ln -s /opt/conda/db /opt/abricate/db; \
    fi

RUN cat > /opt/abricate/share/testdata/tinyamr/sequences <<'EOF'
>tinyamr~~~tafA~~~TFA0001~~~beta_lactam TAF smoke beta-lactam marker
ATGACCGTACGTTACGATCGATCGTACGATGCTAGCTAGGCTAACCGTATCGATGCTAGTCGATGCGTACCTGACTGATCGTACGATCGTAGCTAGCTAACGTTAGCTAGGACTACGATCGATGCCGTAGCTAGCATCGATCGTACGATGCTAGCTAGGCTAACCGTATCGATGCTAGTCGATGCGTACCTGACTGATCGTACGATCGTAGCTAGCTAACGTTAGCTAGGACTACGATCGATGCCGTAGCTAGCATCGATCGTACGATGCTAGCTAGGCTAACCGTATCGATGCTAGTCGATGCGTACCTGACTGATCGTACGATCGTAGCTAGCTAACGTTAGCTAGGACTACGATCGATGCCGTAGCTAGCATCGATCGTACGATGCTAGCTAGGCTAACCGTATCGATGCTAGTCGATGCGTACCTGACTGATCGTACGATCGTAGCTAGCTAACGTTAGCTAGGACTACGATCGATGCCGTAGCTAGC
EOF

RUN cat > /opt/abricate/share/testdata/tinyamr/query.fa <<'EOF'
>taf_abricate_contig
NNNNNNNNNNNNATGACCGTACGTTACGATCGATCGTACGATGCTAGCTAGGCTAACCGTATCGATGCTAGTCGATGCGTACCTGACTGATCGTACGATCGTAGCTAGCTAACGTTAGCTAGGACTACGATCGATGCCGTAGCTAGCATCGATCGTACGATGCTAGCTAGGCTAACCGTATCGATGCTAGTCGATGCGTACCTGACTGATCGTACGATCGTAGCTAGCTAACGTTAGCTAGGACTACGATCGATGCCGTAGCTAGCATCGATCGTACGATGCTAGCTAGGCTAACCGTATCGATGCTAGTCGATGCGTACCTGACTGATCGTACGATCGTAGCTAGCTAACGTTAGCTAGGACTACGATCGATGCCGTAGCTAGCATCGATCGTACGATGCTAGCTAGGCTAACCGTATCGATGCTAGTCGATGCGTACCTGACTGATCGTACGATCGTAGCTAGCTAACGTTAGCTAGGACTACGATCGATGCCGTAGCTAGCNNNNNNNNNNNN
EOF

RUN set -eux; \
    micromamba list -n base | grep -E "abricate[[:space:]]+${ABRICATE_VERSION}[[:space:]]+" >/dev/null; \
    micromamba list -n base | grep -E "blast[[:space:]]+${BLAST_VERSION}[[:space:]]+" >/dev/null; \
    abricate --version 2>&1 | grep -Fx "abricate ${ABRICATE_VERSION}" >/dev/null; \
    abricate --help 2>&1 | grep -F "Find and collate" >/dev/null; \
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
    bzip2 --version 2>&1 | grep -F "bzip2" >/dev/null

RUN set -eux; \
    abricate --setupdb >/tmp/taf-abricate-setupdb.log 2>&1; \
    abricate --list > /tmp/taf-abricate-list.tsv; \
    grep -F "DATABASE" /tmp/taf-abricate-list.tsv >/dev/null; \
    grep -E "^ncbi[[:space:]]" /tmp/taf-abricate-list.tsv >/dev/null; \
    grep -E "^card[[:space:]]" /tmp/taf-abricate-list.tsv >/dev/null; \
    grep -E "^resfinder[[:space:]]" /tmp/taf-abricate-list.tsv >/dev/null; \
    grep -E "^vfdb[[:space:]]" /tmp/taf-abricate-list.tsv >/dev/null; \
    rm -f /tmp/taf-abricate-setupdb.log /tmp/taf-abricate-list.tsv

RUN set -eux; \
    tmp=/tmp/taf-abricate-tiny; \
    rm -rf "${tmp}"; \
    mkdir -p "${tmp}/db/tinyamr"; \
    cp /opt/abricate/share/testdata/tinyamr/sequences "${tmp}/db/tinyamr/sequences"; \
    cp /opt/abricate/share/testdata/tinyamr/query.fa "${tmp}/query.fa"; \
    abricate --setupdb --datadir "${tmp}/db" > "${tmp}/setup.log" 2>&1; \
    abricate --datadir "${tmp}/db" --db tinyamr --minid 90 --mincov 90 "${tmp}/query.fa" > "${tmp}/out.tsv" 2> "${tmp}/run.log"; \
    test -s "${tmp}/out.tsv"; \
    grep -F "#FILE" "${tmp}/out.tsv" >/dev/null; \
    grep -F "tafA" "${tmp}/out.tsv" >/dev/null; \
    grep -F "tinyamr" "${tmp}/out.tsv" >/dev/null; \
    grep -F "beta_lactam" "${tmp}/out.tsv" >/dev/null; \
    abricate --summary "${tmp}/out.tsv" > "${tmp}/summary.tsv"; \
    grep -F "NUM_FOUND" "${tmp}/summary.tsv" >/dev/null; \
    grep -F "tafA" "${tmp}/summary.tsv" >/dev/null; \
    rm -rf "${tmp}"

RUN set -eux; \
    tmp=/tmp/taf-abricate-fofn; \
    rm -rf "${tmp}"; \
    mkdir -p "${tmp}/db/tinyamr"; \
    cp /opt/abricate/share/testdata/tinyamr/sequences "${tmp}/db/tinyamr/sequences"; \
    cp /opt/abricate/share/testdata/tinyamr/query.fa "${tmp}/query.fa"; \
    abricate --setupdb --datadir "${tmp}/db" > "${tmp}/setup.log" 2>&1; \
    gzip -c "${tmp}/query.fa" > "${tmp}/query.fa.gz"; \
    printf "%s\n" "${tmp}/query.fa.gz" > "${tmp}/fofn.txt"; \
    abricate --datadir "${tmp}/db" --db tinyamr --fofn "${tmp}/fofn.txt" --csv --nopath > "${tmp}/out.csv" 2> "${tmp}/run.log"; \
    test -s "${tmp}/out.csv"; \
    head -n 1 "${tmp}/out.csv" | grep -F "#FILE,SEQUENCE,START" >/dev/null; \
    grep -F "query.fa.gz" "${tmp}/out.csv" >/dev/null; \
    grep -F "tafA" "${tmp}/out.csv" >/dev/null; \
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
