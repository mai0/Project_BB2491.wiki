# Answers in our questions
## ''You'll come to learn a great deal if you study the Insignificant in depth, Elytis''


We received an answer from Lars:

11. . Will we be assembling the complete genome? We obviously think not, therefore, will our data be a subset? And do we assemble everything (nuclear, mitoch., chlor.) and then extract contigs specific to chloroplasts?

Complete? We will see how it goes, right? Although the target is a complete genome, it is often that case that one has to accept a set of contigs and scaffolds as output. If those are good enough, a final finishing-project can be attempted, in which you go back to the lab and laboriously sequence the regions adjacent to your contigs.

You will get a lane of illumina reads containing shotgun sequencing data containing nuclear+mito+cp reads. But, the cp DNA is so much more abundant that anything you assemble will most likely be cp contigs. However, this is something you have to consider in your quality control work.

Can you find information about the cp abundance?


1.  We were considering SOAPdenovo, Newbler, or Velvet as possible assemblers and are on UPPMAX and seem suitable for our data. Are these good choices and do you have a suggestion? Also, should consider using multiple and comparing them or is that a lot of work?

Newbler is an old assembler, primarily for 454 reads, so not an interesting option. Velvet is also a bit old. SOAP is probably a good alternative, as is ABySS. Start with one or two assemblers and see where it takes you!


1.  Will we be using mummer for extracting cp contigs from the assembly?

That might work. How would you use it?
