# Welcome

Here I've organized my primary research projects and have included the scripts and functions used in analysis in corresponding folders. The documents here are representative of the programming and analytical approaches I have used in my graduate career to analyze and visualize data in cognitive neuroscience research.

Below are descriptions of each research project and summaries of the results obtained. In addition, I have included a section with press coverage of my research.

## _Functional Connectivity Within and Between Intrinsic Brain Networks Correlates with Trait Mind Wandering_

In this project I used fMRI to examine how brain network metrics collected during resting state scans correlate with tendency to mind wander in daily life. Tendency to mind wander was measured using a 5-item questionnaire. Resting state scans are fMRI scans collected while a person lays awake in the scanner but does not perform any type of task. The brain activity observed under this condition reflects general characteristics of brain function, and can be associated with a number of measures taken outside the scanner. I collected data from 112 subjects. I used an MRI software package (AFNI) and automated the image processing steps on a Linux computer cluster using bash scripting. Because subject motion is a major confound in fMRI analysis, I used multiple regression to model 6 motion paramters in each dataset. Because I modeled the motion, the residuals were what I used for the primary analysis. In this analysis, I used AFNI to extract the time series from the brain regions of interest for each subject. I then imported these data into MATLAB, where I computed correlation matrices with each brain region's time series as a variable. I then took the triangular half of these matrices, normalized the correlation values, and then averaged the values from different sets of brain regions to reflect larger "brain networks". With this analysis, I found that increased tendency to mind wander was positively correlated with increased functional connectivity (i.e., correlations) in a network called the default mode network, which is a set of brain regions import in internally directly thought. Interestingly, I also found that mind wandering was associated with increased functional connectivity between the default mode network and regions in the brain that are typically used in attention and executive control (e.g., directing attention, concentrating, etc.). All statistical analyses were conducted in R.

In addition, I measured other cognitive variables along with mind wandering tendency. Using computer tasks, I administered tests that measured subjects' levels of creativity and intelligence. Surprisingly, I found a positive correlation between tendency to mind wandering and creativity, and between mind wandering and intelligence. This finding was counterintuitive, and important implications for mind wandering research in cognitive neuroscience. 

I published these findings in the journal _Neuropsychologia._ Georgia Tech also did a press release on this study, which was picked up by the media. Below are links to the web pages featuring this research and some of the interviews I did with various media outlets.


## Context-Dependent Neural Responses When Viewing Affective Animal Videos






