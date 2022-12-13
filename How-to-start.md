# Sample sheet

One requirements to run the pipeline is an existing samplesheet. An easy to to create one is the follwoing way

``` 
# Create the column files
  ls FASTQ/RAW | awk -F'_R' '{ print $1 }'| sort | uniq > rawsample
  awk -F'_S' '{ print $1 }' rawsample > sample_name
  awk -F'_L' '{ print "L"$2 }' rawsample > lane
# Paste the proper file endings to the rawsamples
  sed -e 's/$/_R1_001.fastq.gz/' rawsample > read1
  sed -e 's/$/_R2_001.fastq.gz/' rawsample > read2
# Combine the files
  paste -d'\t' rawsample sample_name lane read1 read2 > samplesheet.tmp
# Combine the files
  paste -d'\t' rawsample sample_name lane read1 read2 > samplesheet.tmp
# Add another column for placeholder assembly groups
  awk 'BEGIN {FS=","; OFS="\t"} {print $0,"1"}' samplesheet.tmp > samplesheet.tsv
# Add the header line
  sed -i '1s/^/rawsample\tsample_name\tlane\tread1\tread2\tassemblyGroup\n/' samplesheet.tsv
# Remove the temporary files
  rm rawsample sample_name lane read1 read2 samplesheet.tmp
```

## Assembly group
The assembly group defines the co-assembly grou a sample is assigned to. Per default, the pipeline create a full coassembly, menaing it creates a metagenome that takes all samples, merges them and then creates a single metagenome for them. However, it is also possible to create metagenome subsetss, based on the value here. 

Here, a numerical value like `1`or `2`is required, indicating the co-assembly number. It is also possible to assign one sample to several co-assembly groups. In that case, he different co-assembly groups need to be separated by comma, e.g. like `1,2`