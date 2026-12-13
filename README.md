# Road Surface Types in the Area of Solothurn
---
## Short summary

This is the GitHub repository for my project Surface Types in the Area of Solothurn. A project conducted in the frame of the course SDS320 at the University of Zurich in the autumn semester 2026.

---
## Research question

In the area of Solothurn, to what extent can Geo AI, especially semantic segmentation, be used and trained to distinguish between natural and hard road surfaces?

---
## Data sources

- SWISSTLM3D Version 2.4: provided by the Federal Office of Topography swisstopo, accessible at https://www.swisstopo.admin.ch/en/landscape-model-swisstlm3d, from 2026 (which does still contain for the Canton of Solothurn the data from 2024), vector data, publicly accessible 
- SWISSIMAGE RS: provided by the Federal Office of Topography swisstopo, made accessible through ETH library, from 2024 for the inquired AOI, raster data, not publicly accessible

For more specific data descriptions and how it data was used, please refer to the README file in the data folder.

---
## Methods Briefly explain the main workflow and method choices. (explain encoder, learing rate and batch size)

This project is based on GeoAI's semantic segmentation. Several approaches have been tested. This GitHub Repository shows the final model. It relies on the labels 'hard' and 'natural' as preeliminarily defined by the SWISSTLM3D dataset. After creating a mosaic of the SWISSIMAGE RS data, the road layer clipped to on it and class values of 0 (hard) and 1 (natural) assigned. The AOI was split in the middle into a train area (eastern half) and a test area (western half). Respective tiles were created and exported and the semantic model was run for 10 epochs at a DEFINE ENCODERS HERE. Afterwards the model was evalued, infered, poligonized and mapped. 

---
## Repository structure

Explain the main folders and important files. ADD RESULTS FOLDER

- The data folder contains both raw data and processed data. Due to the size of the datasets both data/raw and data/processed are in the gitignore.
- The notebooks show the different sections of the project. They are ennumerated in the order to be run and labeled according their consequence of running. 
- The model data folders contain both the unet outputs as well as corresponding evaluation figures and graphs.
- The environement lists all important packages and things that need to be installed to run this repository.

---
## How to run

The environment: EXPLAIN
You can run the notebooks according to their ennumeration. Further details on the procedure can be found within the notebooks.

---
## Results

Summarise the key result and link to important figures or outputs.

---
## Limitations

State important limitations, uncertainties or incomplete parts.

- This project is limited in that it only looks at a small AOI. Future projects might want to try and transfer the model to different areas of Switzerland. 
- There is a strong class imbalance of hard vs. natural surface types with hard surface types being dominant. Different weights should applied and tested to compensate for this imbalance of training data. Here again a larger AOI might as well compensate for this effect.
- Different learning rates should be tested to determine which learning rate is the most efficient one.
- The number of epochs should be increased to see if the model will perform better. 
- Initially, the idea was explored to hand-label polygons of known paths and compare and contrast it the semantic segmentation model based on the SWISSTLM3D labels. The attempts at performing such an analysis were only limitedly successful. Due to missing ground truth data and limited time capacity this model's approach was not inferred. Further investiation might be needed and this limited approach could serve as an entry point for future research.
- GeoAI export tiff function was tried, however the kernel crashed multiple times. That is why I tried to export the tiles with rasterio only. CPU Colab might mititage this issue. 

---
## Further references consulted in the frame of this project
- https://hendrikwulf.github.io/sds320-jb/
- https://tech.stdl.ch/PROJ-ROADSURF/#23-swissimage-rs
- https://opengeoai.org/workshops/semantic/semantic_segmentation/?h=semant#environment-setup

---
## AI use

In this project, ChatGPT 6 and Claude Sonnet 5.5 were used for coding assistance, debugging code and enhancing my understanding. AI-generated content was reviewed, edited and validated. 

---
## Licence and citation

Although this repository is publicly available for now, it is mainly to enable the grading of this project. I do not specifically wish that this project code, figures and data is reused. However, it is publicly accessible and can be reused provided citations are made correctly and in line with the Nutzungsbedinungen from Federal Office of Topography swisstopo.
