taf-busco 6.1.0-r1

TAFFISH wrapper for BUSCO, the Benchmarking Universal Single-Copy Ortholog tool
for assessing genome, transcriptome, and protein-set completeness.

Usage:
  taf-busco [TAF-APP-OPTION]
  taf-busco
  taf-busco [BUSCO-ARGS...]
  taf-busco busco [BUSCO-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream help:
  taf-busco --help
  taf-busco --version
  taf-busco busco --help
  taf-busco busco --version

Recommended examples:
  taf-busco -i genome.fa -m genome -l bacteria_odb12 -o genome_busco
  taf-busco -i transcriptome.fa -m transcriptome -l eukaryota_odb12 -o transcriptome_busco
  taf-busco -i proteins.fa -m proteins -l bacteria_odb12 -o protein_busco
  taf-busco -i genome.fa -m genome --auto-lineage -o genome_auto_busco
  taf-busco --plot ./busco_runs

Offline lineage example:
  taf-busco \
    -i genome.fa \
    -m genome \
    -l ./lineages/bacteria_odb12 \
    --offline \
    --download_path ./lineages \
    -o genome_busco

Common BUSCO options:
  -i, --in FILE                 Input FASTA file or directory
  -m, --mode MODE               genome, transcriptome, or proteins
  -l, --lineage_dataset NAME    BUSCO lineage name or local lineage path
  -o, --out NAME                Output run name
  --out_path PATH               Output parent directory
  -c, --cpu N                   Number of threads
  --auto-lineage                Automatically select a lineage dataset
  --datasets_version VERSION    Dataset version, e.g. odb10, odb12, odb12.2
  --offline                     Do not download files at runtime
  --download_path PATH          Local path for lineage dataset downloads
  --list-datasets               List available BUSCO datasets
  --plot PATH                   Generate BUSCO summary plots
  --plot_percentages            Plot percentages instead of counts

Notes:
  - This command runs BUSCO inside the TAFFISH container image.
  - Options passed directly to "taf-busco" are treated as BUSCO options, so
    ordinary runs can be written as "taf-busco -i genome.fa -m genome ...".
  - BUSCO lineage datasets are downloaded at runtime unless you provide a
    local dataset path and use BUSCO's offline options.
  - BUSCO 6.1.0 defaults to odb12.2 datasets while retaining compatibility
    with legacy odb12 and odb10 datasets.
  - Full BUSCO analyses can be slow and should be run with a lineage dataset
    appropriate for the input organism and mode.
  - The upstream BUSCO image is currently amd64-only. This TAFFISH release
    does not claim native arm64 support.
  - Docker and Podman runs embed --platform linux/amd64 in src/main.taf, so
    arm64 hosts can use amd64 emulation without setting a global platform
    variable. This is emulation, not native arm64 support.

Container:
  image: ghcr.io/taffish/busco:6.1.0-r1
  supported backends: apptainer, podman, docker
  supported platforms: linux/amd64

Upstream:
  project: BUSCO
  homepage: https://busco.ezlab.org/
  docs:     https://busco.ezlab.org/busco_userguide.html
  source:   https://gitlab.com/ezlab/busco
  docker:   docker.io/ezlabgva/busco:v6.1.0_cv2
