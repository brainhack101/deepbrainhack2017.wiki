# Deep Brainhack 2017 Projects

## Segmentation Projects

### PET Brain Mask segmentation
Build and train a convolution neural net to automatically segment brain tissue for PET images.

### EEG Seizure Detection and Prediction
Using EEG recordings from patients with epilepsy, detect whether a seizure is currently occurring. The data was obtained from 22 patients over several hours, across 23 separate electrodes. A label of 0 indicates interictal periods (non-seizure), and a label of 1 indicates a seizure is occurring at that time.
Possible targets are listed below.
- Detect whether a seizure is occurring in a given input (binary target).
- Detect when a seizure is happening in a given input.
- Predict whether a seizure will happen within 60 minutes of the current sample. (note: labels will need some minor processing).
- Predict seizures in patients whose data has not been seen (leave-one-patient-out cross-validation).  

The data will be available on-site and on ElementAI's machines, and is about 38GB.

### HCP Brain Mask Segmentation
Using the Human Connectome Project structural T1 T2 scans, learn to produce full-resolution brain masks. A label of 0 indicates 'not brain' and a label of 1 indicates 'brain'. Possible targets are listed below.
- Given co-registered T1/T2 scans, predict the brain mask.
- Given either a T1 or T2 scan, predict the brain mask.

The data will be available on-site and on ElementAI's machines. Use of the data requires you to sign up for [HCP](https://db.humanconnectome.org/app/template/Login.vm). The size of the data is 74GB for T1, 74GB for T2, and 300MB for the brain masks.

### Healthy Brain Tissue Segmentation
Train automatic segmentation for healthy brain tissues in T1 images. [Data](https://drive.google.com/open?id=0Bxs2jGrmY82NaEx1dGlRSzlQZ00) generously provided by [Neuromorphometrics](http://www.neuromorphometrics.com/). This data was used for the [MICCAI 2012 Grand Challenge on Multi-Atlas Labeling](http://masiweb.vuse.vanderbilt.edu/workshop2012/index.php/Main_Page)

![](http://www.neuromorphometrics.com/wp-content/uploads/2013/07/HalfLabeled_1103_3_167.jpg)

### Automatic Quality Control of ABIDE images
The Stanford Centre for Reproducible Neuroscience has been working on quality control of MRI images using an automatic pipeline that computes 64 image quality metrics and uses them to train an automatic classifier, but have not been able to generalize it to new sites with different MRI parameters. Read their pre-print here: http://www.biorxiv.org/content/early/2017/07/15/111294

The code for the mriqc is here: https://github.com/poldracklab/mriqc
They would like us to try to learn their QC labels and see if deep learning can generalize better than their random forest/SVM's trained on imaging metrics

Here's a writeup by Carolina Makowski about one possible quality control protocol for manual labeling: https://www.dropbox.com/s/4it50fjez1sibta/Structural_MR_QC_forLepageLab_10-08-2016.pdf?dl=0

### Oddball detection on fMRI and EEG data
https://openfmri.org/dataset/ds000116/

### Imputation of missing modalities
Using voxel-based 3D [CycleGAN](https://github.com/junyanz/CycleGAN), train a generator/discriminator convolutional neural network to generate synthetic FLAIR/T1 from T1/FLAIR to enable the use of complete datasets in instances of missing modalities.

### Time-lapse tracing of axon arbours from in vivo 2-photon images
Train a neural network to reconstruct dynamically growing axonal arbours collected using 3D 2-photon microscopy of individually labeled neurons in living animals with a database of manual reconstructions.  The primary objective will be to track changes in individual branches over time. 
 
 http://ruthazerlab.mcgill.ca/downloads/stack.gif
 
 http://ruthazerlab.mcgill.ca/downloads/axon.gif

### Automated detection of brain abnormalities causing epilepsy (Gavin Winston, UCL Institute of Neurology & MNI)
The ultimate clinical problem is detection of brain abnormalities on MRI scans that are causing epilepsy, particularly in those with visually normal appearing scans. For the purposes of the meeting, I will bring multimodal MRI data (T1, FLAIR, multishell diffusion with DTI/NODDI, DESPOT with T1/T2 mapping) on healthy controls and patients with visible lesions, ranging from obvious to subtle. This could be posed as an outlier detection problem to detect an abnormality on a single given scan in comparison to a database of controls.