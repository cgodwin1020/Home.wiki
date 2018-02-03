# Welcome

Here I've organized my primary research projects. I have included the scripts and functions used in analysis in corresponding branches, along with code I have written for various other projects while in graduate school. The documents here are representative of the programming and analytical approaches I have used in my graduate career to analyze and visualize data in cognitive neuroscience research.

On this page, you can first find descriptions of my primary research projects and summaries of the results obtained. In addition, I have included a section with press coverage of my research.

Second, I have listed my specialized skills in analytics and programming, and have summarized my experience along with some of the projects and results I've achieved with each one.


_

## Research Projects


## Multimodal Investigation of Mind Wandering and Attention Lapses

This is my dissertation topic for fulfillment of the PhD requirements. This project involves the analysis of fMRI and eye tracking data collected while participants perform simple, attention-demanding tasks in the MRI scanner. The goal of this project is to examine the neural dynamics and large-scale brain networks involved in supporting attention processes, and understand how breakdowns across these networks may lead to lapses of attention.

I developed a within-subjects experimental design in which task conditions are randomly presented within experiment blocks. Programming of the experiment was done with E-Prime (visual basic). I am currently collecting and analyzing data. fMRI data analysis is conducted on our imaging center's Linux computing cluster using AFNI software for neuroimaging analysis. I am analyzing the data using general linear models to test the effect of different attention states and performance levels on patterns of brain activity. I plan to follow up this analysis by running a representational similarity analysis (a form of unsupervised multivariate pattern analysis) and employing hierarchical clustering to examine more subtle differences in brain activity that emerge from different attention states. 

To analyze performance data, I developed a set of MATLAB scripts and functions for importing and preprocessing task data and calculating performance variance (i.e., variation in reaction times during the task). Data analysis and visualization is conducted with R. I analyzed performance data using linear mixed-effect models (using the lme function in R) and ran post-hoc pairwise comparison tests using R's glht function and applying Tukey's multiple comparison correction. Analysis is currently ongoing, and additional analyses include examining the ex-gaussian distributions of performance data across different attention states, modeling the performance data using hidden markov models, and applying time series analyses to the eye tracking data.

_

## Functional Connectivity Within and Between Intrinsic Brain Networks Correlates with Trait Mind Wandering

In this project I used fMRI to examine how brain network metrics collected during resting state scans correlate with tendency to mind wander in daily life. Tendency to mind wander was measured using a 5-item questionnaire. Resting state scans are fMRI scans collected while a person lays awake in the scanner but does not perform any type of task. The brain activity observed under this condition reflects general characteristics of brain function, and can be associated with a number of measures taken outside the scanner. I collected data from 112 subjects. I used an MRI software package (AFNI) and automated the image processing steps on a Linux computer cluster using bash scripting. Because subject motion is a major confound in fMRI analysis, I used multiple regression to model 6 motion paramters in each dataset. Because I modeled the motion, the residuals were what I used for the primary analysis. In this analysis, I used AFNI to extract the time series from the brain regions of interest for each subject. I then imported these data into MATLAB, where I computed correlation matrices with each brain region's time series as a variable. I then took the triangular half of these matrices, normalized the correlation values, and then averaged the values from different sets of brain regions to reflect the functional connectivity, or "the connectedness" of larger brain networks. With this analysis, I found that increased tendency to mind wander was positively correlated with increased functional connectivity in a network called the default mode network, which is a set of brain regions import in internally directly thought. Interestingly, I also found that mind wandering was associated with increased functional connectivity between the default mode network and regions in the brain that are typically used in attention and executive control (e.g., directing attention, concentrating, etc.). All statistical analyses were conducted in R.

In addition, I measured other cognitive variables along with mind wandering tendency. Using computer tasks, I administered tests that measured subjects' levels of creativity and intelligence. Surprisingly, I found a positive correlation between tendency to mind wandering and creativity, and between mind wandering and intelligence. This finding was counterintuitive, and important implications for mind wandering research in cognitive neuroscience. 

