Let's get our raw reads ready to be used in a genome assembly. We will trim on the basis of quality (PHRED) scores, and remove very short reads and unpaired reads. 
This is done in two steps, running subprograms of `SolexaQA++` called `dynamictrim` and `lengthsort`. 
`dynamictrim` identifies the largest _contiguous_ section of the read where all nucleotides in the section are above a quality threshold (that you define). 

So, if you have a 100bp read with a 75bp region that passes the quality threshold, and another 10bp region that also passes the quality threshold, then only the 75bp region would be retained.
`lengthsort` removes reads below a quality threshold you define (we will leave it at the default 25bp) and removes (actually, sorts into another file) unpaired reads.


---
OPTION 1: run preprocessing by running:
```
cd $DNAWORKING
bash $DNASCRIPTS/Preprocessing.sh
```

---
OPTION 2: run preprocessing by entering the following commands.

Note that this set of commands includes a loop, to iterate over 3 sets of paired reads when running SolexaQA++ lengthsort.
```
## Preprocess all fastq files using SolexaQA++, and put results in a separate directories
# Change to working directory
cd $DNAWORKING
# Makes the output directory
mkdir -p $DNAWORKING/trimmed;

# Runs SolexaQA++ analysis and puts outputs in the analysis directory
SolexaQA++ dynamictrim $DNARAW/*.fastq.gz -d $DNAWORKING/trimmed;

mkdir -p $DNAWORKING/lengthsorted;

for var in PE310 MP2000 MP5000; do

SolexaQA++ lengthsort $DNAWORKING/trimmed/${var}_L.fastq.trimmed.gz $DNAWORKING/trimmed/${var}_R.fastq.trimmed.gz -d $DNAWORKING/lengthsorted;

done

```

Let's examine the outputs. (If the terminal hangs after opening windows, remember that you can use CNTRL-C to stop any program).

```
gnome-open trimmed
```
We can see that dynamictrim keeps the files compressed (useful). We also see some histograms of the length distribution before and after trimming, and some stats on the number of nucleotides at each position that passed (the `.segments` files).

```
gnome-open lengthsorted

```
We can see that lengthsort has also kept the files compressed, sorting into paired and unpaired `fastq.gz` files. We also see histograms of the number of reads discarded because they had no pair or were too short.
