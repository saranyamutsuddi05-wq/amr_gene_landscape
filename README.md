# amr_gene_landscape
# Acquired resistance genes in wastewater vs clinical *Klebsiella pneumoniae* genomes

A comparison of antimicrobial resistance (AMR) gene content between public wastewater and clinical isolates of the *Klebsiella pneumoniae* group, using NCBI Pathogen Detection data, with controls for clonal sampling, geography and group size.

## Motivation

My B.Tech thesis characterised AMR in Enterobacteriaceae isolated from airport wastewater and identified predominant species by 16S rRNA sequencing; 53% were MDR, with tetA (70%), blaSHV and blaTEM (60% each), and blaNDM (40%) detected by PCR among 10 tested isolates, followed by sequence, phylogenetic and resistance-gene analysis. This project asks a related public-data question: how does the resistance gene content of wastewater isolates compare with that of clinical isolates of the same group, and which differences survive controls for sampling bias?

## Data

| | Wastewater | Clinical |
|---|---|---|
| Source | NCBI Pathogen Detection, Isolates Browser | same |
| Filters | Organism group: *Klebsiella pneumoniae*; Isolation source: environmental, wastewater  | Organism group: *Klebsiella pneumoniae*; Isolation type: clinical |
| Downloaded | [01/11/2026] | [01/11/2026] |
| Rows downloaded | 281 | 655 |
| After one-per-SNP-cluster filter | 256 | 296 |

AMR calls are the "AMR genotypes" column of the table (computed by NCBI with AMRFinderPlus). Partial or truncated hits were dropped; point mutations were kept. The tables have no phenotype (AST) data, so everything here is genotype-based.

## Method

1. Genes were parsed per isolate into a presence/absence matrix.
2. **Clonal control:** one random isolate per SNP cluster was kept (isolates with no cluster were all kept).
3. **Intrinsic genes removed:** genes found in nearly all *K. pneumoniae* (`oqxA`, `oqxB`, `fosA`, `emrD`, `blaSHV`, `blaSHV-1`, `blaOKP-*`, `blaLEN-*`).
4. Genes were assigned to drug classes by name-based rules.
5. Groups were compared gene by gene and class by class with Fisher's exact test and Benjamini-Hochberg correction (q < 0.05). Co-occurrence of common genes was tested the same way.
6. Resistance profiles were visualised with a clustered heatmap (Jaccard distance) and PCA.
7. Three runs: **default** (all locations), **USA only** (both groups restricted to US isolates) and **balanced** (equal-sized random samples of 256 isolates per group).

## Results

### Overview (default run)
After filtering, 552 isolates carried 321 distinct genes or mutations; 13 had none. 51% of isolates carried genes for three or more drug classes (a genotype-based count, not a phenotype), with a median of 5 genes per isolate.

### Drug classes
Percent of isolates carrying at least one gene in the class (clinical / wastewater):

| Drug class | Default (296 / 256) | USA only (167 / 199) | Balanced (256 / 256) |
|---|---|---|---|
| Aminoglycoside | 69 / 23 | 59 / 12 | 68 / 23 |
| Trimethoprim | 65 / 21 | 57 / 10 | 64 / 21 |
| Sulfonamide | 62 / 20 | 51 / 10 | 61 / 20 |
| β-lactam | 88 / 53 | 81 / 46 | 88 / 53 |
| Quinolone* | 85 / 55 | 85 / 51 | 83 / 55 |
| Phenicol | 34 / 7 | 28 / 3 | 34 / 7 |
| Macrolide | 28 / 7 | 20 / 1 | 27 / 7 |
| Tetracycline | 29 / 12 | 20 / 9 | 27 / 12 |
| Rifamycin | 16 / 5 | 6 / 1 | 16 / 5 |
| Fosfomycin | 8 / 9 (n.s.) | 6 / 10 (n.s.) | 8 / 9 (n.s.) |
| Colistin | 0 / 2 (q = 0.025) | 0 / 2 (n.s.) | 0 / 2 (n.s.) |

All classes except fosfomycin and colistin differed significantly (q < 0.05) in all three runs. The colistin difference rests on five wastewater isolates and no clinical ones and is not robust. *Includes `gyrA`/`parC`/`oqxR` mutations, counted by gene name.

