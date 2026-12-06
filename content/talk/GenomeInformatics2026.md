+++
date = "2026-12-04T00:00:00"
title = "Pangenomes for Disease Genomics"
abstract = "Pangenome graphs have been proposed as an improved reference for genomic studies and are showing promising results. A pangenome graph represents multiple genomes using nodes for sequence, edges for adjacency, and paths for haplotypes. Variants form bubbles (or snarls) that can be nested within each other. I will present two ongoing efforts to use pangenomes for disease genomics: 1) STOAT, a new tool to perform (pan)Genome-Wide Association Studies, 2) Parakit, a tool that represents a complex locus associated with a rare diseases using a local collapsed pangenome. With pangenomes, we can now genotype common complex variants, such as structural variants, more accurately from sequencing data in large cohorts. However, for downstream analysis, the current approach is still to project those genotypes back to the linear reference genome, and manipulate alleles spelled, for better or for worse, relative to that reference genome. To benefit from the pangenome graph representation further, we propose to perform association tests on each variant site in the pangenome graph. We present a new tool, STOAT, for Snarl Tree Orchestrated Association Tests, which uses the variant decomposition of the pangenome graph, extract genotypes, and perform an association test. In practice, the genotype information comes either from the haplotypes embedded in the pangenome, or from samples with high-throughput sequencing data that have been analyzed with our pangenomic pipeline. We benchmark our tool with simulations and applied it to real datasets looking for expression QTLs with the human pangenome, or trait association in various organisms (plants, insect, cattle). We show that this approach can better test association between a phenotype and complex variants, and integrate nested variants like SNPs and indels within non-reference sequences. For rare disease, we use a local pangenome to represent the RCCX locus, which hosts CYP21A2, a gene associated with congenital adrenal hyperplasia. In contrast to the linear reference genome, all paralogous modules, typically between one and three per haplotype, are collapsed into one pangenomic locus. Sequencing reads can then be aligned uniquely which helps identifying signs of pathogenic variants. Parakit is a toolkit to construct the RCCX pangenome from hundreds of haplotype-resolved assemblies, aligns long sequencing reads, and characterize the potential gene conversions or fusions that could cause congenital adrenal hyperplasia. Parakit looks at the read coverage, per-read alignment profile, and attempts to reconstruct the complete diplotype of the patient."
abstract_short = ""
event = "Genome Informatics"
event_url = "https://coursesandconferences.wellcomeconnectingscience.org/event/genome-informatics-20261202/"
location = "Wellcome Genome Campus, Hinxton, UK"
selected = false
math = true
url_pdf = "slides/2026-monlong-genome-informatics.pdf"
url_video = ""
# Optional featured image (relative to `static/img/` folder).
[header]
image = "headers/hinxton-hall-conference-centre.webp"
# caption = "My caption :smile:"
+++

test