I published these findings in the journal _Neuropsychologia._ The abstract can be viewed [here](https://www.ncbi.nlm.nih.gov/pubmed/28705691). Georgia Tech also did a press release on this study, which resulted in international media attention. Below are links to some of the web pages featuring this research and some of the interviews I did with various media outlets.


**Click [here](https://drive.google.com/open?id=18AeNuopH00wm4rth405B0L_eq9bgEmHb) to listen to the live interview I gave on BBC!**


**Click [here](https://smartdrugsmarts.com/episodes/210-mind-wandering/) to listen to the [Smart Drugs Smart](https://smartdrugsmarts.com/) podcast where I am featured discussing my mind wandering research!**



**Other media publications:**


[Georgia Tech Press Release](http://www.news.gatech.edu/2017/10/24/daydreaming-good-it-means-youre-smart)

[The Guardian](https://www.theguardian.com/lifeandstyle/2017/nov/06/is-any-benefit-to-daydreaming-mind-wandering-useful-function)

[BBC Persian](http://www.bbc.com/persian/world-41942576)

[IFL Science](http://www.iflscience.com/brain/science-says-daydreaming-is-a-sign-of-creativity-and-intelligence/)

[Reddit discussion on the publication](https://www.reddit.com/r/science/comments/78kk8p/a_tendency_for_your_mind_to_wander_is_correlated/)


_

## Context-Dependent Neural Responses When Viewing Affective Animal Videos

This project was funded by Orkin Pest Control with the goal of helping the company understand how the brain responds to pests/insects in different environments (e.g., the home versus outdoors). I collected fMRI data from 20 subjects while they viewed videos clips of animals in different contexts. I designed a within-subjects experiment with videos randomly presented from different categories of animals/environments. After viewing each video, participants rated how strongly the video elicited feelings of disgust, fear, and pleasantness. I programmed the experiment using PsychoPy (Python). I analyzed the fMRI data with AFNI software using multiple regression, and found activation in unique sets of brain regions in response to categories of animal videos that primarily elicited feelings of disgust compared to fear. In addition, there was a difference in brain activation when people viewed videos of insects in a home environment compared to in nature. I ran statistics (ANOVAs and t-tests) on the emotion ratings to test the extent to which each video category elicited disgust, fear, and pleasantness. Statistical analyses were conducted in R and SPSS.

A summary of these results was presented at the 2017 Cognitive Neuroscience Society conference and can be viewed [here](https://drive.google.com/open?id=19YdcBNdzYdFZ9II8tecN7Vox605Kyamy)

I am currently designing a follow-up analysis to use classification techniques (multivoxel pattern analysis) to predict emotional responses based on brain activation independent of video category. This follow-up project is in conjunction with a seminar I am currently taking the focuses on applying machine learning techniques (multivoxel pattern analysis, representational similarity analyses, etc.) to neural data.

_


## Analytical Tools

### SPSS
I have used SPSS consistently in class and research throughout graduate school. Work primarily includes running ANOVAs, t-tests, and regression analyses. Additional analyses have included principal components analysis, factor analysis, and clustering. For example, for class I have run factor analyses on a dataset consisting of 18 personality variables (e.g., dominance, social presence, responsibility, flexiblity, self control, etc.). This involved first running a principal components analysis on the correlation matrix of variables and obtaining a scree plot. I then ran a principal axis factor analysis using the squared multiple correlations at the initial communality estimates. I extracted five factors, and rotated the solution using promax rotation. The resulting factors reflected the most important latent personality dimensions emerging from the measured variables; for example, variables including self control, tolerance, and socialization loaded onto the first factor, whereas variables such as dominance and capacity for status loaded onto the second factor. 

### R
I use R regularly to plot data and run analyses, including correlations, multiple regression, and linear mixed models. For example, I worked with a dataset with > 900 variables containing information on activity between pairs of brain regions. I needed to reduce the number of features in order to select the pairs of brain regions most strongly associated with the dependent variable, which was self-reported tendency to mind wander. I applied LASSO using the glmnet package and applied cross-validation using the cv.glmnet function. From here, I was able to select a small number of features that most strongly predicted mind wandering tendency; these features includes pairs of brain regions primarily in the dorsal parietal lobes and medial frontal lobes. 

I have also used R for scripting. For example, I wrote a series of scripts that generated timing files for fMRI experiments. Timing files contain the onset times for different events in an experiment, and must be included in fMRI analysis so that the software knows where in the time series to model fMRI activity. I wrote code to read in .csv files and then to extract timing information from each experimental condition. This information was then saved in new .1D files with the data formatted for fMRI analysis. The scripts are available to view under Code in the branch 'memory_encoding_fMRI'. 

### MATLAB 
I use MATLAB extensively and for a variety of different tasks. These tasks include processing and analyzing MRI data, behavioral data (e.g., patterns in reaction times, accuracy), and physiological data (e.g., pulse metrics and pupil diameter). For example, I used MATLAB to import text files containing fMRI time series of brain activation of each individual person in my analysis. With this data, I then used MATLAB to calculate pairwise correlations between all regions of the brain. I then took the triangular half of the resulting similarity matrix, normalized the correlation values (fisher r-to-z transform), and then averaged these values within sets of brain regions belonging to pre-defined brain networks. By doing this, I obtained for each participant in my dataset, three metrics that represented the within-network "functional connectivity" (i.e., the extent to which brain activity between regions of a network is correlated) of three important brain networks: the default mode network, dorsal attention network, and fronto-parietal control network. I used these resulting metrics to run inferential statistics at the group level, and to examine the extent to which these brain network metrics relate to other aspects of behavior and cognition (e.g., tendency to mind wandering, general intelligence, etc.). The MATLAB scripts are available to view under Code in the branch 'mind_wandering_functional_connectivity'. I published these results in the article _**Functional Connectivity Within and Between Intrinsic Brain Networks Correlates with Trait Mind Wandering**_, available [here](https://www.ncbi.nlm.nih.gov/pubmed/28705691).

I have also used MATLAB to organize and preprocess data for export to other analysis software. For example, for my dissertation, I use MATLAB to import raw behavioral data consisting of information including task condition, reaction time, and choice response data. For each experimental condition, I loop through the rows of data to select the offset of each trial of interest, and the select the data (onset times, responses, response times, etc.) required for further analysis. The data are organized and stored in MATLAB structures and saved for the next processing steps. The next processing steps consist of further organizing the data into columns usable for statistical analysis, as well as calculating reaction time variance and timing onsets of each trial for MRI analysis. These outputs are saved to a table for each individual, and used in further analysis outside MATLAB. The MATLAB scripts for these and related analyses are available to view under Code in the branch 'dissertation'. 


### Python
I have used Python occasionally during my PhD program. I mostly use Python for running experiments with event-driven programming. For example, I designed an experiment to measure how the brain responds to viewing video clips designed to elicit different emotions (e.g., fear, disgust, happiness). I used Python to randomly present each video for 15 seconds, and immediately following each video, the participant was instructed to rate how pleasant the video was. The script logged the filename and onset time of each video and the response value and reaction time for each rating. This script is available to view under Code in the branch 'affective_animal_videos'. 


### Linux
I use Linux regularly to batch process fMRI data using Bash. For example, I write scripts that will read subject ID lists and loop through to run MRI processing scripts across multiple datasets. I also use Linux to automate short, repetitive tasks on my data files, for example, findings and replacing text, reformatting text, copying and renaming files, etc. 

### AFNI (Analysis of Functional Neuroimages)
This is the software I use to analyze fMRI data. I use AFNI across a number of analysis steps, including image processing the raw data, and statistical analysis (e.g., modeling the data and running regression analyses). Once I model the fMRI data for each individual dataset, I can then analyze the group-level data in AFNI as well. I run contrasts on the experimental conditions of interest, and then plot the resulting statistics heat maps on a standardized brain template. These statistics heat maps are what appear as the areas of color on the brain, and show which areas of the brain had statistically significant patterns of activity for the experimental conditions in the contrast.


### E-prime
This is a software program used for programming and presenting computer-based experiments. It is derived from Visual Basic. Most of the programming in e-prime can be accomplished through its GUI, but more advanced experiments incorporate inline code written by the researcher. I have regularly used e-prime, including writing inline code, throughout graduate school. For example, my dissertation involves a rhythmic performance task that requires the participant to listen to sequences of metronome sounds, and tap along on a button box at the specified rhythm. At the end of the metronome sequence, the participant is presented with a series of three questions asking about the focus of their attention. Based on their response to the first question, the script then jumps to the following questions or to the next metronome sequence. I also programmed a script to present a practice session at the beginning of the experiment. The script calculates performance accuracy across the different metronome sequences, and will either repeat the practice session or continue forward depending on the individual's performance.

### Excel
I use Excel regularly with small datasets to organize data, calculate descriptive statistics, and plot trends in data. 

### SQlite
I started using SQLite recently to establish a local relational database at Georgia Tech's imaging research center. The goal of our database it to store a large number of MRI scans from adults and children who participate in our center's research. Different tables are used to store 1) identifying participant information, 2) de-identified information on the participants, including general health and demographic data, and 3) information about each MRI protocol. These tables are linked and if a particular researcher wants to acquire a subset of the data based on specific criteria, I can search the database for this and pass on the de-identified information and corresponding MRI data.








