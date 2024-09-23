**Genetic material in bacteria**

* Most bacteria have a single chromosome, but some have more. For example, Agrobacterium tumefaciens has one linear and one circular chromosome, and some species of Brucella have two circular chromosomes.

* Bacterial chromosomes are 2-8 megabases (Mb) in size, which is more than 1mm long if stretched out. 

* Bacterial chromosomes are circular, double-stranded DNA located in the cytoplasm in a structure called the *nucleoid*.

**Plasmids**

* Bacteria also contain small circular DNA molecules called plasmids. Plasmids are not chromosomes. Plasmids carry genes that can help bacteria to adapt to new environments and stresses. They also carry genes that make bacteria resistant to antibiotics. Hence, plasmids are key for evolution and adaptation. 

* Plasmids are known to vary from 5 to 500kb in size, although plasmids as small as 2kb to as large as 1Mb in size have been reported. [Source](https://journals.asm.org/doi/10.1128/mbio.02899-18#:~:text=Plasmids%20are%20known%20to%20vary,%2C%206\)%20have%20been%20reported.)
 
![image](https://github.com/user-attachments/assets/9563bbb2-ca10-4d51-99b8-30f8ba9b6660)

**Bacterial genome sequencing**

* Dominant sequencing technologies for bacterial genomes include Illumina, for short high-quality reads, and Oxford Nanopore technology (ONT) for long reads, but with high error rates. 

* Illumina performs sequencing by synthesis. ONT performs translocation through a biological pore.

* Illumina can use single or paired (both sides) *adaptor molecules* attached to DNA fragment (inserts) ends.

**Bacterial genome assembly**

The main techniques include
* Reference-based assembly: Uses a reference genome to map fragment reads against. 
* De Novo assembly: A combination of computational techniques are employed to model a genome. 

These include read alignment, to construct sequence segments called contigs from collapsing reads with overlapping regions into a single sequence. Then, contigs are arranged into scaffolds, which are longer stretches of sequence. Gaps between contigs can be filled in with extra sequencing or prediction of missing regions. After this, we get a draft genome, which can be used for error correction or polishing. This can be done by realigning raw reads to the draft genome and making corrections for small errors, such as miscalled bases. 
  
![image](https://github.com/user-attachments/assets/79b62df1-d9bd-4161-8bd3-ee4c11401e3f)

[Source](https://bioinformaticamente.com/2020/12/16/assembly-of-reads/)
