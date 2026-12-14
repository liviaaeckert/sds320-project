# Road Surface Types in the Area of Solothurn
---
## Short summary

This is the GitHub repository for my project Surface Types in the Area of Solothurn. A project conducted in the frame of the course SDS320 at the University of Zurich in the autumn semester 2026.

---
## Research question

In the area of Solothurn, to what extent can Geo AI, especially semantic segmentation, be used and trained to distinguish between natural and hard road surfaces ?

---
## Data sources

- SWISSTLM3D Version 2.4: provided by the Federal Office of Topography swisstopo, accessible at https://www.swisstopo.admin.ch/en/landscape-model-swisstlm3d, from 2026 (which does still contain for the Canton of Solothurn the data from 2024, for more information please check the report), vector data, publicly accessible 
- SWISSIMAGE RS: provided by the Federal Office of Topography swisstopo, made accessible through ETH library, from 2024 for the inquired AOI, raster data, not publicly accessible

*For more specific data descriptions, please refer to the README file in the data folder. This you can find by [looking at the data README](data/README.md)*

---
## Methods

This project is based on GeoAI's semantic segmentation. Several approaches have been tested. This GitHub Repository shows the final model. <br>
It relies on the labels 'hard' and 'natural' as preeliminarily defined by the SWISSTLM3D dataset. After creating a mosaic of the SWISSIMAGE RS data, the road layer clipped to on it and class values of 0 (hard) and 1 (natural) assigned. The AOI was split in the middle into a train area (western half) and a test area (eastern half) to account for the large forested patch in the middle of the AOI. How this looks like you can see in the [visualization of the area split](results/figures/map1_ground_truth.png). For the training area tiles were created and exported. The geoai semantic segmentation model was run for 5 epochs with a resnet18 encoder at a learning rate of 0.001 with a batch size of 8 and a validation split of 0.2. The choice in the resnet 18 encoder because it is said to be a little faster than the default encoder resnet34 suggested in the course. Then training model was evaluated and infered to the test area. <br>

*Please note that this is an adjusted model version to the one presented in the final presentation in class on the 8th of December 2026* 

---
## Repository structure

Explain the main folders and important files. ADD RESULTS FOLDER

- The data folder contains both raw data and processed data. Due to the size of the datasets both data/raw and data/processed are in the gitignore.
- The notebooks show the different sections of the project. They are ennumerated in the order to be run and labeled according their consequence of running. 
- The model data folder contain both the unet outputs as well as corresponding evaluation figures and graphs.
- The environement lists all important packages and things that need to be installed to run this repository.

---
## How to run

The environment first installs the relevant jupyter packages to run the notebook, then introduced geospatial packages specifically before adding python environements and cloud accesses. In the end pip is introduced to handle certain for the GeoAI dependencies. Is a copy of the environment file provided in the SDS320 course. Only *boto3, s3fs, awscli* were removed since this project does not use these cloud storages. <br>
You can run the notebooks according to their ennumeration. Further details on the procedure and what the notebooks are doing exactly is listed within the notebooks themselves. 

---
## Results

Generally geoai semantic segmentation is good at classifing road surface types of already known roads. The final validation numbers of training summary are the following:
- IoU: 0.719
- F1: 0.834
- Precision: 0.822
- Recall: 0.867
- Validation loss: 0.362

Infering the training to the test area leads to the following (higher values highlighted in bold): 

| class | precision | recall | F1-Score | IoU |
| :------:|  :------:| :------:| :------:| :------:|
| hard | **0.946**	| 0.807	| **0.871**	| **0.772** |
| natur | 0.752 |	**0.927** |	0.830	|0.710|

This shows that hard surfaces are much preciser predicted than natural surfaces. In contrast, natural road surfaces are good at being identified, yet its precision in prediction is weaker, indicating more false positives. A visualization of the map can be seen [here](results/figures/map2_test_area.png).

---
## Limitations

- This project is limited in that it only looks at a small AOI. Future projects might want to try and transfer the model to different areas of Switzerland. 
- There is a strong class imbalance of hard vs. natural surface types with hard surface types being dominant. Different weights should applied and tested to compensate for this imbalance of training data. Here again a larger AOI might as well compensate for this effect.
- Since the SWISSTLM3D stores roads as lines which were buffered, these buffers are prone to errors. It could be that in reality such streets are much wider or narrower and that the buffers now assign an area which is not part of the road to the road which in turn will result in a wrong classification.
- There is no extensive comparision of hyperparameter changes. Consequently, future research should try different encoders (e.g. resnet34), different learning rates, different tile sizes and different epoch numbers and compare them against each other to determine which is the most efficient combination. 
- The model is only trained to distinguish between already known paths in the SWISSTLM3D data set. Any road or path newly constructed or informally walked is not part of the model.
- The model is only trained in one year (2024). Extending this analysis to different years and differnt seasons might be beneficial to feed the model with more input information.
- So far a pixel regression is missing from this model. Having one could enhance a better understanding of the area. 
- Initially, the idea was explored to hand-label polygons of known paths and compare and contrast it the semantic segmentation model based on the SWISSTLM3D labels. The attempts at performing such an analysis were only limitedly successful. Due to missing ground truth data and limited time capacity this model's approach was not inferred. Further investiation might be needed and this limited approach could serve as an entry point for future research.
- GeoAI export tiff function was tried, however the kernel crashed multiple times. That is why I tried to export the tiles with rasterio only. GPU-Colab might mititage this issue and enable faster and more efficient training.  

---
## Further references consulted in the frame of this project
- https://hendrikwulf.github.io/sds320-jb/
- https://tech.stdl.ch/PROJ-ROADSURF/#23-swissimage-rs
- https://www.swisstopo.admin.ch/en/landscape-model-swisstlm3d
- https://www.swisstopo.admin.ch/de/orthobilder-swissimage-10-cm
- https://opengeoai.org/workshops/semantic/semantic_segmentation/?h=semant#environment-setup

---
## AI use

In this project, ChatGPT 6, Claude Sonnet 5.5 and Claude Opus 5.5 were used for coding assistance, debugging code, suggestions for possible approaches for data 
processing and analysis and generally enhancing my coding and programming knowledge. AI-generated content was reviewed, edited and validated. 

---
## Licence and citation

Although this repository is publicly available for now, it is mainly to enable the grading of this project. I do not specifically wish that this project code, figures and data is reused. However, it is publicly accessible and can be reused provided citations are made correctly and in line with the Nutzungsbedinungen from Federal Office of Topography swisstopo.
