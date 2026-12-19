# SARS-CoV-2 Outbreak Bioinformatics Final Project 
### Problem Definition 
There is a COVID-19 outbreak and I need to develop a pipeline to analyze NGS sequencing data to detect mutations in the new variants that are arising in my area. Essentially, I want to track the new COVID-19 variants to see how the virus is mutating which can change how the virus spreads, how sick people get, and how well the vaccine would work against these variants. For this project, I received two genomes that were sequenced in the lab, and I have to use the original Wuhan strain to see how different these two variants are from the reference strain. 

### Pipeline Development
*See Colab notebook submission* 

### Data Interpretation
After developing my pipeline to call variants in both genomes, I can see how different they are from the reference (Wuhan) strain. Table 1 shows the data from the first genome, it shows 10 mutations - or positions where the base in the reference strain (REF) is different from the sample genome (ALT). Table 2 shows the same data for the second genome, this variant had 58 mutations, so this genome differed from the reference strain (Wuhan) in 58 different positions. Table 3 shows the mutations that both variants shared, which was 4 different positions (four shared mutations). 

Figure 1 has three histograms. The one on the left is a showing a distribution of variant quality scores across the first sample. All variants have a quality score above 225, which means each mutation was called with extremely high confidence. The histogram in the middle is showing the same as the histogram on the left, but for the second genome. In this histogram we see that most variants have a quality score over 200, again showing they were called with extremely high confidence. The histogram on the right shows the genomic position density between both genomes. This tells us where most of the mutations are seen on the reference (Wuhan) genome for both samples. The highest number of mutations (~15) is seen at around position 24,000 on the Wuhan strain for the second genome. After calling variants and analyzing both genomes, I can conclude that the first genome appears to be more closely related to the reference COVID-19 strain (with 10 mutations) than the second genome which has 58 mutations. Since they share 4 mutations, they most likely belong to the same lineage. 

