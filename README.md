# Road Surface Types in the Area of Solothurn
---
## Short summary

This is the GitHub repository for my project Surface Types in the Area of Solothurn. A project conducted in the frame of the course SDS320 at the University of Zurich in the autumn semester 2026.

---
## Research question

In the area of Solothurn, to what extent can Geo AI, especially semantic segmentation, be used and trained to distinguish between natural and hard road surfaces ?

My area of interest (AOI) is : SPECIFIY COORDINATES HERE

---
## Data sources

List the datasets, providers, access routes, dates, formats and licences where relevant.

- SWISSTLM3D Version 2.4: provided by the Federal Office of Topography swisstopo, accessible at https://www.swisstopo.admin.ch/en/landscape-model-swisstlm3d, DATE, vector data, publicly accessible 

- SWISSIMAGE RS: provided by the Federal Office of Topography swisstopo, made accessible through ETH library, DATE, raster data, not publicly accessible

For more specific descriptions on how the data was used, please refer to the README file in the data folder.

---
## Methods

Briefly explain the main workflow and method choices. (explain encoder, learing rate and batch size)

For this project GeoAI semantic segmentation was used in the following workflow: 
1. Raster data [SPECIFIY WHAT] was inspected and merged into a mosaic tiff
2. SWISSTLM3D's road layer was inspected and clipped to the area of the mosaic tiff
3. Road were assigned respective buffer areas
4. Hard and natural roads were assigned class values of 1 and 2 respectively
5. The AOI was split in the middle into a train area (eastern half) and a test area (western half)
6. Respective tiles were created and exported
7. A semantic segmentation smoke test of only 2 epochs was run to inspect the model
8. A semantic segementation test of 20 epochs was run
9. The model was evaluated
10. The model was inferred
11. And inference was polygonized to be mapped
12. Further validation scores were evaluated and graphs created


---
## Repository structure

Explain the main folders and important files. ADD RESULTS FOLDER

The data folder contains both raw data and processed data, categorized according to vector and raster data.
The notebooks show the different sections of the project. They are ennumerated in the order to be run and labeled according to what they do.



---
## How to run

Explain the environment setup and the order of notebooks or scripts.

---
## Results

Summarise the key result and link to important figures or outputs.

---
## Limitations

State important limitations, uncertainties or incomplete parts.

This project is limited in that it only looks at a small AOI. Future projects might want to try and transfer the model to different areas of Switzerland. 


An further option is the use of hand-labelling polygons of known paths and compare and contrast it the semantic segmentation model based on the SWISSTLM3D labels. The attempts at performing such an analysis were only limitedly successful. Further investiation might be needed. 

---
## Further references consulted in the frame of this project
- https://hendrikwulf.github.io/sds320-jb/
- https://tech.stdl.ch/PROJ-ROADSURF/#23-swissimage-rs

---
## AI use State whether and how AI tools were used, if applicable.

In this project, ChatGPT 6 and Claude Sonnet 5.5 were used for coding assistance, debugging code and enhancing my understanding. AI-generated content was reviewed, edited and validated. 


---
## Licence and citation

Explain how the project code, figures or data may be reused, if applicable.
