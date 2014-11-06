## Soil Abundance Use Case

### User Story:

A scientist is studying unknown soil samples and wants to know the abundance of key marker values in the ecosystem where the sample was taken. There are specific TIGRFAM numbers that show the existence of these markers.

### User Story analogy for dummies like Darren:

A forest ranger visually observes wildlife like deer, ducks, beavers, wolves, and beers. The ranger also visually observes fauna like pine trees, meadow grass, and the amount of water (rain, running, and standing). If the ranger sees X deer, Y ducks, Z beavers, etc, in 50 acres then there should also be A pine trees, B acres of meadow grass, and C gallons of water available.

## The Data:

The data that we have to support the Soil Abundance query is a csv file that has millions of lines that look like:

* QUERY_NAME,HMM_LENGTH,SEQ_NAME,DOMAIN_i_evalue,DOMAIN_bitscore,DOMAIN_bias,HMM_from,HMM_to,QUERY_from,QUERY_to,POSTERIOR_PROBABILITY,DESCRIPTION,FAMILY_TYPE,GENE,ENZYME_COMMISSION,DOMAIN_GA,DOMAIN_TC,DOMAIN_NC
* TIGR00004,129,A.prodigal-2939,1.5e-39,133.2,0.1,2,124,4,125,0.97,reactive intermediate/imine deaminase,subfamily,,,106.25,106.25,80.80
* TIGR00008,73,A.prodigal-368,1.4e-36,122.4,0.1,1,68,3,70,0.99,translation initiation factor IF-1,equivalog,infA,,61.15,61.15,39.70
* TIGR00012,95,A.prodigal-2439,2.4e-14,51.2,1.6,2,53,9,60,0.94,ribosomal protein L29,equivalog,rpmC,,22.60,22.60,21.75
* TIGR00016,458,A.prodigal-175,1.8e-137,456.4,0.0,3,404,22,414,0.97,acetate kinase,equivalog,ackA,2.7.2.1,293.40,293.40,146.10
* TIGR00018,286,A.prodigal-2581,4.2e-85,283.2,0.0,3,281,9,284,0.95,pantoate--beta-alanine ligase,equivalog,panC,6.3.2.1,212.75,212.75,77.60
* TIGR00019,359,A.prodigal-2763,1.1e-160,532.6,9.8,6,357,1,353,0.99,peptide chain release factor 1,equivalog,prfA,,423.25,423.25,330.00
* TIGR00019,316,A.prodigal-3715,6.7e-134,444.4,0.1,3,318,2,316,0.98,peptide chain release factor 1,equivalog,prfA,,423.25,423.25,330.00
* TIGR00030,66,A.prodigal-1303,6.7e-18,62.4,4.8,1,55,3,57,0.96,ribosomal protein S21,equivalog,rpsU,,28.95,28.95,24.50
* ... MILLIONS of lines like above!

## The Query

The query of the CSV file is to look for the existance of 10 specific TIGRFAM markers and which soil sequences "hit" those 10 markers and group the output by TIGRFAM name and then sequence name. The command line version would look something like:
 
* egrep "^TIGR00392|^TIGR00396|^TIGR00435|^TIGR01425|^TIGR00422|^TIGR00064|^TIGR00092|^TIGR00329|^TIGR03723|^TIGR00456|^TIGR00414|^TIGR00468" tigrfam.csv | sort -t ',' -k1,1 -k3,3

The output would be the lines from the tigrfam.csv file sorted by TIGRFAM and sequence name.

### What's Missing in the data that the Use Case needs to provide?

If we had the DNA sequence for SEQ_NAME field at the end of each line in the tigrfam.csv file, we could modify the egrep command above to pipe the output to a script that created a FASTA file which would be a very simple script to write.

Lee Ann wants a FASTA file with all the sequences for each line of output in the following format:

* >SEQ_NAME The_line_of_output_in_the_csv_to_show_why_this_sequence_matched_the_query
* The_actual_DNA_sequence_of_SEQ_NAME

The script would be easily able to read each line and produce the FASTA output format.

## Ingest Data into Accumulo:

To get this data into Accumulo for us to write a query we would need an accumulo table with the following structure:

* ROW_ID
* COLUMN_FAMILY - HMM_DOMAIN_INFO
*   HMM_DOMAIN_INFO_QUALIFIER -  QUERY_NAME
*   HMM_DOMAIN_INFO_QUALIFIER -  HMM_LENGTH
*   HMM_DOMAIN_INFO_QUALIFIER -  SEQ_NAME
*   HMM_DOMAIN_INFO_QUALIFIER -  DOMAIN_i_evalue
*   HMM_DOMAIN_INFO_QUALIFIER -  DOMAIN_bitscore
*   HMM_DOMAIN_INFO_QUALIFIER -  DOMAIN_bias
*   HMM_DOMAIN_INFO_QUALIFIER -  HMM_from
*   HMM_DOMAIN_INFO_QUALIFIER -  HMM_to
*   HMM_DOMAIN_INFO_QUALIFIER -  QUERY_from
*   HMM_DOMAIN_INFO_QUALIFIER -  QUERY_to
*   HMM_DOMAIN_INFO_QUALIFIER -  POSTERIOR_PROBABILITY

* COLUMN_FAMILY - HMM_METADATA
*   HMM_METADATA_QUALIFIER -  DESCRIPTION
*   HMM_METADATA_QUALIFIER -  FAMILY_TYPE
*   HMM_METADATA_QUALIFIER -  GENE
*   HMM_METADATA_QUALIFIER -  ENZYME_COMMISSION

* COLUMN_FAMILY - HMM_CUTOFFS
*   HMM_CUTOFFS_QUALIFIER -  DOMAIN_GA
*   HMM_CUTOFFS_QUALIFIER -  DOMAIN_TC
*   HMM_CUTOFFS_QUALIFIER -  DOMAIN_NC

* VALUE
*   DNA_SEQUENCE_OF_HMM_DOMAIN_INFO_QUALIFIER_FOR_SEQ_NAME

# The MapReduce Job for Scanning Accumulo:

The Java Map code would just farm out the queries to look for rows with the TIGRFAM names and convert the output to FASTA sequences in the correct format and the Java Reduce code would just concatenate all the FASTA sequences into an output file/stream to deliver to the user.
