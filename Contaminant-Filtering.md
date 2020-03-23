### Rationale

The inclusion of non-target sequences when using ISSRseq should be assumed. The `ISSRseq_FilterContaminants` bash script removes reads from common plant fungal pathogens, mycorrhizae, and humans. Filtering at the level of read rather than assembled locus, minimizes downstream runtime, resource requirements, and non-target locus assembly. 

### Dependencies

### ISSRseq_FilterContamination Usage