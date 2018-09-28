## `vg genotype`

Parameter parsing and genotyper method: https://github.com/vgteam/vg/blob/master/src/subcommand/genotype_main.cpp

genotype_svs and variant_recall methods: https://github.com/vgteam/vg/blob/master/src/variant_recall.cpp

### variant_recall
`vg genotype -V vars -F lin_ref -I insertions`

Uses alternative allele paths embedded in the graph that are connected to variant IDs (`vg construct -a`)

### Genotyper
`vg genotype -r ref_path_name -c contig_name -s sample_name`

Use graph and reads to:
- Augment graph
- Find ultrabubbles or cactus branches to determine snarls
- Generate proposals for paths through each snarl (from reads?)
- Compute affinities of each read for each proposed path through a snarl
- Compute diploid genotypes for each snarl
- Output as vcf or as native format

### genotype_svs
`vg genotype -z -G gamfi -r rstr`

Not finished?!

## `vg call`

Parameter parsing and main method: https://github.com/vgteam/vg/blob/master/src/subcommand/call_main.cpp

Support caller: https://github.com/vgteam/vg/blob/master/src/support_caller.cpp

## `vg srpe`

Parameter parsing and main method: https://github.com/vgteam/vg/blob/master/src/subcommand/srpe_main.cpp