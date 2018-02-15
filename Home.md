Welcome to the PanSNP wiki!

Install instructions for ParCore and PanCore

# 1. Introduction #
ParCore extracts the core genome from a set of assemblies. PanCore calculates the pan-genome from a set of assemblies.
All tools are written in Python. Since PanCore is based on ParCore, the same external software and libraries are required
for both tools. Dependencies relevant only for PanCore are marked as such in the following. ParCore and PanCore have been
developed and tested for linux.

# 2. Install Parsnp #
ParCore (and PanCore) use the software Parsnp (http://harvest.readthedocs.org) for core genome extraction. In its newer releases, Parsnp is composed of a binary
(the 'original' Parsnp 1.0) and a Python wrapper script. ParCore and PanCore require the binary. It can be installed as described here:
1. Download the latest release of Parsnp (v1.2):
    https://github.com/marbl/parsnp/archive/v1.2.tar.gz
2. Extract the archive:
    tar -xvzf parsnp-1.2.tar.gz
3. Compile libMUSCLE:
    Change into parsnp-1.2/muscle 
    ./configure
    make
4. Install libMUSCLE:
    Inside the parsnp-1.2/muscle/ subfolder: make install
    Alternatively, the path to the MUSCLE library can be set manually in the next step
5. Compile parsnp:
    Change into the parent folder ../parsnp-1.2/
    ./bootstrap
    ./configure 
    OR
    ./configure --with-libmuscle=/path/to/libMUSCLE if the library was not installed to a default shared library path in 4.
    make (NOT make install)
6. Install parsnp binary:
    Change dir into parsnp-1.2/src/ subfolder
    Rename parsnp to parsnp_bin
    Copy parsnp_bin into $PATH

# 3. Required third party software and libraries #
Python3. Tested with version 3.6 of the language. 
Biopython 1.7.0. biopython.org.
Rscript. PanCore only. Tested with version 3.3.1. www.r-project.org.
Mash. Only PanCore. Tested with version 1.1.1. mash.readthedocs.org
R packages (Only PanCore):
- vegan
- reshape
- gplots
- RColorBrewer
- gtools

# 4. Install ParCore and PanCore #
The scripts starting ParCore and PanCore are located in the ParPanCore folder. The folder, including all files and subfolders, can be moved anywhere. 
If PanCore is not needed, the folder PanCoreLibs and the script PanCore.py can be deleted.

# 0. Introduction #
ParCore extracts the core genome (i.e. those sequence regions that are present in every input sequence) from a set of genome assemblies (contig-level or full length sequences). ParCore is based on Parsnp (http://harvest.readthedocs.io/en/latest/content/parsnp.html). 

# Manual for ParCore #
# 1. Install ParCore #
Please follow instructions in INSTALL.txt first.

# 2. Run ParCore #
ParCore's minimum input requirements are:
1. A folder containing genome assemblies in FASTA format. One file per assembly. Each assembly can consist of multiple sequences.
The assemblies must not contain gap symbols, any other letter of the IUPAC nucleotide code is accepted. This file is usually referenced to as the 'reference'.
2. A full length genome assembly. ParCore requires that at least one input assembly is a full length assembly. This file
must not be in the same folder than the other assembly files.
ParCore is then run with this command:
python3 ParCore.py /path/to/full_length_sequence_file /path/to/folder/with/other_assemblies
By default, the core genome alignment is saved in a subfolder 'parcore' in the current working directory. 

# 3. The core genome alignment output file #
The default output file is parcore/parcore.xmfa. This file contains all sequence regions present in all of the input (incl. the reference) files.
Each conserved region is called a cluster. Sequence fragments of each region are aligned, mismatches and gaps between the sequences are possible.
The header of the .xmfa file lists all input files, starting with the reference. The ##SequenceHeader line shows the fasta header of the first sequence
of each FASTA file. Clusters are separated by a '='. Each input sequence (incl. the reference) is represented exactly once in each cluster. A nucleotide
in any input file can be present in maximally one cluster. Each sequence fragment in a cluster starts with a header line, e.g.:
        >1:0-6957 + cluster13 s1:p0
The first number is the sequence index (SI). This number refers to the original input file. The header of the .xmfa file maps the SI back to the file name.
The second and third number, separated by a '-' are the zero-based start and stop indices of the sequence fragment in the input file. The indices are global indices.
If a input file has more than one sequence (e.g. multiple contigs or a genome and a plasmid), all sequences are (virtually) merged into one large sequence.
The indices refer to those in a (virtually) merged input file. The next header character is either a '+' or a '-'. '+' means that the sequence fragment is
aligned in the cluster in the same orientation than in the input, a '-' indicates an alignment in reverse-complement. ClusterXX gives each cluster a unique number.
Clusters are initally numbered sequentially, but during post-processing some clusters may have been removed. Each input FASTA file may have multiple sequences. The sX ID 
represents from which sequence the aligned fragment was taken. The sequences are numbered sequenctially, starting with 1 for the first sequence in the input file. The last 
number, following the p, gives the start index of the aligned sequence fragment on this particular FASTA sequence. For multi FASTA inputs, the index differs from the global 
start index if the sequence fragments did not come from the first FASTA sequence. Coordinates are again zero-based.

# 4. The log file #
The log file lists all input files used and additional metrics, such as total computational time, average cluster sizes and the total amount of shared core genome sequences.
This file is also generated if ParCore exits with an error, in this case the log file may contain helpful information to solve the issue (no guarantee).

# 5. The unaligned sequences file #
Not all nucleotides from the input files may be located in core regions (in fact, it is highly unlikely that the core genome alignment covers the entire input). 
This leaves some input regions unaligned. ParCore can output these unaligned sequences in a separate file with the option '-a':
python3 ParCore.py -a /path/to/full_length_sequence_file /path/to/folder/with/other_assemblies
Each unaligned sequence fragment starts with a header, similar to those in the .xmfa file:
    >1:6958-7001 + intCls13.14 s1:p6958
Since there is no alignment, all sequences are shown in the same orientation than in the input files. Instead of a cluster ID, each unaligned sequence
gets assigned an inter-core region ID. Each unaligned sequence is flanked by two core clusters and/or by the 5'/3' end of the input sequence. For the purpose of
this file, the ends of the input sequences are considered to be 'special' core clusters. The 5' ends gets the MIN(ClusterID)-1 ID and the 3' ends gets the
MAX(ClusterID)+1 ID. The inter-core region ID is then composed of the smaller cluster ID and the larger cluster ID, separated by a dot. Unaligned sequences are grouped by their inter-core region ID. Groups of  inter-core regions are separated by a '=' character. Unaligned sequences that start or stop with the sequence start or end are not grouped and are located at the end of the file.
The ParCore option '-t' creates a .csv file that offers an alternate description of  these inter-core regions. Each line is a inter-core region from one input file.
The columns are:
    Input sequence file ID
    Smaller core cluster ID
    Larger core cluster ID
    Length of core cluster with smaller ID
    Length of core cluster with larger ID
    Length of this inter-core region
    Status of this inter-core region
    Length ration of this inter-core region compared to the same inter-core region in the reference (zero if this inter-core region is not present in the reference)
The status can be one of these six:
    P: Inter-core region is present in this file and the reference
    D: Inter-core region is present in the reference but not in this file
    N: Inter-core region is present in this file but not in the reference
    NP: Inter-core region is not present in this file and also not in the reference
    LE: Inter-core region borders on the 5' end of an input sequence
    RE: Inter-core region borders on the 3' end of an input sequence

# 6. MUM distance parameter #
ParCore first searches for maximal exact matches (MEMs) present in all input sequences. Those MEMs present exactly once in each input file are kept and called multi-MUMs. 
Multi-MUMs are then collected in blocks if they appear in the same order in all input files and if the maximum distance between any two MUMs in any input file does not
exceed the distance parameter d. The default value for d is 30 nucleotides, but it can be set to any positive number, e.g. 100:
python3 ParCore.py -d 100 /path/to/full_length_sequence_file /path/to/folder/with/other_assemblies
Using larger values for d can yield larger clusters. It may also increase the number of gaps and mismatches in a core cluster alignment.

# 7. Other command line arguments #
-p sets the prefix for all output files (default: parcore.*)
-o sets the output folder (default: ./parcore/)
-c sets the number of CPU cores to be used during the core genome alignment (default: 1)
-s sets the minimum size of a core block (default: 21 nt)
-h displays a help message

# Manual for PanCore #
# 0. Introduction #
PanCore calculates the pan-genome from a set of assemblies. A pan-genome consists of sequence fragments present in each assembly (the core), those present in
some assemblies (auxiliary/dispensable) and those sequence regions uniquely found in one assembly. PanCore returns an alignment of those regions present in all or some input files. PanCore is based on Parsnp (http://harvest.readthedocs.io/en/latest/content/parsnp.html). 

# 1. Install PanCore #
Please follow instructions in INSTALL.txt first.

# 2. Run PanCore #
PanCore's minimum input requirements are:
1. A folder containing genome assemblies in FASTA format. One file per assembly. Each assembly can consist of multiple sequences.
The assemblies must not contain gap symbols, any other letter of the IUPAC nucleotide code is accepted. This file is usually referenced to as the 'reference'.
2. A full length genome assembly. ParCore requires that at least one input assembly is a full length assembly. This file
must not be in the same folder than the other assembly files.
PanCore is then run with this command:
python3 PanCore.py /path/to/full_length_sequence_file /path/to/folder/with/other_assemblies
By default, the pan-genome alignment is saved in a subfolder 'pancore' in the current working directory. 

# 3. The PanCore recursion #
PanCore finds those sequence regions conserved everywhere (core) and those conserved in some input files (auxiliary/dispensable). To begin with, the core genome is
extracted from the complete set of assemblies using ParCore. Then, this set is recursively broken down into smaller subsets. For each subset, the core genome is again extracted. The core genome alignment for a subset of assemblies is, in a global context, a subset-core or auxiliary genome alignment for the whole set of assemblies. The recursion continues until the size of a set is < 2 assemblies.

# 4. The pan-genome alignment output file #
The default output file is pancore/pancore.xmfa. This file contains all sequence regions present in all (core) or some (auxiliary/dispensable genome) of the 
input (incl. the reference) files.
Each conserved region is called a cluster. Sequence fragments of each region are aligned, mismatches and gaps between the sequences are possible.
Clusters are separated by a '='. Each input sequence (incl. the reference) is represented at maximum once in each cluster. A nucleotide
in any input file can be present in maximally one cluster. Each sequence fragment in a cluster starts with a header line, e.g.:
        >FileA.faa:0-6957 + cluster13 s1:p0
The file name, here FileA.faa, refers to the original input file. The first and second number, separated by a '-' are the zero-based start and stop indices of the sequence fragment in the input file. The indices are global indices. If a input file has more than one sequence (e.g. multiple contigs or a genome and a plasmid), all sequences are (virtually) merged into one large sequence.The indices refer to those in a (virtually) merged input file. 
The next header character is either a '+' or a '-'. '+' means that the sequence fragment is aligned in the cluster in the same orientation than in the input, a '-' indicates an alignment in reverse-complement. ClusterXX gives each cluster a unique number. Clusters are numbered sequentially, starting with zero. Clusters are sorted by their
recursion level, with core clusters (the root of the recursion) being first.
Each input FASTA file may have multiple sequences. The sX ID 
represents from which sequence the aligned fragment was taken. The sequences are numbered sequenctially, starting with 1 for the first sequence in the input file. The last 
number, following the p, gives the start index of the aligned sequence fragment on this particular FASTA sequence. For multi FASTA inputs, the index differs from the global 
start index if the sequence fragments did not come from the first FASTA sequence. Coordinates are again zero-based.

# 5. Subsetting strategies #
Central to PanCore's recursion is the splitting of a set of assemblies into smaller subsets. For any given set of assemblies, at first, the core regions are identified. Splitting is then based on those sequence regions not part of the core. Non-core sequence fragments surrounded by two core blocks are called inter-core regions. The following strategies are supported:
 - a) Sequence rearrangements
 - b) Length similarities between inter-core regions
 - c) Sequence similarities between inter-core regions or non-core regions

 # 5a. Subsetting based on sequence rearrangements #
 Non-core regions are flanked by two core blocks, if they do not end at the 5' or 3' end of the input sequence. Those flanked by two core blocks are called inter-core regions. Inter-core regions with similar flanking core blocks can be grouped. If an assembly lacks this inter-core region, this can be either because of an incomplete assembly (i.e. a contig end) or due to rearrangements. In this subsetting strategy, assemblies are grouped based on the presence of inter-core regions. 
 
 # 5b. Subsetting based on length similarities #
 Inter-core regions appearing in all assemblies of this set do not necessarily have the same length in all of them. Due to insertions and deletions, length differences in these regions can occur. In this subsetting strategy, assemblies with similar inter-core region lengths are clustered together.
 
 # 5c. Subsetting based on sequence similarities #
 All sequence fragments not included in the core alignment for this subset are called non-core sequences. Those flanked by two core blocks (and not ending at a contig end) are called inter-core regions. In this subsetting strategy, assemblies are clustered based on an estimate of the average nucleotide identity (ANI) between the non-core sequences or the inter-core region sequences. The ANI is estimated with Mash (mash.readthedocs.org).
 
 # 6. Commandline parameters to control the subsetting #
 Following the core genome estimation for an assembly subset, the set is split into smaller subsets. The strategy used to split the set remains the same during a particular PanCore run. By default, the assemblies are clustered based on the ANI of the inter-core regions (5c.). The strategy can be changed with the parameter -m:
