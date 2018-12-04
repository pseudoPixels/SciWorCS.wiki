Here we present the composition and running of a simple Bioinformatics workflow using SciWorCS. 


## An Example Workflow
Different **Quality Control (QC)** tools are widely used in the field of Bioinformatics to investigate any potential problem or check the quality of the input sequence files. Such quality analysis tools are important to ensure that there are no hidden problems on the sequence files - which might be difficult to detect and recover from- at some later stages of the analysis of the sequence file.

**FastQ** is a popular sequence file containing _Nucleotide_ sequence data with associated quality scores. **FastQC** is a widely-used tool for QC report generation and analysis of FastQ sequence files. In addition to the FastQ sequence files, the tool also accepts inputs as **Sequence Alignment Map (SAM)** or **Binary Alignment Map (BAM)** formats - runs a series of tests and generates corresponding QC reports. FastQC also generates tables, graphs and HTML based permanent report for overall visualization of the QC reports.


## The Workflow Composition in SciWorCS
As SciWorCS is a collaborative SWfMSs, it uses access control techniques to manage _Read and Write_ access on the workflow components by users. Hence, you first need to get Write access for any Write access on SciWorCS workflow for any workflow component update, such as composition. Assuming you are logged in to a SciWorCS instance,you need to get Write access (e.g., turn). Click on the tools panel icon - <img src="https://github.com/pseudoPixels/SciWorCS/blob/master/docs/Images/icon.png" width="5%" title="icon"> - to get access control window as illustrated in the following image. Click on the 'Request Floor' to request write access.

<p align="center">
  <img src="https://github.com/pseudoPixels/SciWorCS/blob/master/docs/Images/getTurn.png" width="80%" title="CloneCognition">
</p>
