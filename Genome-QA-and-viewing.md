Let's examine our genome, the raw reads it's derived from, and the gene annotations we've generated, in a browser.

The following series of commands will:
- Map the reads from each library back to the new genome, to produce a SAM file
(note that the libraries are mapped separately as they have very different settings for the expected insert size)
- Convert the SAM file into sorted, indexed BAM files ready for viewing in IGV
- View your genome, your mapped reads from all 3 libraries, and your annotations, in the browser IGV

---

OPTION 1: Enter the following commands:

```
cd $DNAWORKING
bash $DNASCRIPTS/Map_reads.sh
```

---

OPTION 2: Enter the following commands:
```
## Script to map original reads back onto the newly assembled genome, for viewing in a browser and as a sanity check

cd $DNAWORKING
# Make a bowtie2 index for the newly assembled genome
mkdir -p $DNAWORKING/index;

bowtie2-build $DNAWORKING/assembly/contigs.fa $DNAWORKING/index/Vp;

# Map just the paired-end reads separated by ~310bp
# Note that we don't change the defaults of the expected minimum and maximum insert size
mkdir -p $DNAWORKING/mapping;

bowtie2 -x $DNAWORKING/index/Vp -1 $DNARAW/PE310_L.fastq.gz -2 $DNARAW/PE310_R.fastq.gz --minins 0 --maxins 500 -S $DNAWORKING/mapping/PE310.sam;

# Map just the paired-end reads separated by ~2000bp
# Note that we change the defaults of the expected minimum and maximum insert size
bowtie2 -x $DNAWORKING/index/Vp -1 $DNARAW/MP2000_L.fastq.gz -2 $DNARAW/MP2000_R.fastq.gz --minins 1700 --maxins 2700 -S $DNAWORKING/mapping/MP2000.sam;

# Map just the paired-end reads separated by ~5000bp
bowtie2 -x $DNAWORKING/index/Vp -1 $DNARAW/MP5000_L.fastq.gz -2 $DNARAW/MP5000_R.fastq.gz --minins 3000 --maxins 3800 -S $DNAWORKING/mapping/MP5000.sam;



# Convert to BAM and sort
for var in PE310 MP2000 MP5000;
	do

	samtools view -bS $DNAWORKING/mapping/${var}.sam |samtools sort - $DNAWORKING/mapping/${var};
	samtools index $DNAWORKING/mapping/${var}.bam
	rm $DNAWORKING/mapping/${var}.sam
done;

igv -g $DNAWORKING/assembly/contigs.fa $DNAWORKING/mapping/PE310.bam,$DNAWORKING/mapping/MP2000.bam,$DNAWORKING/mapping/MP5000.bam,$DNAWORKING/annotation/Vp_augustus.gff3

```

Let's examine the product of our work for a while!

>You won't initially see anything because you're zoomed out. You can zoom in and out using the - and + buttons on the top right, or left-clicking and dragging over a selection in the bottom half of the top (genome) track.

>Gene predictions (at the bottom, in the track Vp_augustus.gff3) in IGV are squashed and don't show alternative transcripts unless you unsquash. To do this, right click on the top half of the track and change the setting from "Collapsed" to "Squished" or "Expanded".

 - Can you find any predicted genes with lots of predicted isoforms?
 - Can you find pairs of reads from the 3 libraries, that are mapping the correct distance apart?

---

Let's run REAPR. [REAPR](http://www.sanger.ac.uk/science/tools/reapr) is one of many programs that assess the quality of genome assembly. In almost all cases, the programs use raw reads mapped back to the genome (a BAM file) as input. They assess things like the length and distribution of reads, the coverage of contigs, and a lot more. 

Initially it's a good idea to run `reapr facheck` to ensure your genome has no gene names that will cause problems:

```
reapr facheck assembly/contigs.fa
```

REAPR uses a BAM file of mapped reads, which we have. However REAPR can run the mapping step for you. We need to merge our mapped BAM files into a single file:
```
samtools merge $DNAWORKING/mapping/merged.bam $DNAWORKING/mapping/PE310.bam $DNAWORKING/mapping/MP2000.bam $DNAWORKING/mapping/MP5000.bam
```

```
reapr pipeline assembly/contigs.fa mapping/merged.bam  $DNAWORKING/reapr
```

Let's examine the outputs of REAPR.

```
gnome-open reapr
```

---

We can also use [BUSCO](http://busco.ezlab.org/) to assess how complete our set of genes or our genome is.

> BUSCO provides measures for quantitative assessment of genome assembly, gene set, and transcriptome completeness based on evolutionarily informed expectations of gene content from near-universal single-copy orthologs selected from OrthoDB. 

BUSCO requires two inputs: a genome, gene set, or transcriptome, and a set of expected near-universal single-copy orthologs. The database for fungi has been downloaded (it's in '/home/user/fungi').

```
# Go back to our working directory
cd $DNAWORKING

# Run BUSCO on the protein translations of our gene predictions. This is running in "Gene set" mode.
python ~/BUSCO_v1.22/BUSCO_v1.22.py -o busco_genes -in annotation/Vp_augustus3.aa -l ~/fungi -m OGS

# Let's examine the outputs: first, the summary, then the list of genes. 
# Short summary
cat run_busco_genes/short_summary_busco_genes
# List of genes (remember q to quit)
cat run_busco_genes/full_table_busco_genes |less


## If we wanted to assess the entire "genome" we could use the following code. However, this takes a lot of time and requires installation of BLAST, so we can't do this today.
# Make an output directory
#mkdir -p busco_genome
#python ~/BUSCO_v1.22/BUSCO_v1.22.py -o busco_genes -in annotation/Vp_augustus3.aa -l ~/fungi -m OGS
```