python3 PanCore.py -m $STRAT /path/to/full_length_sequence_file /path/to/folder/with/other_assemblies.
-m $STRAT can be one of the following:
    -m r    Cluster assemblies based on sequence rearrangements (5a.)
    -m l    Cluster assemblies based on inter-core region length similarities (5b.)
    -m sa   Cluster assemblies based on the ANI of all non-core sequences
    -m sc   Cluster assemblies based on the ANI of the inter-core sequences (default)
Each subsetting strategy involves a hierarchical clustering. The hierarchical tree is cut at a certain level into subtrees, these are the new assembly subsets. The level, at which the tree is cut is not directly controlable by a user parameter. Instead, the user can set a target number of multi-element subsets. Subsets with only one assembly are not counted. This reduces the computational complexity of the first couple of recursions where outlier are confined into singleton clusters. PanCore will try to create this number of multi-element subsets. If that is not possible, the tree is cut in a way to maximize the number of multi-element subsets and minimize the number of singleton subsets. The target subset number is controlled by the -l parameter.

# 7. MUM distance parameter #
Core genome estimation for a susbet of assemblies is performed with ParCore. ParCore first searches for maximal exact matches (MEMs) present in all subset assemblies. Those MEMs present exactly once in each input file are kept and called multi-MUMs. 
Multi-MUMs are then collected in blocks if they appear in the same order in all input files of this set and if the maximum distance between any two MUMs in any input file does not exceed the distance parameter d. The default value for d is 30 nucleotides, but it can be set to any positive number using the parameter -d.
Using larger values for d can yield larger clusters. It may also increase the number of gaps and mismatches in a core cluster alignment.

