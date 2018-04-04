WORK IN PROGRESS

This page details the generation of the cache files VAGrENT uses to speed up annotation processing, this was written in relation to release v3.3.2

These comprise of the cache file itself which contains the indexable transcript and exon coordinate data and meta data, and a fasta file of the transcript sequences.

There are 3 generation scripts, 

* Admin_EnsemblReferenceFileGenerator.pl - main wrapper script
* Admin_EnsemblTranscriptFilter.pl - tool for filtering transcripts
* Admin_CacheFileBuilder.pl - cache file generator

### Admin_EnsemblReferenceFileGenerator.pl

This is the main generation script and should be the only one needed under standard usage.


 


