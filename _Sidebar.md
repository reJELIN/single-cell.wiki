<img src="https://github.com/gustaveroussy/single-cell/blob/master/images/wiki_sidebar.png" width="250" title="wiki_sidebar" align="left" />

<br>

---

[**Home**](https://github.com/gustaveroussy/single-cell/wiki/Home)

[**Resources of the Theory of single cell RNA-seq**](https://github.com/gustaveroussy/single-cell/wiki/Theory-of-single-cell-RNA-seq)

<details>
<summary><b>v1.3</b></summary>

<details>
      <summary><b>Pipeline details</b></summary>

  * [Pipeline Phylosophy](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Pipeline-philosophy#pipeline-philosophy)
    * [Names of samples](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Pipeline-philosophy#names-of-samples)
  * [Steps for Individual analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details)
    * [Alignment_countTable_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#alignment_counttable_ge)
    * [Droplets_QC_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#droplets_qc_ge)
    * [Filtering_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#filtering_ge)
    * [Norm_DimRed_Eval_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#norm_dimred_eval_ge)
    * [Clust_Markers_Annot_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#clust_markers_annot_ge)
    * [Alignment_countTable_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#alignment_counttable_adt)
    * [Adding_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#adding_adt)
    * [Alignment_annotations_TCR_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#alignment_annotations_tcr_bcr)
    * [Adding_TCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#adding_tcr)
    * [Adding_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#adding_bcr)
  * [Steps for Integrated analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#integrated-analysis)
    * [Int_Norm_DimRed_Eval_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#int_norm_dimred_eval_ge)
    * [Int_Clust_Markers_Annot_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#int_clust_markers_annot_ge)
    * [Int_Adding_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#int_adding_adt)
    * [Int_Adding_TCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#int_adding_tcr)
    * [Int_Adding_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#int_adding_bcr)
  * [Steps for Grouped analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#grouped-analysis)
    * [Grp_Norm_DimRed_Eval_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#grp_norm_dimred_eval_ge)
    * [Grp_Clust_Markers_Annot_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#grp_clust_markers_annot_ge)
    * [Grp_Adding_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#grp_adding_adt)
    * [Grp_Adding_TCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#grp_adding_tcr)
    * [Grp_Adding_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#grp_adding_bcr)
  * [Steps for results Visualization](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#visualization)
    * [Cerebro](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Steps-details#cerebro)
</details>

<details>
   <summary><b>Installation</b></summary>

  * [Flamingo](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Installation#installation-on-flamingo-the-grs-computing-cluster)  
  * [Local](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Installation#manual-installation-on-your-local-machine)
</details>


<details>
   <summary><b>Usage</b></summary>

  * [Flamingo](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Usage#usage-on-flamingo-the-grs-computing-cluster)
  * [Local](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Usage#usage-on-your-local-machine)
  * [Cerebro Visualization](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Usage#see-results-on-cerebro-application)
</details>

<details>
   <summary><b>Configuration</b></summary>

  * [Parameter file](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file)
    * [Steps](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#1-steps-choose-the-steps-to-run)
    * [Alignment_countTable_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#alignment_counttable_ge)
    * [Droplets_QC_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#droplets_qc_ge)
    * [Filtering_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#filtering_ge)
    * [Norm_DimRed_Eval_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#norm_dimred_eval_ge)
    * [Clust_Markers_Annot_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#clust_markers_annot_ge)
    * [Cerebro](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#cerebro)
    * [Alignment_countTable_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#alignment_counttable_adt)
    * [Adding_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#adding_adt)
    * [Alignment_annotations_TCR_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#alignment_annotations_tcr_bcr)
    * [Adding_TCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#adding_tcr)
    * [Adding_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#adding_bcr)
    * [Int_Norm_DimRed_Eval_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#int_norm_dimred_eval_ge)
    * [Int_Clust_Markers_Annot_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#int_clust_markers_annot_ge)
    * [Int_Adding_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#int_adding_adt)
    * [Int_Adding_TCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#int_adding_tcr)
    * [Int_Adding_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#int_adding_bcr)
    * [Grp_Norm_DimRed_Eval_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#grp_norm_dimred_eval_ge)
    * [Grp_Clust_Markers_Annot_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#grp_clust_markers_annot_ge)
    * [Grp_Adding_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#grp_adding_adt)
    * [Grp_Adding_TCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#grp_adding_tcr)
    * [Grp_Adding_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Parameter-file#grp_adding_bcr)
  * [Additional files](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Additional-files)
    * [Markfile](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Additional-files#1-the-markfile-for-clust_markers_annot_ge-step)
    * [Custom references](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Additional-files#2-the-custom-references-for-clust_markers_annot_ge-int_clust_markers_annot_ge-and-grp_clust_markers_annot_ge-steps)
    * [Metadata file](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Additional-files#2-the-metadata-for-all-gene-expression-_ge-steps)
</details>


<details>
   <summary><b>Results help</b></summary>

  * [Arborescence of all results](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Arborescence-of-all-results)
    * [Analysis of individual samples](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Arborescence-of-all-results#analysis-of-individual-samples)
    * [Analysis of integrated/grouped samples](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Arborescence-of-all-results#analysis-of-integratedgrouped-samples)
  * [Observations and weird results](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Observations-and-weird-results)
    * [Not a threshold by emptyDrops](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Observations-and-weird-results#not-a-threshold-by-emptydrops)
    * [Large and small cells into the same sample](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Observations-and-weird-results#large-and-small-cells-into-the-same-sample)
    * [emptyDrops does't work well](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Observations-and-weird-results#emptydrops-doest-work-well)
    * [More than 15% mitochondrial RNA while I filtered them out at 15%](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Observations-and-weird-results#there-are-cells-left-with-more-than-15-mitochondrial-rna-while-i-filtered-them-out-at-15-also-works-for-ribosomal-rna-mechanical-stress-rna-number-of-transcripts-and-number-of-genes)
    * [Impact of empty droplets on umap](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Observations-and-weird-results#impact-of-empty-droplets-on-umap)
    * [Choose the right number of dimensions](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Observations-and-weird-results#choose-the-right-number-of-dimensions)
    * [Be careful with the colors, they are sometimes misleading](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Observations-and-weird-results#be-careful-with-the-colors-they-are-sometimes-misleading)
    * [Impact of bias correction on umap](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Observations-and-weird-results#impact-of-bias-correction-on-umap)

</details>

<details>
   <summary><b>Complete Examples of school cases</b></summary>
<br>
  <b>Individual analysis : </b><br>
  <b>1 sample (scRNA-seq + ADT + TCR + BCR)</b>

  * [The dataset](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Individual-Analysis-for-a-school-case#the-dataset)
  * [Preparation of the analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Individual-Analysis-for-a-school-case#preparation-of-the-analysis)
    * [Make the ADT reference index](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Individual-Analysis-for-a-school-case#make-the-adt-reference-index)
    * [Make the Markfile](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Individual-Analysis-for-a-school-case#make-the-markfile-additional-files)
  * [Make the analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Individual-Analysis-for-a-school-case#make-the-analysis)
    * [Alignments and Droplets Quality](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Individual-Analysis-for-a-school-case#1--make-the-configuration-parameter-file)
    * [Filtering and Identification of Doublets](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Individual-Analysis-for-a-school-case#2--make-the-configuration-parameter-file)
    * [Normalization, Dimension Reduction, Biases and Clustering Evaluation](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Individual-Analysis-for-a-school-case#3--make-the-configuration-parameter-file)
    * [Clustering, Marker Genes, Annotation, ADT, TCR, BCR and Cerebro](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Individual-Analysis-for-a-school-case#5--make-the-configuration-parameter-file)
<br>
  <b>Grouped/Integrated analysis : </b><br>
  <b>2 samples (scRNA-seq + ADT + TCR + BCR)</b>

  * [The datasets](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Integrated-Analysis-for-a-school-case#the-datasets)
  * [Preparation of the analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Integrated-Analysis-for-a-school-case#preparation-of-the-analysis)
    * [Make the ADT reference index](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Individual-Analysis-for-a-school-case#make-the-adt-reference-index)
    * [Make the Markfile](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Integrated-Analysis-for-a-school-case#make-the-markfile-additional-files)
  * [General information](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Integrated-or-Grouped-Analysis-for-a-school-case#general-information)
  * [Make the integrated analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Integrated-Analysis-for-a-school-case)
    * [Integration, Normalization, Dimension Reduction, Biases and Clustering Evaluation](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Integrated-Analysis-for-a-school-case#1--make-the-configuration-parameter-file)
    * [Clustering, Marker Genes, Annotation, ADT, TCR, BCR and Cerebro](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Integrated-Analysis-for-a-school-case#2--make-the-configuration-parameter-file)
  * [Make the grouped analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Grouped-Analysis-for-a-school-case)
    * [Merge, Normalization, Dimension Reduction, Biases and Clustering Evaluation](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Grouped-Analysis-for-a-school-case#1--make-the-configuration-parameter-file)
    * [Clustering, Marker Genes, Annotation, ADT, TCR, BCR and Cerebro](https://github.com/gustaveroussy/single-cell/wiki/v1.3_Example-of-results-of-Grouped-Analysis-for-a-school-case#2--make-the-configuration-parameter-file)

</details>

</details>




<details>
<summary><b>v1.3.1</b></summary>

<details>
      <summary><b>Pipeline details</b></summary>

  * [Pipeline Phylosophy](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Pipeline-philosophy#pipeline-philosophy)
    * [Names of samples](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Pipeline-philosophy#names-of-samples)
  * [Steps for Individual analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details)
    * [Alignment_countTable_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#alignment_counttable_ge)
    * [Droplets_QC_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#droplets_qc_ge)
    * [Filtering_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#filtering_ge)
    * [Norm_DimRed_Eval_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#norm_dimred_eval_ge)
    * [Clust_Markers_Annot_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#clust_markers_annot_ge)
    * [Alignment_countTable_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#alignment_counttable_adt)
    * [Adding_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#adding_adt)
    * [Alignment_annotations_TCR_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#alignment_annotations_tcr_bcr)
    * [Adding_TCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#adding_tcr)
    * [Adding_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#adding_bcr)
  * [Steps for Integrated analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#integrated-analysis)
    * [Int_Norm_DimRed_Eval_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#int_norm_dimred_eval_ge)
    * [Int_Clust_Markers_Annot_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#int_clust_markers_annot_ge)
    * [Int_Adding_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#int_adding_adt)
    * [Int_Adding_TCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#int_adding_tcr)
    * [Int_Adding_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#int_adding_bcr)
  * [Steps for Grouped analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#grouped-analysis)
    * [Grp_Norm_DimRed_Eval_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#grp_norm_dimred_eval_ge)
    * [Grp_Clust_Markers_Annot_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#grp_clust_markers_annot_ge)
    * [Grp_Adding_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#grp_adding_adt)
    * [Grp_Adding_TCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#grp_adding_tcr)
    * [Grp_Adding_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#grp_adding_bcr)
  * [Steps for results Visualization](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#visualization)
    * [Cerebro](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Steps-details#cerebro)
</details>

<details>
   <summary><b>Installation</b></summary>

  * [Flamingo](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Installation#installation-on-flamingo-the-grs-computing-cluster)  
  * [Local](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Installation#manual-installation-on-your-local-machine)
</details>


<details>
   <summary><b>Usage</b></summary>

  * [Flamingo](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Usage#usage-on-flamingo-the-grs-computing-cluster)
  * [Local](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Usage#usage-on-your-local-machine)
  * [Cerebro Visualization](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Usage#see-results-on-cerebro-application)
</details>

<details>
   <summary><b>Configuration</b></summary>

  * [Parameter file](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file)
    * [Steps](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#1-steps-choose-the-steps-to-run)
    * [Alignment_countTable_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#alignment_counttable_ge)
    * [Droplets_QC_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#droplets_qc_ge)
    * [Filtering_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#filtering_ge)
    * [Norm_DimRed_Eval_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#norm_dimred_eval_ge)
    * [Clust_Markers_Annot_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#clust_markers_annot_ge)
    * [Cerebro](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#cerebro)
    * [Alignment_countTable_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#alignment_counttable_adt)
    * [Adding_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#adding_adt)
    * [Alignment_annotations_TCR_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#alignment_annotations_tcr_bcr)
    * [Adding_TCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#adding_tcr)
    * [Adding_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#adding_bcr)
    * [Int_Norm_DimRed_Eval_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#int_norm_dimred_eval_ge)
    * [Int_Clust_Markers_Annot_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#int_clust_markers_annot_ge)
    * [Int_Adding_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#int_adding_adt)
    * [Int_Adding_TCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#int_adding_tcr)
    * [Int_Adding_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#int_adding_bcr)
    * [Grp_Norm_DimRed_Eval_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#grp_norm_dimred_eval_ge)
    * [Grp_Clust_Markers_Annot_GE](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#grp_clust_markers_annot_ge)
    * [Grp_Adding_ADT](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#grp_adding_adt)
    * [Grp_Adding_TCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#grp_adding_tcr)
    * [Grp_Adding_BCR](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Parameter-file#grp_adding_bcr)
  * [Additional files](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Additional-files)
    * [Markfile](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Additional-files#1-the-markfile-for-clust_markers_annot_ge-step)
    * [Custom references](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Additional-files#2-the-custom-references-for-clust_markers_annot_ge-int_clust_markers_annot_ge-and-grp_clust_markers_annot_ge-steps)
    * [Metadata file](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Additional-files#2-the-metadata-for-all-gene-expression-_ge-steps)
</details>


<details>
   <summary><b>Results help</b></summary>

  * [Arborescence of all results](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Arborescence-of-all-results)
    * [Analysis of individual samples](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Arborescence-of-all-results#analysis-of-individual-samples)
    * [Analysis of integrated/grouped samples](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Arborescence-of-all-results#analysis-of-integratedgrouped-samples)
  * [Observations and weird results](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Observations-and-weird-results)
    * [Not a threshold by emptyDrops](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Observations-and-weird-results#not-a-threshold-by-emptydrops)
    * [Large and small cells into the same sample](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Observations-and-weird-results#large-and-small-cells-into-the-same-sample)
    * [emptyDrops does't work well](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Observations-and-weird-results#emptydrops-doest-work-well)
    * [More than 15% mitochondrial RNA while I filtered them out at 15%](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Observations-and-weird-results#there-are-cells-left-with-more-than-15-mitochondrial-rna-while-i-filtered-them-out-at-15-also-works-for-ribosomal-rna-mechanical-stress-rna-number-of-transcripts-and-number-of-genes)
    * [Impact of empty droplets on umap](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Observations-and-weird-results#impact-of-empty-droplets-on-umap)
    * [Choose the right number of dimensions](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Observations-and-weird-results#choose-the-right-number-of-dimensions)
    * [Be careful with the colors, they are sometimes misleading](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Observations-and-weird-results#be-careful-with-the-colors-they-are-sometimes-misleading)
    * [Impact of bias correction on umap](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Observations-and-weird-results#impact-of-bias-correction-on-umap)

</details>

<details>
   <summary><b>Complete Examples of school cases</b></summary>
<br>
  <b>Individual analysis : </b><br>
  <b>1 sample (scRNA-seq + ADT + TCR + BCR)</b>

  * [The dataset](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Individual-Analysis-for-a-school-case#the-dataset)
  * [Preparation of the analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Individual-Analysis-for-a-school-case#preparation-of-the-analysis)
    * [Make the ADT reference index](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Individual-Analysis-for-a-school-case#make-the-adt-reference-index)
    * [Make the Markfile](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Individual-Analysis-for-a-school-case#make-the-markfile-additional-files)
  * [Make the analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Individual-Analysis-for-a-school-case#make-the-analysis)
    * [Alignments and Droplets Quality](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Individual-Analysis-for-a-school-case#1--make-the-configuration-parameter-file)
    * [Filtering and Identification of Doublets](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Individual-Analysis-for-a-school-case#2--make-the-configuration-parameter-file)
    * [Normalization, Dimension Reduction, Biases and Clustering Evaluation](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Individual-Analysis-for-a-school-case#3--make-the-configuration-parameter-file)
    * [Clustering, Marker Genes, Annotation, ADT, TCR, BCR and Cerebro](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Individual-Analysis-for-a-school-case#5--make-the-configuration-parameter-file)
<br>
  <b>Grouped/Integrated analysis : </b><br>
  <b>2 samples (scRNA-seq + ADT + TCR + BCR)</b>

  * [The datasets](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Integrated-Analysis-for-a-school-case#the-datasets)
  * [Preparation of the analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Integrated-Analysis-for-a-school-case#preparation-of-the-analysis)
    * [Make the ADT reference index](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Individual-Analysis-for-a-school-case#make-the-adt-reference-index)
    * [Make the Markfile](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Integrated-Analysis-for-a-school-case#make-the-markfile-additional-files)
  * [General information](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Integrated-or-Grouped-Analysis-for-a-school-case#general-information)
  * [Make the integrated analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Integrated-Analysis-for-a-school-case)
    * [Integration, Normalization, Dimension Reduction, Biases and Clustering Evaluation](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Integrated-Analysis-for-a-school-case#1--make-the-configuration-parameter-file)
    * [Clustering, Marker Genes, Annotation, ADT, TCR, BCR and Cerebro](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Integrated-Analysis-for-a-school-case#2--make-the-configuration-parameter-file)
  * [Make the grouped analysis](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Grouped-Analysis-for-a-school-case)
    * [Merge, Normalization, Dimension Reduction, Biases and Clustering Evaluation](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Grouped-Analysis-for-a-school-case#1--make-the-configuration-parameter-file)
    * [Clustering, Marker Genes, Annotation, ADT, TCR, BCR and Cerebro](https://github.com/gustaveroussy/single-cell/wiki/v1.3.1_Example-of-results-of-Grouped-Analysis-for-a-school-case#2--make-the-configuration-parameter-file)

</details>

</details>




<br>
