# NCBI BLAST+

The NCBI BLAST+ suite compares biological sequences and reports similar regions.

NCBI BLAST+ is developed by the [NCBI BLAST+ project](https://blast.ncbi.nlm.nih.gov/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `blast` · `2.17.0-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/blast/2.17.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/blast) and [GHCR](https://github.com/taffish/blast/pkgs/container/blast).

**[Installation](#installation) · [Data](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**NCBI BLAST+ 2.17.0** includes 24 programs and 4 scripts. There is no `blast` executable. Use `blastn` for nucleotide searches or `blastp` for protein searches.

| Task | Programs |
| --- | --- |
| Nucleotide and protein searches | `blastn`, `blastp` |
| Translated searches | `blastx`, `tblastn`, `tblastx` |
| Iterative, domain and profile searches | `psiblast`, `deltablast`, `rpsblast`, `rpstblastn` |
| Build and inspect databases | `makeblastdb`, `blastdbcmd`, `blastdbcheck`, `blastdb_aliastool` |
| Profiles, indexes and reports | `makeprofiledb`, `makembindex`, `blast_formatter` |
| Sequence masking | `dustmasker`, `segmasker`, `windowmasker`, `convert2blastmask` |
| Virtual databases (VDB) | `blastn_vdb`, `tblastn_vdb`, `blast_vdb_cmd`, `blast_formatter_vdb` |

The image includes no search databases. Profile searches and VDB tools need compatible databases.

**Bundled scripts.** `update_blastdb.pl` downloads databases over the network. `cleanup-blastdb-volumes.py` can delete old volumes. `legacy_blast.pl` tries to run translated commands by default. Use `--print_only` to preview them. For execution, specify `--path /opt/ncbi-blast/bin`. The taxonomy helper `get_species_taxids.sh` requires EDirect and cannot run in this image as shipped.

With TAFFISH, run `taf-blast-v2.17.0-r1` alone for a command summary or `taf-blast-v2.17.0-r1 blastn -help` for BLASTN options.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install blast 2.17.0-r1
```

## Data and Databases

The quick start works offline once the image is available. The upstream helper `update_blastdb.pl --showall pretty` needs network access and only lists available databases. Check each database's license before downloading or sharing it.

- **Personal installation.** Keep your database in a separate writable directory under your working directory.
- **Site-wide installation.** An administrator can prepare one shared copy once. For ordinary users, mount it read-only at the same path in Docker, Podman or Apptainer. Specify the database path explicitly.

## Quick Start

Check the BLASTN program reference rather than the package overview.

```sh
taf-blast-v2.17.0-r1 blastn -help
```

Read the native usage text in the terminal. The launcher has a separate help page.

## Usage

Show TAFFISH app help:

```sh
taf-blast --help
```

Show the in-container BLAST+ command summary:

```sh
taf-blast
```

Show upstream BLAST+ help and versions:

```sh
taf-blast blastn -help
taf-blast blastp -help
taf-blast blastn -version
```

Run common nucleotide BLAST workflows:

```sh
taf-blast makeblastdb -in subjects.fa -dbtype nucl -out subjects
taf-blast blastn -query query.fa -db subjects -outfmt "6 qseqid sseqid pident length evalue bitscore" -out hits.tsv
taf-blast blastdbcmd -db subjects -entry all -out subjects.exported.fa
```

Run common protein BLAST workflows:

```sh
taf-blast makeblastdb -in proteins.fa -dbtype prot -out proteins
taf-blast blastp -query query_proteins.fa -db proteins -outfmt 6 -out protein_hits.tsv
taf-blast blastx -query transcripts.fa -db proteins -outfmt 6 -out translated_hits.tsv
taf-blast tblastn -query proteins.fa -db transcripts -outfmt 6 -out protein_vs_transcripts.tsv
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
treated as a command available inside the container image. Use explicit command
mode for ordinary BLAST+ workflows:

```sh
taf-blast blastn -query query.fa -db nt_subset -out hits.txt
taf-blast blastp -query query.aa.fa -db protein_subset -out hits.txt
taf-blast makeblastdb -in reference.fa -dbtype nucl -parse_seqids -out reference
taf-blast update_blastdb.pl --showall pretty
```

Running `taf-blast` without a command prints a short command summary instead
of choosing one BLAST+ program implicitly. Always name the upstream BLAST+
command before its options:

```sh
taf-blast blastn -query query.fa -db subjects -out hits.tsv
```

### TAFFISH help

```sh
taf-blast-v2.17.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/blast/2.17.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

For the [first example](#quick-start):

- **Preparation:** Check the BLASTN program reference rather than the package overview.
- **Check:** Read the native usage text in the terminal. The launcher has a separate help page.

## Technical Details

Release: [v2.17.0-r1](https://github.com/taffish/blast/tree/v2.17.0-r1) · [Package manifest](https://github.com/taffish/blast/blob/079c3933deb8f08433f057f8440bb2a8e038866d/taffish.toml) · Image: `ghcr.io/taffish/blast:2.17.0-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [NCBI BLAST+](https://blast.ncbi.nlm.nih.gov/), the
standard command-line suite for nucleotide and protein sequence similarity
search, local BLAST database construction, and BLAST database inspection.

This repository packages upstream NCBI BLAST+ 2.17.0 as a TAFFISH tool app. It
uses NCBI's official precompiled Linux release archives for each target
architecture, verifies the archive checksums during the image build, and
exposes the BLAST+ commands through a portable Debian 12 container image.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install blast
```

Install the exact release:

```sh
taf install blast 2.17.0-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Package</summary>

```text
name: blast
command: taf-blast
version: 2.17.0-r1
kind: tool
image: ghcr.io/taffish/blast:2.17.0-r1
```

</details>

<details>
<summary>Container</summary>

The container image is built from `docker/Dockerfile`. It starts from
`debian:12-slim`, downloads the official NCBI BLAST+ 2.17.0 Linux archive for
the target architecture, verifies the expected MD5 checksum, and installs the
archive under `/opt/ncbi-blast`.

The internal `taf-blast-entrypoint` prints the suite summary when you run the launcher without arguments. See [What's Included](#whats-included) for the programs and bundled scripts.

Runtime dependencies include CA certificates, curl, Perl, Python 3, archive
utilities, and the shared libraries required by the official NCBI binaries.
The helper script `update_blastdb.pl` is present for users who need to download
NCBI BLAST databases inside the container.

The TAFFISH metadata declares a Docker smoke check:

```text
exist: blastn, blastp, blastx, tblastn, tblastx, makeblastdb, blastdbcmd
exist: blast_formatter, dustmasker, segmasker, windowmasker, psiblast
exist: rpsblast, rpstblastn, deltablast, makeprofiledb, makembindex
exist: convert2blastmask, blastdb_aliastool, blastdbcheck
exist: update_blastdb.pl, cleanup-blastdb-volumes.py, taf-blast-entrypoint
exist: perl, python3, curl
test:  taf-blast-entrypoint displays the command-suite summary
test:  blastn -version contains 2.17.0
test:  representative BLAST+ help paths are available
test:  create a tiny nucleotide database with makeblastdb
test:  query that database with blastn -task blastn-short
```

During TAFFISH Hub indexing, this smoke metadata verifies that the published
image can be inspected, that the upstream command suite is available, and that
a minimal local database/search workflow actually runs.

</details>

<details>
<summary>Maintainer Notes</summary>

Useful checks before publishing:

```sh
taf check
taf compile -- blastn -version
taf compile -- blastn -help
taf publish --release --dry-run
docker build --check -f docker/Dockerfile .
docker build -t ghcr.io/taffish/blast:2.17.0-r1 -f docker/Dockerfile .
docker run --rm ghcr.io/taffish/blast:2.17.0-r1 blastn -version
docker run --rm ghcr.io/taffish/blast:2.17.0-r1 makeblastdb -help
```

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: Public Domain.

### Upstream

- Project: NCBI BLAST+
- Homepage: <https://blast.ncbi.nlm.nih.gov/>
- Documentation: <https://www.ncbi.nlm.nih.gov/books/NBK279690/>
- Downloads: <https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.17.0/>
- Docker image reference: <https://hub.docker.com/r/ncbi/blast>
- Citation: Camacho et al. 2009, doi:10.1186/1471-2105-10-421

### Packaging and third-party terms

The repository wrapper files are licensed under Apache-2.0. NCBI BLAST+ and
third-party runtime components are distributed under their own upstream terms.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