### Genes
136 genes were tested in the default run (78 significant), 94 in the USA-only run (53 significant) and 133 in the balanced run (76 significant). The same genes led all three runs:
- **More frequent in clinical isolates:** `parC_S80I` and `gyrA_S83I` (about 46% and 35% vs 4% and 3% in the default run), `blaTEM-1`, `blaKPC-3`, `blaCTX-M-15`, `blaOXA-1`, `sul1`, `sul2`, `dfrA14`, `aph(3'')-Ib`, `aph(6)-Id`, `aac(6')-Ib-cr5`, `mph(A)` and `mrx(A)`.
- **More frequent in wastewater isolates:** `oqxR_D95E`, `acrR_Y114F` and `acrR_V165I`. These are point mutations in efflux-pump regulators. They co-occur tightly and may mark particular lineages (or other *Klebsiella* species) more than resistance itself.

### Co-occurrence
780 pairs of common genes were tested in the default run, and 377 were positively associated. The strongest pairs are consistent with known linkage: `mph(A)`/`mrx(A)` (Jaccard 0.97), `aph(6)-Id`/`aph(3'')-Ib` (0.96), `aac(6')-Ib-cr5`/`blaOXA-1` (0.75), `parC_S80I`/`gyrA_S83I` (0.73) and `blaNDM-5`/`ble` (0.51).

### Resistance profiles
Wastewater isolates are concentrated in a tight group of low-gene-count profiles, while clinical isolates are spread widely, reflecting more varied multidrug profiles. A block of wastewater isolates shares the `acrR`/`oqxR` mutations.

![Gene differences, default run](results/default/amr_group_differences.png)
![Clustered heatmap, default run](results/default/amr_heatmap.png)

Figure captions: blue and orange swap between runs because the larger group is plotted first; check the legend.

## Limitations
- **Public data are not a random sample.** Clinical isolates in public databases tend to over-represent resistant and outbreak isolates, so "more resistance in clinical isolates" describes this dataset and not clinical vs wastewater populations in general. 
- **Species purity is unverified.** The organism group may include other *Klebsiella* species (the presence of `blaOKP`, `blaLEN` and `ampC-Kaer` suggests this). A rerun restricted by scientific name is the main planned improvement.
- **Lineage-linked point mutations** (`acrR`, `oqxR`, `ompK35/36`) may reflect lineage and not resistance.
- **`blaSHV-11` and similar chromosomal alleles** were not excluded, and their frequency differences are not interpreted.
- **Drug classes are name-based guesses.** 117 of 321 genes are unclassified ("OTHER"), and some genes are misassigned (see the table footnote), so class percentages are approximate.
- **One isolate per SNP cluster** reduces but does not remove clonal bias, and many wastewater isolates have no cluster information.
- **Genotype is not phenotype.** There are no susceptibility data.
- **Statistics are descriptive.** Isolates are not fully independent, so p-values are optimistic. Focus on effect sizes and on results that hold across all three runs.

## Reproduce
1. Open `6_amr_gene_landscape.ipynb` in Google Colab.
2. Download the two tables from the NCBI Pathogen Detection Isolates Browser using the filters above and save them as `wastewater.tsv` and `clinical.tsv`.
3. Run the notebook with the defaults. For the other runs set `LOCATION_STARTS_WITH = "USA"`, or set `BALANCE = True` in section 7b.
4. Note that NCBI updates the database continuously, so counts will differ slightly on a later download.

## Files
- `6_amr_gene_landscape.ipynb(1)`: the analysis
- `results/default/`, `results/usa/`, `results/balanced/`: figures and CSV tables from each run
- `data/`: the two input tables [wastewater.tsv], [clinical.tsv]

## Possible extensions
- Add the "Scientific name" column and rerun on *K. pneumoniae* only.
- Replace the name-based drug classes with AMRFinderPlus classes.
- Compare my own airport wastewater isolates with both groups.
- Add susceptibility (AST) data, where available, and test genotype-phenotype agreement.

## Author
[Saranya Mutsuddi], [www.linkedin.com/in/saranya-mutsuddi-908a76353]