# 8. Subset naming pattern #
For each step of the recursion, a number of temporary files are created. The files created for the full set of assemblies (i.e. the first step of the recursion, the root) have the prefix pancore by default. The prefix can be changed to any name (underscores and blanks are not allowed) using the parameter -p. Subsets of the root are named
$PREFIX_0, $PREFIX_1, $PREFIX_2.... Subsets are sorted by size, with the largest subsets getting the label $PREFIX_0. Subsets of $PREFIX_0 are then labeled $PREFIX_0_0, $PREFIX_0_1,... The core genome alignments for each subset are combined into one file (see 9.). Alignments for individual subsets can be spared from deletion with the parameter -a. The parameter -b keeps all temporary files, including the individual core alignments.

# 9. Combining subset core alignments #
Each step of the recursion operates on a subset of assemblies. The complete set of assemblies is split into subsets in a tree like pattern, with the complete set being the root of the tree. By default, regions contained in core regions are not masked before the set of assemblies is split into subsets. This means, that the core genome estimated for a subset may include regions that were marked as core in parental sets. The parameter -e masks regions contained in a core block before the assembly is passed on to a subset. This feature is still under development and included here for experimental purposes. If the parameter -e is set, PanCore must be run in debug mode using the parameter -b.
By default, core regions present in core regions of parent subsets are removed from a newly calculated core genome alignment after a ParCore run has finished. Removal proceeds along the tree defined by the recursion. First, the new core alignment is compared to the root, the core alignment of the full set of assemblies. Sequence regions present in the actual core genome alignment are removed from the new alignment. Then, all alignments along the path from the root to the current subset node are compared to the new alignment, again removing all those sequence regions present in the alignment of a higher node. What is left in the end are those core regions unique to this subset of assemblies. Once the recursion has finished all clusters among the tree are collected in one combined file, starting at the root and then walking through the tree in a breadth-first mode.

# 10. Other command line arguments #
-r x            Each time a set k is split into n subsets, x random splits of set k into n subsets are created. 
                Those random subsets have the same number of elements as the actual split. The core genome is
                estimated for each of the random subsets, but they are not split into new subsets. This feature is
                used to estimate the significance of subsets created with the chosen subsetting strategy.
                The chosen strategy should perform equal or better than any random splitting. To evaluate the random splits,
                it is recommended to use the option -b to keep all temporary files. Output files for random subsets have a '_R?' suffix
-i              The subsetting strategies are all based on a hierarchical clustering. The parameter -i creates a plot of this tree
                for every subset.
-p $PREFIX      Sets the prefix for all output files to $PREFIX (default: pancore.*)
-o $OUTDIR      Sets the output folder to $OUTDIR (default: ./pancore/)
-c $CPU         Sets the number of CPU cores to be used during the core genome alignment to $CPU (default: 1)
-s $SIZE        Sets the minimum size of a core block to $SIZE nt (default: 21 nt)
-h              Displays a help message
