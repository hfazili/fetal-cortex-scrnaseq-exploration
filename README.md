# Exploring progenitor populations in a developing human neocortex atlas

Huriyah Fazili

This is an exploratory look, done in the CELLxGENE Explorer with no code, at radial glia and intermediate progenitor cells in a public single-nucleus atlas of the developing human neocortex. I did not generate or re-analyze these data, and the cell labels are the original authors'. I did it to learn how a single-cell atlas is organized and what the main progenitor populations look like.

## Dataset

- **Paper:** Wang L, Wang C, Moriano JA, Chen S, Zuo G, Cebrián-Silla A, et al. Molecular and cellular dynamics of the developing human neocortex. *Nature* 647, 169-178 (2025). DOI: [10.1038/s41586-024-08351-7](https://doi.org/10.1038/s41586-024-08351-7)
- **Data:** [CELLxGENE collection](https://cellxgene.cziscience.com/collections/ad2149fc-19c5-41de-8cfe-44710fbada73)
- **Size:** 232,328 nuclei (the Explorer calls them "cells") from 27 donors (38 samples), 10x Multiome. I only used the RNA expression view and the authors' labels.
- **Stages:** 20 stage labels, from Carnegie stage 21 to 13 years, which the authors group into five age groups (Fig. 1a of the paper): first trimester (23,857 nuclei), second trimester (69,539), third trimester (24,716), infancy (55,703) and adolescence (58,513). About 51% of nuclei are prenatal (118,112) and 49% postnatal (114,216), so this is not purely a fetal dataset.
- **Regions:** 8 tissue labels, which the authors group into three regions: General (39,706 nuclei), prefrontal cortex (111,752) and primary visual cortex (80,870).

![Cell types](images/01_cell_type_overview.png)

*Screenshot 1. All 232,328 nuclei colored by the standard cell_type label.*

## Which labels I treated as progenitors

The authors' finer labels (Subclass and Type) split the progenitors more usefully than the standard cell_type list, which only has "forebrain radial glial cell" and "neural progenitor cell".

| Author label (Subclass, then Type) | Nuclei |
|---|---|
| Radial glia, RG-vRG (ventricular) | 12,730 |
| Radial glia, RG-oRG (outer) | 2,336 |
| Radial glia, RG-tRG (truncated) | 1,596 |
| IPC-EN (intermediate progenitors, excitatory neuron lineage) | 9,058 |
| IPC-Glia (intermediate progenitors, glial lineage) | 1,551 |
| **Total used** | **27,271** |

These follow the authors' labels. Fig. 1b of the paper groups IPC-EN with the excitatory lineage and IPC-glia with the macroglial lineage. Later in the paper, the authors show in culture that the IPC-glia population gives rise to astrocytes, oligodendrocyte precursor cells and interneuron-lineage cells, and rename it Tri-IPC (tripotential intermediate progenitor). The Explorer still uses the label IPC-Glia. The abstract also reports that most glioblastoma cells resemble Tri-IPCs at the transcriptomic level.

The authors' broader "Progenitor" class (39,376 nuclei) also includes oligodendrocyte precursor cells (12,105). I left those out, because they are glial precursors and not cortical neural stem cells.

![Subclass](images/02_subclass_overview.png)

*Screenshot 2. Colored by the authors' Subclass label.*

![Type](images/03_type_labels.png)

*Screenshot 3. Colored by the authors' Type label, with the radial glia and IPC types in the legend.*

## Marker genes in the progenitor types

In the progenitor screenshots below, from PAX6 to the HOPX comparison, I selected only the five types above. The count at the top left of each screenshot reads 27271 of 232328 cells. Selected nuclei are drawn larger, and the rest appear as small dots. Most nuclei show zero for any given gene, which is normal for single-nucleus data, so the signal is the enrichment and not full coverage. The patterns for PAX6 and EOMES agree with the dot plot in Fig. 1e of the paper, where PAX6 is highest in the radial glia types and EOMES in IPC-EN.

**PAX6** is strongest across the broad upper-right end of the progenitor arm.

![PAX6](images/06_PAX6_progenitors.png)

**EOMES** marks a narrow band in the middle of the arm, consistent with intermediate progenitors.

![EOMES](images/07_EOMES_progenitors.png)

**MKI67 and TOP2A** are enriched in the upper part of the arm, which fits dividing cells. Both also show a small group in the right-hand cluster that I have not identified.

![MKI67](images/08_MKI67_progenitors.png)

![TOP2A](images/09_TOP2A_progenitors.png)

**HOPX** is sparse and concentrated at the upper-right tip of the arm. There is also a separate patch of HOPX-positive nuclei in the upper-left neuron cluster. Those are not progenitors, and I did not look into what they are.

![HOPX](images/10_HOPX_progenitors.png)

I compared RG-vRG only (12,730 nuclei) with RG-oRG only (2,336 nuclei) for HOPX. By eye I could not see a clear difference, so I make no claim about it.

![HOPX vRG](images/11_HOPX_vRG_only.png)

![HOPX oRG](images/12_HOPX_oRG_only.png)

**Controls.** NEUROD2 (excitatory neurons) and GAD1 (inhibitory neurons) light up their own clusters and not the progenitor arm.

![NEUROD2](images/13_NEUROD2_control.png)

![GAD1](images/14_GAD1_control.png)

## Development stage

Screenshot 4 shows the stage legend for all nuclei. The Explorer's labels count weeks post-fertilization, while the paper reports gestational weeks, which run about two weeks later. Screenshot 5 shows the 27,271 progenitor-type nuclei colored by stage. By eye they are mostly pink to red, which the legend places at the 13th to 16th week post-fertilization stages, inside the authors' second trimester group, with a few earlier- and later-stage nuclei at the edges. The paper's own Fig. 1c, colored by trimester, shows the same arm mostly in first- and second-trimester colors. I did not quantify this.

![Stage legend](images/04_development_stage_legend.png)

*Screenshot 4. All nuclei colored by development stage, with the legend.*

![Stage in progenitors](images/05_stage_in_progenitors.png)

*Screenshot 5. The 27,271 radial glia and IPC nuclei colored by development stage.*

## Limitations

- This is visual and qualitative. There are no statistics.
- The labels are the authors'. I did not re-annotate or check them.
- Donor and stage are confounded for many stages. For example, the 16th week post-fertilization stage is a single donor (14,767 nuclei) and the 5-month stage is a single donor (15,487 nuclei), so age differences cannot be separated from donor differences.
- The HOPX comparison between oRG and vRG is inconclusive.
- I used the Explorer's display only and did not download the data.

## How to reproduce

1. Open the CELLxGENE collection above, open the dataset and click Explore.
2. In the Type category, untick the header box, then tick RG-vRG, RG-oRG, RG-tRG, IPC-EN and IPC-Glia. Leave every other category fully ticked.
3. Check that the top-left count reads 27271 of 232328 cells.
4. Add genes in the right-hand panel and click the drop icon next to a gene to color the UMAP by it.

## Credits

Data and cell labels belong to the authors of the paper above. Screenshots are from CZ CELLxGENE Discover. Any mistakes in interpretation are mine.
