taf-blast 2.17.0-r1

TAFFISH wrapper for NCBI BLAST+, the standard command-line suite for
nucleotide and protein sequence similarity search, local BLAST database
construction, and BLAST database inspection.

Usage:
  taf-blast [TAF-APP-OPTION]
  taf-blast
  taf-blast blastn [BLASTN-ARGS...]
  taf-blast blastp [BLASTP-ARGS...]
  taf-blast blastx [BLASTX-ARGS...]
  taf-blast tblastn [TBLASTN-ARGS...]
  taf-blast tblastx [TBLASTX-ARGS...]
  taf-blast makeblastdb [MAKEBLASTDB-ARGS...]
  taf-blast blastdbcmd [BLASTDBCMD-ARGS...]
  taf-blast <COMMAND> [COMMAND-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream help:
  taf-blast blastn -help
  taf-blast blastp -help
  taf-blast makeblastdb -help
  taf-blast blastdbcmd -help
  taf-blast blastn -version

Recommended nucleotide examples:
  taf-blast makeblastdb -in subjects.fa -dbtype nucl -out subjects
  taf-blast blastn -query query.fa -db subjects -outfmt 6 -out hits.tsv
  taf-blast blastn -task blastn-short -query short.fa -db subjects -outfmt 6
  taf-blast blastdbcmd -db subjects -entry all -out subjects.exported.fa

Recommended protein examples:
  taf-blast makeblastdb -in proteins.fa -dbtype prot -out proteins
  taf-blast blastp -query query_proteins.fa -db proteins -outfmt 6 -out protein_hits.tsv
  taf-blast blastx -query transcripts.fa -db proteins -outfmt 6 -out translated_hits.tsv
  taf-blast tblastn -query proteins.fa -db transcripts -outfmt 6 -out protein_vs_transcripts.tsv

Common BLAST+ commands:
  blastn
  blastp
  blastx
  tblastn
  tblastx
  psiblast
  rpsblast
  rpstblastn
  deltablast
  makeblastdb
  blastdbcmd
  blast_formatter
  blastdb_aliastool
  blastdbcheck
  makeprofiledb
  makembindex
  convert2blastmask
  dustmasker
  segmasker
  windowmasker
  update_blastdb.pl
  cleanup-blastdb-volumes.py

Notes:
  - This command runs NCBI BLAST+ inside the TAFFISH container image.
  - BLAST+ is a command suite. Prefer explicit command mode, such as
    "taf-blast blastn ..." or "taf-blast blastp ...".
  - Running "taf-blast" without a command prints a short BLAST+ command
    summary instead of choosing one upstream program implicitly.
  - Always put the upstream command before its options, for example
    "taf-blast blastn -query query.fa -db subjects -out hits.tsv".
  - Use "makeblastdb" to build local nucleotide or protein BLAST databases
    before running local searches.
  - The helper script "update_blastdb.pl" is available for downloading NCBI
    BLAST databases inside the container when network access is configured.
  - Input and output paths should be accessible from the current working
    directory or from mounted user paths.
  - This image packages upstream NCBI BLAST+ 2.17.0 in a Debian 12 runtime
    image using official NCBI Linux release archives.

Container:
  image: ghcr.io/taffish/blast:2.17.0-r1
  supported backends: apptainer, podman, docker

Upstream:
  project: NCBI BLAST+
  homepage: https://blast.ncbi.nlm.nih.gov/
  docs:     https://www.ncbi.nlm.nih.gov/books/NBK279690/
  downloads: https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.17.0/
