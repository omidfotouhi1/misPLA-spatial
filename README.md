# misPLA 6-plex analysis: CML patient (SP098) and healthy PBMC

Analysis code for the single-cell multiplexed in situ PLA (misPLA) data in Löf et al.
It produces the panels of Figure 7 and Supplementary Figure 7 and the tables behind them.

## Contents

- `misPLA_6plex_analysis.ipynb`: the whole analysis, run from top to bottom.
- `data/dots_per_cell_aggregated_all_tiles.csv.gz`: dots per cell, one row per cell and
  interaction, for the cells with at least one dot.
- `data/total_number_of_cells.csv`: number of segmented cells per tile, used to count the
  cells with zero dots.
- `output/`: figure panels (SVG, PDF and PNG) and result tables (CSV) written by the notebook.

## Where the input data come from

The two input tables were produced from the microscopy images by an image-analysis pipeline.
Each image was divided into a 10 x 10 grid of tiles. Nuclei were segmented in the DAPI channel
with Cellpose (Cellpose-SAM model), and cell areas were approximated by expanding each nucleus
by 12 pixels with watershed separation between neighbouring cells. PLA dots were detected in each
of the six interaction channels with Big-FISH, using a spot radius of 2 pixels and a fixed,
manually set intensity threshold per channel, and each dot was assigned to the cell it fell in.

## How to run

Tested with Python 3.14.10.

```
pip install -r requirements.txt
jupyter lab misPLA_6plex_analysis.ipynb
```

The `.csv.gz` file is read directly; there is no need to unzip it.

## What the notebook does

1. Loads and checks the two input tables.
2. Mean dots per cell for every sample (individual, replicate, treatment, interaction),
   zero-dot cells included.
3. Replicate reproducibility of the mean dots per cell (A1 against A2).
4. Principal component analysis (scree plot, scores, loadings).
5. log2 fold change against DMSO per individual (heatmap).
6. log2 fold change against DMSO in each replicate (clustered heatmap) and a permutation
   test of the agreement between the replicates.
7. Single-cell Mann-Whitney U test, each TKI against DMSO, in SP098 and PBMC.
8. Effect of adding the BCL2 inhibitor to each TKI, in SP098 and PBMC.
9. Single-cell views: cumulative distributions and the split of the change in mean dots
   per cell into fraction of positive cells and dots per positive cell.
10. Check: all 100 tiles of each image are used; the 60 central tiles give nearly the same results.


## Citation

If you use this code, please cite Löf et al. 
