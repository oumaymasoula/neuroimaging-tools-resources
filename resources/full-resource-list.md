 **🧠⚡️ Welcome to the Neuroimaging  Tools and Resources Repository ⚡️🧠**

## 

## *This document serves as a comprehensive collection of open and freely available resources for neuroimaging enthusiasts, researchers, and students, starting out in human brain imaging. It includes tools, tutorials, analysis guides, and visualization resources to support your work in neuroimaging.* 

*This is a non-exhaustive list that will keep growing through contributions from the neuroimaging community.* 

### **Established Preprocessing, Visualisation and Analysis Tools**

1. File Format Conversion  
   1. DICOM to NIFTI  
      1. [MRIcroN](https://www.nitrc.org/projects/mricron)   
      2. [MRIcroGL](https://www.nitrc.org/projects/mricrogl/)   
      3. [dcm2niix](https://github.com/rordenlab/dcm2niix)   
   2. DICOM to BIDS  
      1. [dcm2niix](https://github.com/rordenlab/dcm2niix)   
      2. [Dcm2bids](https://cdnis-brain.readthedocs.io/dcm2bids/)   
      3. [dcm2bids](https://unfmontreal.github.io/Dcm2Bids/3.2.0/)   
      4. [ezBIDS](https://brainlife.io/docs/using_ezBIDS/)  
      5. [HeuDiConv](https://github.com/nipy/heudiconv)

2. Quality Control   
   1. [MRIQc](https://mriqc.readthedocs.io/en/latest/about.html)  
   2. [DiffusionQC](https://extensions.slicer.org/view/DiffusionQC/30822/win)  
        
3. Processing, Analysis and Visualisation  
1. [Advanced Normalization Tools (ANTs)](https://github.com/ANTsX/ANTs): A set of tools for image registration and normalization, crucial for aligning neuroimaging data.  
2. [BrainBrowser](https://brainbrowser.cbrain.mcgill.ca/): A suite of web-based 3D visualization tools designed for viewing and analyzing neuroimaging data, such as MRI scans, directly in a modern web browser.  
3. [Brainlife](https://brainlife.io/): An online platform for reproducible neuroscience analyses. Supports preprocessing pipelines for fMRI, diffusion MRI, and structural imaging.  
4. [Brain Imaging Analysis Kit (BrainIAK)](https://brainiak.org/): Advanced Python library for high-performance neuroimaging analysis, integrating machine learning methods and tools like FCMA, MVPA, and RSA.  
5. [BrainSuite](https://brainsuite.org/): A collection of open-source tools for automated processing of human brain MRI data, including cortical surface extraction, tissue segmentation, diffusion imaging analysis, fMRI processing, and data visualization.  
6. [CBrain](https://github.com/aces/cbrain): A web-based, open-source platform that connects neuroimaging researchers to High-Performance Computing (HPC) facilities for efficient data preprocessing, analysis, and visualization.  
7. [Clinica](https://github.com/aramis-lab/clinica): A software platform for clinical neuroscience research studies using multimodal data and most often longitudinal follow-up.  
8. [C-PAC (Configurable Pipeline for the Analysis of Connectomes)](https://fcp-indi.github.io/docs/nightly/user/alff#:~:text=ALFF%20is%20calculated%20as%20the,create%20standardized%20subject%2Dlevel%20maps) : open source software , fully automated and highly configurable pipeline for preprocessing and analyzing rsfMRI data, focusing on functional connectivity.  
9. [Display](https://github.com/BIC-MNI/Display): a versatile tool for visualizing and manipulating 3D objects like cortical surfaces and sulcal curves, as well as 3D and 4D volumetric images such as MRI, PET, and CT.  
10. [DeepPrep:](https://deepprep.readthedocs.io/en/latest/) an accelerated, scalable and robust pipeline for neuroimaging preprocessing empowered by deep learning  
11. [FSL (FMRIB Software Library)](https://fsl.fmrib.ox.ac.uk/fsl/docs/#/): A comprehensive suite of tools for preprocessing, analyzing, and visualizing neuroimaging data, including functions for motion correction, brain extraction, and spatial normalization.  
12. [FSL MRS:](https://fsl.fmrib.ox.ac.uk/fsl/docs/utilities/fsl_mrs.html) is a suite of tools for MR Spectroscopy, including single voxel (SVS), MRS imaging (MRSI), functional MRS (fMRS), diffusion MRS (dwMRS), edited spectroscopy, etc.  
13. [fMRIPrep](https://fmriprep.org/en/stable/): A robust preprocessing pipeline for fMRI data, ensuring high-quality outputs for analysis.  
14. [FreeSurfer](https://fsl.fmrib.ox.ac.uk/fsl/docs/#/): A software suite for processing and analyzing brain MRI images, including tools for cortical surface reconstruction and volumetric segmentation.  
15. [Mango](https://mangoviewer.com/index.html): An Intuitive GUI for Visualizing and Analyzing Multimodal Medical Imaging Data.  
16. [MIALAB:](https://mialab.readthedocs.io/en/latest/index.html) repository contains all code you will need to get started with classical medical image analysis.  
17. [MINC**:**](https://mcin.ca/technology/minc/) A medical imaging file format and toolkit for storing, visualizing, and analyzing multimodal data, supporting large datasets with HDF5 compatibility.  
18. [Neurodesk](https://www.neurodesk.org/): A platform designed to simplify the process of running neuroimaging analysis tools in a reproducible and accessible way  
19. [NiftyPET](https://niftypet.readthedocs.io/en/latest/): A specialized software platform designed for high-throughput PET image reconstruction, processing, and analysis.  
20. [NiiVue](https://github.com/niivue/niivue?tab=readme-ov-file): A web-based visualization tool for neuroimaging that can run on any operating system and any web device (phone, tablet, computer).  
21. [3D Slicer](https://slicer.org/): An open-source platform for visualization and image analysis, offering tools for 3D rendering, segmentation, and registration of medical imaging data.  
22. [MRS Hub](https://mrshub.netlify.app/software_all/):   
23. [NiSpace](https://github.com/leondlotter/nispace):a comprehensive toolbox for neuroimaging spatial colocalization, integrating data retrieval, space transformation, statistical testing, and publication-ready visualization.  
24. [NiftyPET:](https://niftypet.readthedocs.io/en/latest/) a GPU-accelerated Python platform for high-throughput PET image reconstruction, processing, and quantitative analysis.  
25. [LayNii:](https://www.sciencedirect.com/science/article/pii/S1053811921003682) A software suite for layer-fMRI  
26. [NiChart:](https://neuroimagingchart.com/) Neuro Imaging Chart of AI-based Imaging Biomarkers  
27. [NBLtool](https://github.com/nbl-research/nbltools): a diffusion MRI preprocessing pipeline from the Neuroimaging & Biophysics Lab, automating denoising, Gibbs correction, distortion correction, brain masking, eddy/motion correction, and QC reporting.  
28. [QSIPrep](https://qsiprep.readthedocs.io/en/latest/): a BIDS-compatible pipeline for diffusion MRI preprocessing, automating distortion correction, motion correction, denoising, coregistration, resampling, and QC reporting.  
29. [PreQual](https://github.com/MASILab/PreQual): An automated pipeline for integrated preprocessing and quality assurance of diffusion weighted MRI images  
30. [RESTplus:](http://www.restfmri.net/forum/restplus) Resting-State fMRI Data Analysis Toolkit plus V1.32  
31. [XCP-D (eXtensible Connectome Pipeline \- Development)](https://xcp-d.readthedocs.io/en/latest/) : A Robust Postprocessing Pipeline of fMRI data,i is an extension of fMRIPrep designed for functional connectivity and graph analysis.  
32. Python packages :   
    1. [Brainstat:](https://github.com/MICA-MNI/BrainStat?tab=readme-ov-file) is an open-source Python and MATLAB toolbox for statistical analysis, context decoding, and visualization of neuroimaging data across surface, volume, and parcel formats.  
    2. [Nibadel](https://nipy.org/nibabel/): A Python library for reading, writing, and processing neuroimaging file formats, enabling seamless integration of brain imaging data into analysis workflows.  
    3. [Nipype](https://nipype.readthedocs.io/en/latest/): A Python framework for integrating and running neuroimaging workflows using software like FSL, ANTs, SPM, and more.  
    4. [Nilearn](https://nilearn.github.io/dev/index.html): A library that offers statistical and machine-learning methods for neuroimaging data. It supports GLM, decoding, connectivity, and parcellation.  
    5. [NiTime:](https://nipy.org/nitime/documentation.html) is a Python library for time-series analysis in neuroscience, supporting temporal and spectral analysis of experimental data.  
    6. [NeuroPypes](https://pypi.org/project/neuro-pypes/): A Python workflow for processing multimodal neuroimaging data.  
    7. [NiPreps:](https://www.nipreps.org/) a family of standardized preprocessing workflows for generating analysis-ready neuroimaging data across MRI, PET, and related imaging modalities.  
    8. [The Brain Predictability toolbox (BPt)](https://www.researchgate.net/publication/386651349_Brain_Predictability_Toolbox)  
33. Matlab packages :    
1. [Brain Connectivity Toolbox (BCT)](https://sites.google.com/site/bctnet/): A library of graph theory functions for analyzing brain network connectivity using measures like clustering coefficient, path length, modularity, and centrality.  
2. [The R-fMRI Network](https://rfmri.org/REST):  
3. [BrainSpace](https://github.com/MICA-MNI/BrainSpace?tab=readme-ov-file): A lightweight, cross-platform toolbox designed for macroscale gradient mapping and analysis of neuroimaging and connectome-level data  
4. [BrainStat:](https://brainstat.readthedocs.io/en/master/) is an open-source Python and MATLAB toolbox for statistical analysis, context decoding, and visualization of neuroimaging data across surface, volume, and parcel formats.  
5. [CONN Toolbox](https://web.conn-toolbox.org/): A toolbox for functional connectivity analysis, providing advanced denoising, ROI-based correlation, and Independent Component Analysis (ICA).  
6. [FID-A](https://github.com/CIC-methods/FID-A): Toolbox for simulation and processing of in-vivo magnetic resonance spectroscopy data  
7. [GRETNA:](https://www.nitrc.org/projects/gretna/) toolbox for graph-theoretical analysis of structural and functional brain networks.  
8. [Group Iterative Multiple Model Estimation(GIMME)](https://www.nitrc.org/projects/gimme/): A toolbox for directed functional connectivity analysis of fMRI BOLD signals from predefined regions of interest, designed to recover the true structure of connections and estimate the weights assigned to each connection.  
9. [Statistical Parametric Mapping (SPM12)](https://www.fil.ion.ucl.ac.uk/spm/software/spm12/): A toolbox for preprocessing, statistical analysis, and modeling of neuroimaging data (fMRI, PET, and MRI).    
10. [Osprey](https://schorschinho.github.io/projects/project-osprey/): Open-source MATLAB software for processing, modeling, and quantification of magnetic resonance spectroscopy data.

4\. Atlas:

1. [Connectivity-based parcellation atlases](http://www.rbmars.dds.nl/CBPatlases.htm)  
2. [Fetal](https://brain-development.org/brain-atlases/fetal-brain-atlases/fetal-brain-atlas-serag/)  
3. [FMRIB58\_FA Standard-Space FA Template](https://ftp.nmr.mgh.harvard.edu/pub/dist/freesurfer/tutorial_packages/centos6/fsl_507/doc/wiki/FMRIB58_FA.html)  
4. [Harvard-Oxford Cortical and Subcortical Structural Atlases](https://cma.mgh.harvard.edu/)  
5. [JHU DTI-Based White-Matter Atlases](https://neurovault.org/collections/264/)  
6. [Jülich Histological (Cyto- and Myelo-Architectonic) Atlas](https://www.fz-juelich.de/de/inm/inm-1)  
7. [MNI-ICBM](https://www.mcgill.ca/bic/neuroinformatics/brain-atlases-human)   
8. [MNI-Colin27](https://nist.mni.mcgill.ca/colin-27-average-brain-2008/)  
9. [MNI-305](https://nist.mni.mcgill.ca/mni-average-brain-305-mri/)  
10. [Neonatal atlases from the developing Human Connectome Project](https://gin.g-node.org/BioMedIA/dhcp-volumetric-atlas-groupwise)  
11. [NIH Pediatric](https://www.mcgill.ca/bic/neuroinformatics/brain-atlases-nih-pediatric)  
12. [Oxford-GSK-Imanova Structural and Connectivity Striatal Atlases](https://fsl.fmrib.ox.ac.uk/fsl/oldwiki/Atlases\(2f\)striatumconn.html)  
13. [Oxford Thalamic Connectivity Atlas](https://fsl.fmrib.ox.ac.uk/connect/)  
14. [Pediatric](https://brain-development.org/brain-atlases/pediatric-brain-atlases/pediatric-brain-atlas-gousias/)  
15. [Probabilistic Cerebellar Atlas](https://www.diedrichsenlab.org/imaging/propatlas.htm)  
16. [SCIL Atlases](https://scil.usherbrooke.ca/atlases/)  
17. [Subthalamic Nucleus Atlas](https://www.nitrc.org/projects/atag/)  
18. [Talairach Atlas](https://www.brainvoyager.de/BV2000OnlineHelp/BrainVoyagerWebHelp/Talairach_brain_atlas.htm)  
19. [XTRACT HCP Probabilistic Tract Atlases](https://fsl.fmrib.ox.ac.uk/fsl/docs/#/diffusion/xtract)

    

**Open Source Preprocessing and Analysis Software List**

| Modality | Analysis Category | Quality Control  | SPM toolbox | FSL tool | 3D Slicer | Freesurfer | Others |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| Anatomical MRI (T1-weighted) | Cortical Thickness Analysis | [MRIQC](https://mriqc.readthedocs.io/en/latest/about.html) | [CAT12](https://neuro-jena.github.io/cat/) | [FIRST](https://web.mit.edu/fsl_v5.0.10/fsl/doc/wiki/FIRST\(2f\)UserGuide.html) [SIENA](https://support.qmenta.com/knowledge/siena-2.6-/-fsl-6.0) | [Segment editor](https://slicer.readthedocs.io/en/latest/user_guide/image_segmentation.html) [SlicerFreeSurfer](https://github.com/PerkLab/SlicerFreeSurfer) [BrainVolumeRefinement (BVeR)](https://extensions.slicer.org/view/BrainVolumeRefinement/30822/win) | Freesurfer | [CIVET](https://mcin.ca/technology/civet/)  [MALPEM](https://github.com/ledigchr/MALPEM)  [ANT](https://stnava.github.io/ANTs/) [volBrain](https://volbrain.net/)  |
|  | Voxel based morphometry |  | 1\. CAT 12 2\. [SPM 12 (GST)](https://github.com/spm/spm12) | [FAST](https://poc.vl-e.nl/distribution/manual/fsl-3.2/fast/index.html) [FNIRT](https://web.mit.edu/fsl_v5.0.10/fsl/doc/wiki/FNIRT\(2f\)UserGuide.html) [FSLVBM](https://web.mit.edu/fsl_v5.0.10/fsl/doc/wiki/FSLVBM\(2f\)UserGuide.html) |  |  | volBrain |
| Diffusion Tensor Imaging | Tract based Statistics | MRIQC 2\.[DiffusionQC](https://extensions.slicer.org/view/DiffusionQC/30822/win) |  | [TBSS](https://ftp.nmr.mgh.harvard.edu/pub/dist/freesurfer/tutorial_packages/centos6/fsl_507/doc/wiki/TBSS\(2f\)UserGuide.html) |  |  | [ExploreDTI](https://www.exploredti.com/)   |
|  | Tractography |  |  | [BEDPOSTX](https://users.fmrib.ox.ac.uk/~moisesf/Bedpostx_GPU/) [Probtrackx2](https://spmic-uon.github.io/conilab/software/probtrackx) [XTRACT](https://fsl.fmrib.ox.ac.uk/fsl/docs/#/diffusion/xtract) | [SlicerDMRI](https://dmri.slicer.org/) | TRACULA | [ExploreDTI](https://www.exploredti.com/)  [DSI Studio](https://dsi-studio.labsolver.org/) [MRtrix3](https://www.mrtrix.org/) |
| Functional MRI |  | MRIQC | [GIFT](https://github.com/trendscenter/gift) [CONN](https://web.conn-toolbox.org/) | [FEAT](https://web.mit.edu/fsl_v5.0.10/fsl/doc/wiki/FEAT\(2f\)UserGuide.html) [MELODIC](https://fsl.fmrib.ox.ac.uk/fsl/oldwiki/MELODIC.html) [Dual Regression](https://fsl.fmrib.ox.ac.uk/fsl/oldwiki/DualRegression.html) |  | FS-FAST | [AFNI](https://afni.nimh.nih.gov/pub/dist/doc/htmldoc/background_install/main_toc.html) |
| Arterial Spin labelling (MRI) | Cerebral Blood Flow |  | [ASLtbx](https://www.nitrc.org/projects/asltbx/) | [BASIL toolset](https://asl-docs.readthedocs.io/en/latest/)  |  |  | [ANTs](https://github.com/ANTsX/ANTs/blob/master/Scripts/antsASLProcessing.sh) [ASAP](https://chemport-n.cas.org//chemport-n/?APP=ftslink&action=reflink&origin=wiley&version=1.0&coi=1%3ACAS%3A528%3ADC%252BC28XjtFGntQ%253D%253D&md5=5c8453108f2183b21298155bdb815745) [ASL-MRIcloud](https://braingps.mricloud.org/) [ASLprep](https://aslprep.readthedocs.io/en/latest/) [BASIL/Quantiphyse](https://quantiphyse.readthedocs.io/en/latest/asl/asl_tutorial.html) [ExploreASL](https://sites.google.com/view/exploreasl) [OSIPI](https://osipi.ismrm.org/) For full list see \[1\]  |
| PET  | Pre-processing |  | SPM |  |  | PET-Surfer |  |
|  | Kinetic modelling and Analysis |  | [PETPVE12](https://github.com/GGonEsc/petpve12) |  | [SlicerSALT](https://salt.slicer.org/about/) [PET-IndiC](https://github.com/QIICR/PET-IndiC) |  | caliPER [QModeling](https://scicrunch.org/resolver/RRID:SCR_016358?q=&i=rrid:scr_016358) [APPIAN](https://github.com/APPIAN-PET) [Magia](https://github.com/tkkarjal/magia) [DEPICT](https://www.bic.mni.mcgill.ca/~rgunn/DEPICT.html) [KiWi](https://github.com/jennyannphan/KiWi) [COMKAT](https://comkat.case.edu/index.php?title=Home) [TKMF](https://dragon.nuc.ucla.edu/modelfitting/) [Kinfitr](https://github.com/mathesong/kinfitr) [Imlook4d](https://sites.google.com/site/imlook4d/) [Metavol](https://www.metavol.org/) For full list see \[2\] and \[3\] |
| EEG |  |  | [FieldTrip](https://www.fieldtriptoolbox.org/) |  |  |   | [Brainstorm](https://neuroimage.usc.edu/brainstorm/) [ElectrophysiologySoftware](https://github.com/openlists/ElectrophysiologySoftware) |
| MEG |  |  | FieldTrip [ept-TFCE](https://github.com/Mensen/ept_TFCE-matlab) [ADAM](https://github.com/fahrenfort/ADAM) |  |  |  | [Brainstorm](https://neuroimage.usc.edu/brainstorm/) [OpenMEEG](https://github.com/openmeeg/openmeeg) [HERMES](https://github.com/guiomar/HERMES)  |
| fNIRS |  |  | [NIRS-SPM](https://www.nitrc.org/projects/nirs_spm/) |  |  |  | [Brainstorm](https://neuroimage.usc.edu/brainstorm/) [software](https://fnirs.org/resources/data-analysis/software/) |

**Meta-analysis Tools**

1. [BrainMap](https://www.brainmap.org/): A database and software suite that supports coordinate-based meta-analysis of neuroimaging studies (sleuth,gingerALE).  
2. [NeuroSynth](https://neurosynth.org/): An open platform for large-scale, automated synthesis of fMRI data that enables the exploration of brain activation patterns associated with specific cognitive functions.  
3. [NeuroSynth Compose](https://compose.neurosynth.org/): A tool for generating meta-analytic maps from NeuroSynth's database, allowing users to create customized analyses tailored to specific research questions.  
4. [NeuroVault](https://neurovault.org/): A repository for storing, sharing, and visualizing statistical maps, parcellations, and atlases from neuroimaging studies, enabling collaborative meta-analysis and data reuse.  
5. [NeuroQuery](https://neuroquery.org/): A search engine and predictive modeling tool for mapping cognitive and neural terms to brain activation patterns based on a large dataset of neuroimaging studies.  
6. [NiMARE](https://nimare.readthedocs.io/en/stable/): A Python package designed for flexible and reproducible neuroimaging meta-analysis, offering tools for coordinate-based and image-based meta-analyses.

**Open database**

1. [Human Connectome Project (HCP)](https://www.humanconnectome.org/): A centralized resource that houses and distributes data from various Human Connectome Projects.  
2. [OpenNeuro](https://openneuro.org/): A free and open platform for validating and sharing BIDS-compliant MRI, PET, MEG, EEG, and iEEG data.  
3. [Awesome-Medical-Dataset:](https://github.com/openmedlab/Awesome-Medical-Dataset/tree/main)   
4. [Medical Imaging and Data Resource Center (MIDRC)](https://www.midrc.org/): A database offering high-quality medical imaging datasets to advance AI and machine learning research in diagnostics and healthcare.  
5. [The Image and Data Archive (IDA)](https://ida.loni.usc.edu/login.jsp): A secure online resource for archiving, exploring and sharing neuroscience data.

**Neuroimaging Data Challenges**

1. DTI   
   1. [Grand Challenge](https://grand-challenge.org/), 2024\.	  
   2. [IronTract Challenge](https://irontract.mgh.harvard.edu/), Round 2, 2020\.  
2. ASL  
   1. [The 2022 ISMRM OSIPI ASL Challenge](https://challenge.ismrm.org/forums/topic/osipi-asl-challenge/)\[4\].  
3. fMRI   
   1. [The IMAGEN Dataset](https://www.imagen-project.org/the-imagen-dataset/), 2020\[5\].  
   2. [Study: Reliability and Stability Challenges in ABCD Task fMRI Data](https://balsa.wustl.edu/study/7qMqX), 2022 \[6\].  
   3. [SANS 2022 Naturalistic fMRI Data Analysis Challenge](https://socialaffectiveneuro.org/sans-2022-naturalistic-fmri-data-analysis-challenge/)  
4. PET  
   1. [NRM2018 PET Grand Challenge Dataset](https://www.nitrc.org/projects/nrm2018_petgc/) \[7\].

**Education Resources and Tutorials**

Youtube channel

1. [Andrew jahn](https://www.youtube.com/@AndrewJahn)  
2. [Brainlife](https://www.youtube.com/@brainlifeio)  
3. [Clinical Neuroanatomy Seminars](https://www.youtube.com/@CNSeminars)  
4. [HBP Education](https://www.youtube.com/@HBPEducation/featured)  
5. [Organization for Human Brain Mapping](https://www.youtube.com/@OHBM)

Training Programs 

1. [ABDS Academy](https://africanbraindatanetwork.com/abds-academy/): A two-week workshop focused on capacity development in data science and neuroimaging data.  
2. [CONNExIN](https://event.fourwaves.com/connexin/pages): A program designed to provide hands-on learning in neuroimaging for researchers in Low- and Middle-Income Countries (LMICs), with a special focus on Africa.  
3. [NeuroHackademy](https://neurohackademy.org/): A summer school in neuroimaging and data science.  
4. [Neuromatch Academy](https://neuromatch.io/neuroscience/): A global online program offering hands-on training in computational neuroscience and data science, fostering collaboration and accessibility for learners worldwide.  
5. [SPARK Academy](https://medium.com/@cameramri/sprint-artificial-intelligence-training-for-african-medical-imaging-knowledge-translation-spark-31c142c3ae01): A train-the-trainer training and mentorship initiative focused on empowering African researchers in neuroimaging and artificial intelligence, fostering innovation, collaboration, and accessibility in resource-limited settings across the continent.  
6. [TrainingSpace](https://training.incf.org/): An online hub providing neuroscience educational resources, tutorials, and access to publicly available datasets to support global neuroscience education and research.  
7. [TReND-CaMinA](https://trendinafrica.org/trend-camina/): A summer school focused on computational neuroscience and machine learning in Africa, fostering education and collaboration

Tutorials

1. [Andy's Brain Book](https://andysbrainbook.readthedocs.io/en/latest/): Neuroimaging tutorials covering tools like FSL, SPM, FreeSurfer, and topics like fMRI, functional connectivity, and machine learning.  
2. [Brainhack school](https://school.brainhackmtl.org/modules/introduction_to_terminal/) : tutorial aims at introducing students to the use of command line terminal which offers more flexibility than built-in graphical user interfaces.  
3. [Dartbrains](https://dartbrains.org/content/intro.html): A comprehensive online course designed to teach the fundamentals of fMRI data analysis using Python.  
4. [Neurodesk](https://www.neurodesk.org/tutorials-examples/tutorials/): A containerized platform offering tools and tutorials for neuroimaging analysis with a focus on reproducibility and open science.  
5. [PET Data Analysis and Modeling](http://www.turkupetcentre.net/petanalysis/index.html): Comprehensive resources and software tools for analyzing and modeling PET data, supporting advanced research and applications.  
6. [SPM Documentation](https://www.fil.ion.ucl.ac.uk/spm/docs/tutorials/): Step-by-step guides for analyzing fMRI, VBM, MEEG, DCM, and OPM data, supporting robust and reproducible neuroimaging research.  
7. [Teaching](https://matthew-brett.github.io/teaching/): Tutorials on imaging, computing and mathematics.  
 


**Other Resources**

1. [Brainchop](https://brainchop.org/): A machine learning tool for automated age prediction and analysis from brain MRI data, aiding in research on brain development and aging.  
2. [MRS-Sim:](https://github.com/JohnLaMaster/MRS-Sim) Open-Source Framework for Simulating Realistic, In Vivo-like Clinical Magnetic Resonance Spectra  
3. [Neuroscience Information Framework (NIF)](https://neuinfo.org/): A platform providing access to neuroscience resources, data, and ontologies, enabling researchers to discover, share, and integrate information effectively.  
4. [NIST](https://nist.mni.mcgill.ca/): Advancing medical image analysis with algorithms for registration, segmentation, and applications in neurosurgery, diagnosis, and neurological diseases.  
5. [Longitudinal Online Research and Imaging System (LORIS)](https://loris.ca/): is an open-source, web-based platform for managing and processing behavioural, clinical, neuroimaging, and genetic data.  
6. [Open Source Imaging](https://www.opensourceimaging.org/): focuses on democratizing MRI technology through open-source collaboration. The initiative provides access to various tools, including hardware and software projects.  
7. [Protocol.io](https://www.protocols.io/): A platform for sharing, discovering, and collaboratively refining research protocols to enhance reproducibility and efficiency in scientific workflows.  
8. [TRUENET](https://fsl.fmrib.ox.ac.uk/fsl/docs/structural/truenet.html): (Triplanar U-Net ensemble network model) is an optional, deep-learning based software component integrated into FSL 6.0.7.13 and newer. It is specifically built for the automated segmentation of white matter hyperintensities (WMHs) from structural brain MRI data.

[*More Resources..*](https://github.com/lisenkovkv/neuroscience)  
[*Even More Resources…*](https://github.com/sohaamir/neuro_resources)

**What even more resources and help, join the growing NeuroStarts Community…**

Imagine a place where your most puzzling neuroimaging questions are answered, where experts and learners collaborate, and where you never feel alone in your research journey. Sounds amazing, right? 🚀

Well, **stop imagining and join the NeuroStars community\!** ✨ It's the go-to forum for asking questions, sharing ideas, and learning from neuroimaging pros worldwide.

👉 [Join NeuroStars Now](https://neurostars.org/) ⭐

Trust me—your future self will thank you\! 

🧠 **Happy Learning & Analyzing\!** 🧠

*Feel free to leave feedback to suggest additional resources or tools to keep this repository growing. By learning together, we can strengthen the global neuroimaging research community \!🚀*

***References***

*\[1\] Fan H, Mutsaerts HJMM, Anazodo U, Arteaga D, Baas KPA, Buchanan C, Camargo A, Keil VC, Lin Z, Lindner T, Hirschler L, Hu J, Padrela BE, Taghvaei M, Thomas DL, Dolui S, Petr J. ISMRM Open Science Initiative for Perfusion Imaging (OSIPI): ASL pipeline inventory. Magn Reson Med. 2024 May;91(5):1787-1802. doi: 10.1002/mrm.29869*

*\[2\] P. Dassanayake et al., « caliPER: A software for blood-free parametric Patlak mapping using PET/MRI input function », NeuroImage, vol. 256, p. 119261, août 2022, doi: 10.1016/j.neuroimage.2022.119261.*

*\[3\] « TPC \- Home ». Consulté le: 20 janvier 2025\. \[En ligne\]. Disponible sur: [http://www.turkupetcentre.net/petanalysis/index.html](http://www.turkupetcentre.net/petanalysis/index.html)*

*\[4\] A. M. Paschoal et al., « Reproducibility of arterial spin labeling cerebral blood flow image processing: A report of the ISMRM open science initiative for perfusion imaging (OSIPI) and the ASL MRI challenge », Magn. Reson. Med., vol. 92, no 2, p. 836‑852, 2024, doi: 10.1002/mrm.30081.*

*\[5\] H. Bossier et al., « The empirical replicability of task-based fMRI as a function of sample size », NeuroImage, vol. 212, p. 116601, mai 2020, doi: 10.1016/j.neuroimage.2020.116601.*

*\[6\] J. T. Kennedy et al., « Reliability and Stability Challenges in ABCD Task fMRI Data », NeuroImage, vol. 252, p. 119046, mai 2022, doi: 10.1016/j.neuroimage.2022.119046.*

*\[7\] M. Veronese et al., « Reproducibility of findings in modern PET neuroimaging: insight from the NRM2018 grand challenge », J. Cereb. Blood Flow Metab., vol. 41, no 10, p. 2778‑2796, oct. 2021, doi: 10.1177/0271678X211015101.*

*deepPrep:paper https://www.nature.com/articles/s41592-025-02599-1*

This document © 2024 by Oumayma SOULA  is licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)  
[oumayma.soula@gmail.com](mailto:oumayma.soula@gmail.com)          
[![][image1]](http://linkedin.com/in/oumaïma-soula)        [![][image2]](https://github.com/oumaymasoula)     [![][image3]](https://x.com/SoulaOumayma) 

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAYAAABzenr0AAABGUlEQVR4Xu2WOw7CMBAFoaJH4gKch6vQBxpuxUf03ICD0NKAAjIos/uMnSwFEiO9Zj373CRKRqM/tawPt2yW2wlXAriNzUUlCYGltWmOc1aWw7IhqYYFESmGi5H5CBeik0c87YTntZFQVAs8r42EorfEed8YKHw7Bgo5uWTW7BemJ9dphJzszTw2+6npUp1GyMneTMGud06lor1MzTyfXSnN4dLxjKAKk0uUz66U1XbW8YygCpNLlM8uz8mKnqxmns8uz3nQ/slQUrKaeT67POcFJSWrmeez65lzx3lhRVuYPKJ8dvHcQDk8uyuv7NL+w5mlwBTBpahUweWh6QVL+mYwLCzOpweuFnOBjHjPo2k/qe1XzXxYfog7M4J6jo2g5/sAAAAASUVORK5CYII=>

[image2]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAC8AAAAqCAMAAAAUNPItAAADAFBMVEUAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACzMPSIAAAA/3RSTlMAAQIDBAUGBwgJCgsMDQ4PEBESExQVFhcYGRobHB0eHyAhIiMkJSYnKCkqKywtLi8wMTIzNDU2Nzg5Ojs8PT4/QEFCQ0RFRkdISUpLTE1OT1BRUlNUVVZXWFlaW1xdXl9gYWJjZGVmZ2hpamtsbW5vcHFyc3R1dnd4eXp7fH1+f4CBgoOEhYaHiImKi4yNjo+QkZKTlJWWl5iZmpucnZ6foKGio6SlpqeoqaqrrK2ur7CxsrO0tba3uLm6u7y9vr/AwcLDxMXGx8jJysvMzc7P0NHS09TV1tfY2drb3N3e3+Dh4uPk5ebn6Onq6+zt7u/w8fLz9PX29/j5+vv8/f7rCNk1AAAA+ElEQVR4Xu2TOw7CMBBE1wjRcCxaSiS4QWo+NRI1ErSIEyBBRwvXokEoeP2JPeMgCoo0TOHs7D47trMR+atLGU6oav9oq5W5AHsVZU4ArSKAbIEzga4FJwRMK45MHjvcuOfjUA1jDFA/hWMddhLKS5/cz+0wukdGek0kVx0WyTspLrfkM96J75d94j8c1inVaH1ersjwfr7pR36D1mqLlvg1WqsV2sS/sizr2USJ91+ab9X7QeNxP9ow+QwwTtRvZnK2wbFSe5rGQgbReeuLjg6XGVSCuP+L/hbMwfqx31GwJLWHx0MSTFD2v6gMv4AbkHiawfRfXesNzK4qO23tvU4AAAAASUVORK5CYII=>

[image3]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAB0AAAAdBAMAAACkvXo8AAAAMFBMVEVHcEw5OTwgHRocGRcWFRUSERHd294LCgoFBAQeHR729PeAfoG4tbkAAAAAAAAAAAAYYwkhAAAABHRSTlMA/lSpfRS7XAAAAUVJREFUeF49UT1LxEAQfdlk5UIUxcLG5rARrAL+gUO46hACkv4qf4CN2KUSAsrdHxCuEUQtgjaCINoJchAPAgoWKVOIqBCMick5s4sO5M28vJ2vXWMKtty7Vv7DYiw2ga6/zaFgOJIeEG388W6ECKi2RpqXFLMUnWreI+dRgqwILOTE5Bn4UKnzLyYPktyKrNrEPdOAoBzRVNJVemANE6CdovqEyFHHByF80ZBiKr22s7mKZGqh5wsG9oRlaiFG5O7tbJjyCJSxllHpl/WT2eXmCdg3yxYwfXv9/lmiHXAjbvnUl41F6XOk9kf/edfYSf/5zN1CmM33OEE4BOeH42IQJtyAdWcvQRy806U4NE+E1WOesdMBXKU3LkHxWNOgdL8OYq455kR1H1xWW6Q4d1DGAe93qamp+tPXUj/MK0Y1X0s/HtsvWuZgO8XHnVEAAAAASUVORK5CYII=>