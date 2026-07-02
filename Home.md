# Manual

## Installation

The `install_bracken.sh` script is provided to ensure all scripts can be run as described. To use
this script, run:

`sh install_bracken.sh`

Alternatively, add `bracken`, `bracken-build` and scripts in the `src/` folder to your PATH. Users
must also run:

`cd src/ && make`

## Bracken Overview

Prior to calculating abundance for a given sample, the user must:

1.  [Step 0: Build a Kraken 1.0 or Kraken 2.0 Database](#step0)
2.  [Step 1a: Classify a Full Kraken Database](#step1a)
3.  [Step 1b/1c: Generate the Kmer Distribution File](#step1b)

by the user.

  
The remaining steps required for abundance estimation are:

1.  [Step 2a: Classify a Sample using Kraken 1.0/2.0](#step2)
2.  [Step 2b: Generate a Kraken Report file](#step2)
3.  [Step 3: Run Bracken/est_abundance.py](#step3)

## Step 0: Build a Kraken Database

Bracken is compatible with Kraken 1.0 or Kraken 2.0. The basic commands for building a database are:

`kraken-build --db=${KRAKEN_DB} --threads=10 `

`kraken2-build --db=${KRAKEN2_DB} --threads=10 `

For this step, it is assumed that \${KRAKEN_DB} contains both a library folder (containing all
database sequences) and a taxonomy folder Additional details for building a Kraken database can be
found at the following:

- [Kraken Website](https://github.com/dpuiu/kraken/wiki)
- [Kraken 1.0 Github Page](https://github.com/DerrickWood/kraken/)
- [Kraken 2.0 Github Page](https://github.com/DerrickWood/kraken2/)

## Step 1: Bracken-build

Bracken relies on bayesian probabilities that derive from knowledge about the Kraken classification
of each read-length kmer from all genomes within the Kraken database. Therefore, prior to abundance
and classify each of those kmers.  
  
**Run either Step 1 or Steps 1a/1b/1c combined. Step 1 will perform Steps 1a/1b/1c using a single
script.**  
  
**Step 1: Bracken-build** - combination of Steps 1a/1b/1c in a single bash script \[Please note
bracken/bracken-build scripts cannot accept the long format for options at the moment\].

`./bracken-build -d ${KRAKEN_DB} -t ${THREADS} -k ${KMER_LEN} -l ${READ_LEN} -x ${KRAKEN_INSTALLATION} `

- \${KRAKEN_DB} = built Kraken database \[must have library/taxonomy folders\]
  - *Note: If using Kraken 1.0, this script will check for .kdb/.idb files and seqid2taxid.map. If
    using Kraken 2.0, this script for taxo.k2d and seqid2taxid.map files*

    
- \${KMER_LEN} = length of kmer used to build the database *\[default: 35*
  - *Note: Kraken 1 uses k=31 by default while Kraken 2 uses k=35.*

    
- \${READ_LEN} = ideal length of reads in your sample *\[default: 100\]*  
    
- \${KRAKEN_INSTALLATION} = path to `kraken` or `kraken2` executables.
  - *Note: This parameter is NOT required. If not specified, the script will check for kraken2 then
    kraken in the user PATH. If none are found, the program will return an error. If both kraken and
    kraken2 are installated, the script will use kraken2 by default.*

    
- \${THREADS} = number of threads to use for parallel processing of the library files.

<span id="step1a"></span>**Step \#1a:** Search all library input sequences against the database
using:

`kraken --db=${KRAKEN_DB} --threads=10 <( find -L ${KRAKEN_DB}/library \( -name "*.fna" -o -name "*.fasta" -o -name "*.fa" \) -exec cat {} + ) > database.kraken `

`kraken2 --db=${KRAKEN2_DB} --threads=10 <( find -L ${KRAKEN_DB}/library \( -name "*.fna" -o -name "*.fasta" -o -name "*.fa" \) -exec cat {} + ) > database.kraken `

<span id="step1b"></span>**Step \#1b:** Compute the classifications for each perfect read of
\${READ_LENGTH} base pairs from one of the input sequences.

`./kmer2read_distr --seqid2taxid ${KRAKEN_DB}/seqid2taxid.map --taxonomy ${KRAKEN_DB}/taxonomy --kraken database.kraken --output database${READ_LEN}mers.kraken -k ${KMER_LEN} -l ${READ_LEN} -t ${THREADS} `

<span id="step1c"></span>**Step \#1c:** Generate kmer distribution file from the.

`python generate_kmer_distribution.py -i database${READ_LEN}mers.kraken; -o database${READ_LEN}mers.kmer_distrib`

## Step 2: Kraken-Classify a Sample AND Generate a Report File

Bracken is compatible with Kraken 1.0 or Kraken 2.0.  
The basic commands for classification and report generation for Kraken 1.0 are:

`kraken --db=${KRAKEN_DB} --threads ${THREADS} ${SAMPLE} > ${SAMPLE}.kraken`

`kraken-report --db=${KRAKEN_DB} ${SAMPLE}.kraken > ${SAMPLE}.kreport `

Kraken 2.0 combines report generation into the main classification command with the addition of flag
`--report`:

`kraken2 --db=${KRAKEN2_DB} --threads ${THREADS} --report ${SAMPLE}.kreport2 ${SAMPLE} > ${SAMPLE}.kraken2 `

## Step 3: Bracken \[Abundance Estimation\]

Bracken can be run using either the `bracken` shell script or the `est_abundance` python script. The
shell script will check that the database contains all necessary files. The python script requires
specification of the exact path to the database files.

**Option 1: bracken**:

bracken -d \${KRAKEN_DB} -i \${SAMPLE}.kreport -o \${SAMPLE}.bracken -r \${READ_LEN} -l
\${CLASSIFICATION_LEVEL} -t \${THRESHOLD}

**Option 2: est_abundance**:

`python estimate_abundance.py -i ${SAMPLE}.kreport -k ${KRAKEN_DB}/database${READ_LEN}mers.kmer_distrib -o ${SAMPLE}.bracken [-l ${CLASSIFICATION_LEVEL} -t ${THRESHOLD}] `

**Arguments (Required):**

- `${SAMPLE}.kreport`:: the kraken report generated for a given dataset
- `${KRAKEN_DB}/database${READ_LEN}mers.kmer_distrib`:: the file generated by
  generate_kmer_distribution.py (or by `bracken-build`)
- `${SAMPLE}.bracken`:: the desired name of the output file to be generated by the code.

See [File Formats](#format) for the required format of each input/output file

**Additional Options:**

- `CLASSIFICATION_LEVEL [Default = 'S', Options = 'D','P','C','O','F','G','S']`:: specifies the
  taxonomic rank to analyze. Each classification at this specified rank will receive an estimated
  number of reads belonging to that rank after abundance estimation.
- `THRESHOLD [Default = 10]`:: specifies the minimum number of reads required for a classification
  at the specified rank. Any classifications with less than the specified threshold will not receive
  additional reads from higher taxonomy levels when distributing reads for abundance estimation.

*Note: This script is not multi-threaded.*

## File Formats

**Kraken Report File Format:**  
(bracken input file; tab-delimited columns)

- Percentage of reads for the subtree rooted at this taxon
- Total number of reads for the subtree rooted at this taxon
- Number of reads assigned directly to this taxon level
- Taxonomical Rank \[U, -, D, P, C, O, F, G, S\]
- NCBI Taxonomy ID
- Scientific Name - Indented (2 spaces per level)

Note: The Kraken report format is specified in more detail in the [Kraken README](/software/kraken/dl/README)

**Kraken Counts File Format:**  
(generate_kmer_distribution.py input file; tab-delimited columns)

- Identification string for the read
- NCBI Taxonomy ID of the genome being classified
- NCBI Taxonomy ID of the classification Kraken assigned to the full read
- Sequence length of the read
- NCBI Taxonomy ID of the classification Kraken assigned to each kmer within the read

**Kmer Distribution File Format:**  
(generate_kmer_distribution.py output file; bracken input file; tab-delimited columns)

- NCBI Taxonomy ID for each Taxon Classification
- Space-delimited list of genomes with kmers classified at this taxon.  
  For each genome, the following information is listed, separated by colons ":"
  - NCBI Taxonomy ID for each genome
  - Number of kmers from the genome that are classified at this taxon
  - Total number of kmers in the genome

**Bracken Output File Format:**  
(bracken output file; tab-delimited columns)

- Name
- Taxonomy ID
- Level ID (S=Species, G=Genus, O=Order, F=Family, P=Phylum, K=Kingdom)
- Kraken Assigned Reads
- Added Reads with Abundance Reestimation
- Total Reads after Abundance Reestimation
- Fraction of Total Reads

[dpuiu@dslogin01 bracken]$ cat home.md2 
# About Bracken

Bracken (Bayesian Reestimation of Abundance with KrakEN) is a highly accurate statistical method
that computes the abundance of species in DNA sequences from a metagenomics sample. Bracken uses the
taxonomy labels assigned by Kraken, a highly accurate metagenomics classification algorithm, to
estimate the number of reads originating from each species present in a sample.
[Kraken](https://github.com/dpuiu/kraken/wiki) classifies reads to the best matching location in the
taxonomic tree, but does not estimate abundances of species. We use the Kraken database itself to
derive probabilities that describe how much sequence from each genome is identical to other genomes
in the database, and combine this information with the assignments for a particular sample to
estimate abundance at the species level, the genus level, or above. Combined with the Kraken
classifier, Bracken produces accurate species- and genus-level abundance estimates even when a
sample contains two or more near-identical species.  
  
**NOTE:** Bracken is compatible with both Kraken 1 and Kraken 2. However, the default kmer length is
different depending on the version of Kraken used. If you use Kraken 1 defaults, specify 31 as the
kmer length. If you use Kraken 2 defaults, specify 35 as the kmer length.  
  
[Kraken 1's Website](https://github.com/dpuiu/kraken/wiki)  
[Kraken 2's Website](https://github.com/dpuiu/kraken2/wiki)  
[Kraken 2/Bracken Pre-Built Databases](https://benlangmead.github.io/aws-indexes/k2)  
[KrakenTools Website](https://github.com/dpuiu/KrakenTools/wiki)

  
# News

- **10/2022 - Kraken protocol paper published**  
  The Kraken protocol paper for Kraken 2, Bracken, and KrakenTools is published online in 
  [*Nature Protocols*](https://www.nature.com/articles/s41596-022-00738-y)
- **06/2022 - Bracken Bug Fix**  
  In order to fix an issue where species/clades were removed if no unique genomes exist, we no
  longer redistribute reads at the abundance level/below. Only reads at higher taxonomy levels will
  be redistributed.
- **09/2020 - Kraken/Bracken AWS Site**  
  As of September 2020, pre-built Kraken 2/Bracken files will only be available at
  [https://benlangmead.github.io/aws-indexes/k2](https://benlangmead.github.io/aws-indexes/k2)
- **08/07/2019 - v2.5.0 release**  
  Bracken-build optimized to allow for 30x faster build times with 16 threads and 1 million database
  sequences.
- **06/10/2019 - v2.1.0 release**  
  Output of Kraken-style Bracken report file fixed.
- **04/10/2019 - MiniKraken2 Bracken files UPDATE**  
  From today on, all 100mer, 150mer, and 200mer Bracken files will no longer be linked directly on
  this page. Instead, Bracken files will be included in the minikraken2 database download found on
  the [Kraken 2 Website](/software/kraken2)
- **11/02/2018 - MiniKraken2 Bracken files released**  
  As part of the Kraken2 and MiniKraken2 release, we are also releasing pre-built Bracken files that
  are compatible with MiniKraken2. See [Downloads](#downloads) for download links and details.
- **09/10/2018 - v2.0.0 release**  
  This release provides bracken-build/bracken shell scripts to check for necessary files and execute
  all Bracken steps. bracken-build is used to generate files for the database while bracken itself
  performs the abundance estimation for a given sample. The README.md file describes how to run
    
  The [Bracken Manual](https://github.com/dpuiu/Bracken/wiki/manual) has been
  updated to describe how to run Bracken using the new shell scripts.
- **09/07/2018 - kmer2read_distr files to replace count-kmer-abundances.pl**  
  A new set of C++ scripts is provided in place of the count-kmer-abundances.pl script to provide
  faster generation of the kmer distribution files needed for each database. All other scripts
  remain the same. See the github README.md for the updated steps/command lines.
- **11/1/2017 - Minikraken2017 Bracken files released**  
  As part of the release Kraken v1.0 and minikraken updates, \[see
  [Kraken](https://github.com/dpuiu/kraken/wiki)\], we are also releasing a few pre-built kmer
  distribution files that compatible with the released minikraken databases. See
  [Downloads](#downloads) for download links and details.
- **1/02/2017 - Bracken paper published**  
  The Bracken paper is published online in [*PeerJ Computer Science*](https://peerj.com/articles/cs-104).
- **8/17/2016 - v1.0.0 release**  
  - This release includes GPLv3 license headers and a set of sample data.
  - The updated README explains the sample files and contains instructions on generating sample
    output.
- **5/31/2016 - v0.9.5 release**  
  This release adds another output file to the est_abundance.py script. The new output file (with a
  \_bracken.report extension) is in the same style as the Kraken report file, with reads distributed
  to the desired level.
- **5/26/2016 - v0.9.4 release**  
  Allows multi-threading for count-kmer-abundances.pl script.
- **4/15/2016 - v0.9.0 release**  
  First public release of Bracken

  
# Publications

Lu J, Breitwieser FP, Thielen P, Salzberg SL. (2017) 
[**Bracken: estimating species abundance in metagenomics data**](https://peerj.com/articles/cs-104/). 
*PeerJ Computer Science* 3:e104, doi:10.7717/peerj-cs.104  
  
On 09/28/2022, the following *Nature Protocols* paper has been published detailing how Kraken 2,
Bracken, and KrakenTools are used for both Microbiome analysis and Pathogen Detection:  
  
Lu J, Rincon N, Wood DE, Breitwieser FP, Pockrandt C, Langmead B, Salzberg SL, Steinegger M. (2022)
[**Metagenome analysis using the Kraken software suite.**](https://www.nature.com/articles/s41596-022-00738-y). 
*Nature Protocols*doi:10.1038/s41596-022-00738-y

# Downloads and Links

- [Source](https://github.com/jenniferlu717/Bracken/archive/v2.7.tar.gz) (147 KB): Bracken's source
  code and README. The current version of Bracken is v2.7.0 (released June 2, 2022).
- The source code is also available in a [GitHub repository](http://github.com/jenniferlu717/Bracken).
- [Link to i100 accuracy data](http://www.bork.embl.de/~mende/simulated_data) :
- [Link to skin microbe data](http://www.ncbi.nlm.nih.gov/bioproject/?term=PRJNA316735)

**DOWNLOAD UPDATE 04/10/2019:** As of 04/10/2019, all Minikraken Bracken files will be included in
the minikraken database downloads themselves and will no longer be linked below. For minikraken
databases downloaded prior to this date, feel free to continue using these download links

  
## MiniKraken Bracken Files for Kraken 2

Two MiniKraken databases were released on November 2nd, 2018, representing pre-built 8GB Kraken 2
databases:  
**MiniKraken2_v1_8GB** represents Refseq bacteria/archaea/viral libraries  
**MiniKraken2_v2_8GB** represents Refseq bacteria/archaea/viral libraries **AND** the GRCh38 human
genome.  
For more information, see [Kraken 2's Website.](https://github.com/dpuiu/kraken2/wiki) To allow
minikraken users to also analyze their datasets using Bracken, we provide here Bracken kmer
distribution files corresponding to each MiniKraken2 database.  

- MiniKraken2_v1_8GB Files
  - [MiniKraken2_v1_8GB 100mer distribution file](dl/minikraken2_v1/database100mers.kmer_distrib)
  - [MiniKraken2_v1_8GB 150mer distribution file](dl/minikraken2_v1/database150mers.kmer_distrib)
  - [MiniKraken2_v1_8GB 200mer distribution file](dl/minikraken2_v1/database200mers.kmer_distrib)
- MiniKraken2 v2 8GB Files
  - [MiniKraken2_v2_8GB 100mer distribution file](dl/minikraken2_v2/database100mers.kmer_distrib)
  - [MiniKraken2_v2_8GB 150mer distribution file](dl/minikraken2_v2/database150mers.kmer_distrib)
  - [MiniKraken2_v2_8GB 200mer distribution file](dl/minikraken2_v2/database200mers.kmer_distrib)

## MiniKraken Bracken Files for Kraken 1

Minikraken is a pre-built Kraken database of Refseq
bacterial/archaeal/viral genomes. Two updated minikraken databases were released on October 19th,
2017. For more information about minikraken, see [Kraken's Website](https://github.com/dpuiu/kraken/wiki). 
To allow minikraken users to also analyze their
datasets using Bracken, we provide here Bracken kmer distribution files corresponding to the
minikraken 4GB and 8GB databases:

- [Minikraken20171019 4GB 100mer distribution file](dl/minikraken_4GB_100mers_distrib.txt)
- [Minikraken20171019 8GB 100mer distribution file](dl/minikraken_8GB_100mers_distrib.txt)
- [Minikraken20171019 4GB 125mer distribution file](dl/minikraken_4GB_125mers_distrib.txt)
- [Minikraken20171019 8GB 125mer distribution file](dl/minikraken_8GB_125mers_distrib.txt)
- [Minikraken20171019 4GB 200mer distribution file](dl/minikraken_4GB_200mers_distrib.txt)
- [Minikraken20171019 8GB 200mer distribution file](dl/minikraken_8GB_200mers_distrib.txt)
- [MiniBracken.tgz:](dl/minibracken_files.tgz) \[5.0MB\]: Minikraken2017 4GB/8GB 75mers, 100mers,  200mers files
- [seqid2taxid.map](dl/seqid2taxid.map) (11 MB): For Standard Kraken/Minikraken Databases built in  October 2017.

# Licensing Information

Bracken is open source, licensed under 
[GNU General Public License version 3 (GPLv3)](http://opensource.org/licenses/GPL-3.0).

  
# Authors/Contributors

Jennifer Lu ()  
Florian Breitwieser  
Steven Salzberg  
  
For technical issues, bug reports, and code contributions, please use 
[Bracken's GitHub repository](http://github.com/jenniferlu717/Bracken).  
For other questions/concerns regarding Bracken, contact us at:

*Page Updated: 2019/08/07*
