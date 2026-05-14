ARG BLAST_VERSION=2.17.0

FROM debian:12-slim AS fetcher

ENV DEBIAN_FRONTEND=noninteractive
ARG BLAST_VERSION
ARG TARGETARCH

RUN set -eux; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            curl; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    case "${TARGETARCH}" in \
      amd64) \
        blast_arch="x64-linux"; \
        blast_md5="bdec166721de3b55f90a3badc83538e8"; \
        ;; \
      arm64) \
        blast_arch="aarch64-linux"; \
        blast_md5="5f9d49b999346e0ddb6637b71af4b22a"; \
        ;; \
      *) \
        echo "unsupported TARGETARCH=${TARGETARCH}" >&2; \
        exit 1; \
        ;; \
    esac; \
    archive="ncbi-blast-${BLAST_VERSION}+-${blast_arch}.tar.gz"; \
    url="https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/${BLAST_VERSION}/${archive}"; \
    for attempt in 1 2 3 4 5; do \
      if curl \
          --fail \
          --location \
          --show-error \
          --continue-at - \
          --connect-timeout 30 \
          --retry 3 \
          --retry-delay 5 \
          --retry-all-errors \
          -o "${archive}" \
          "${url}"; then \
        break; \
      fi; \
      if [ "$attempt" = "5" ]; then exit 1; fi; \
      sleep 10; \
    done; \
    echo "${blast_md5}  ${archive}" | md5sum -c -; \
    mkdir -p /opt/ncbi-blast; \
    tar -xzf "${archive}" -C /opt/ncbi-blast --strip-components=1

FROM debian:12-slim

ENV DEBIAN_FRONTEND=noninteractive
ARG BLAST_VERSION

RUN set -eux; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            curl \
            gzip \
            libbz2-1.0 \
            libgomp1 \
            libsqlite3-0 \
            libstdc++6 \
            libzstd1 \
            perl \
            perl-doc \
            python3 \
            sensible-utils \
            tar \
            zlib1g; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=fetcher /opt/ncbi-blast /opt/ncbi-blast
COPY docker/taf-blast-entrypoint /usr/local/bin/taf-blast-entrypoint

ENV PATH=/opt/ncbi-blast/bin:${PATH}

RUN chmod +x /usr/local/bin/taf-blast-entrypoint \
 && taf-blast-entrypoint | grep -F "taf-blast wraps the NCBI BLAST+ command suite." >/dev/null \
 && taf-blast-entrypoint --version 2>&1 | grep -F "${BLAST_VERSION}" >/dev/null \
 && taf-blast-entrypoint blastn -version 2>&1 | grep -F "${BLAST_VERSION}" >/dev/null \
 && blastn -version 2>&1 | grep -F "${BLAST_VERSION}" >/dev/null \
 && blastp -version 2>&1 | grep -F "${BLAST_VERSION}" >/dev/null \
 && blastn -help 2>&1 | grep -F "USAGE" >/dev/null \
 && blastp -help 2>&1 | grep -F "USAGE" >/dev/null \
 && blastx -help 2>&1 | grep -F "USAGE" >/dev/null \
 && tblastn -help 2>&1 | grep -F "USAGE" >/dev/null \
 && tblastx -help 2>&1 | grep -F "USAGE" >/dev/null \
 && makeblastdb -help 2>&1 | grep -F "USAGE" >/dev/null \
 && blastdbcmd -help 2>&1 | grep -F "USAGE" >/dev/null \
 && blast_formatter -help 2>&1 | grep -F "USAGE" >/dev/null \
 && dustmasker -help 2>&1 | grep -F "USAGE" >/dev/null \
 && segmasker -help 2>&1 | grep -F "USAGE" >/dev/null \
 && update_blastdb.pl --help >/dev/null \
 && cleanup-blastdb-volumes.py --help >/dev/null \
 && printf ">subject1\nACGTACGTACGTACGTACGT\n" >/tmp/taf-blast-db.fa \
 && makeblastdb -in /tmp/taf-blast-db.fa -dbtype nucl -out /tmp/taf-blast-db >/dev/null \
 && printf ">query1\nACGTACGT\n" >/tmp/taf-blast-query.fa \
 && blastn -task blastn-short -query /tmp/taf-blast-query.fa -db /tmp/taf-blast-db -outfmt "6 qseqid sseqid pident length" \
      | awk '$1=="query1" && $2=="subject1" {found=1} END {exit !found}' \
 && rm -f /tmp/taf-blast-db.fa /tmp/taf-blast-query.fa /tmp/taf-blast-db.*

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=blast
