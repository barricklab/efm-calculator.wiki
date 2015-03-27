# What is the EFM Calculator? #
This page is a work in progress.
# Submitting a Sequence #
_Coming soon._
# Interpreting Results #
The results page is split into three sections, the RIP Score, the Results Viewer, and the Results Table.
## RIP Score ##
The Relative Instability Prediction (RIP) score predicts the overall mutational stability of device sequence. A higher score means the sequence is less stable and a lower score means that it is more stable. The RIP score is the sum of the predicted mutation rates for RMDs, SSRs, and BPSs, divided by the mutation rate of BPSs. 
## Results Viewer ##
The Results Viewer is a visual representation of the sequence and the scale on the top is in nucleotides. The Results Viewer displays annotated regions, BioBrick part numbers (if applicable), sequence length, RMDs, and SSRs. The bar on the left controls the zoom level, and once zoomed in, the Results Viewer scrolls left and right.
### Annotated Regions, BioBrick Part Numbers, and Sequence Length ###
If the user submits a file format with annotations (GenBank or BioBrick XML), the first one or two columns will show those annotations, also referred to as features. Hover your mouse over any of those colored regions and the name of that feature will be displayed. The blue bar shows the length of the whole sequence.
### Repeat Mediated Deletions ###
Repeated Mediated Deletions are represented as sets of block arrows connected by a straight line. They are color coded based on predicted recombination rate. Red indicates a higher predicted rate, and yellow indicates a lower rate. The region connected by a line between block arrows shows the portion of the sequence that is likely to be deleted by recombination. Hovering over an RMD shows its predicted recombination rate.
### Simple Sequence Repeats ###
Simple Sequence Repeats are represented as small rectangles. They are also color coded with the same scale that is used for Repeat Mediated Deletions. Click on an individual SSR to zoom in to the nucleotide level and see the actual series of nucleotides. Hovering over an SSR also shows the individual nucleotides.

## The Results Table ##
The Results Table shows the same information about RMDs and SSRs as the Results Viewer, but in a more precise tabular format. It is divided into the following fields:
### Location ###
### Length ###
### Count ###
### Type ###
### Rate ###
### Export as CSV ###

