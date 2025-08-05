### Research Question
- Use data from FireMan-UAV-RGBT that is recorded in Finland and FLAME 2 which is from Arizona
- Train 1 network with FireMan and the other with FLAME
- For each network, do forward pass for both datasets and record last embedding vector and classification 
- Check if there is a difference between embeddings and if there is a difference in performance 
- H0: There is NO difference in performance and embedding results between datasets 
- H1: There IS a difference in performance and embedding results between datasets 
- In essence, we want to see how these models generalize across different geographies. That information is needed in order to know whether we can use those models on the region of Serbia, or do we need to train the models on local images. 

#### Other possible research questions
- How could synthethic data be leveraged to improve fire detection?
- How can multimodal fusion of RGB, thermal/IR, LiDAR, and multispectral imagery improve early fire detection, especially in visually complex environments
- Can a model trained on UAV data (FireMan-UAV-RGBT, FLAME 2) generalize to satellite data for early-stage detection, and vice versa


### Fire recognition datasets
- [Fire Man UAV Finland](https://zenodo.org/records/13732947)
  - Video frames (RGB + Thermal)
  - YOLO‑format bounding boxes
  - Object detection, multimodal fusion

- [FLAME 2](https://ieee-dataport.org/open-access/flame-2-fire-detection-and-modeling-aerial-multi-spectral-image-dataset?check_logged_in=1)
  - Video frames (RGB + IR)
  - Frame-wise fire/smoke binary
  - Best for Classification, segmentation
  - per-frame labels only; no pixel masks by

- [D-Fire](https://github.com/gaiasd/DFireDataset?tab=readme-ov-file)
  - RGB still images
  - 21 500 images
  - YOLO bounding-boxes 
  - Object detection (fire/smoke)


- [Wildfire Satellite Images](https://www.kaggle.com/datasets/abdelghaniaaba/wildfire-prediction-dataset/data)
  - Satellite image patches
  - Binary classification: flame/no_flame
  - 42,850 images


- [The Wildfire dataset](https://www.kaggle.com/datasets/elmadafri/the-wildfire-dataset/data)
  - Still images (RGB only)
  - Binary classification: flame/no_flame
  - 2,700 images


### Repos
- [Wildfire-Prediction-from-Satellite-Imagery](https://github.com/doguilmak/Wildfire-Prediction-from-Satellite-Imagery)
- [Wildfire detection YOLO](https://github.com/AlimTleuliyev/wildfire-detection)
- [FLAME2 code implementation](https://ieeexplore.ieee.org/document/9953997/algorithms?tabFilter=code#algorithms)


### Product Life Steps
- Build Foundation Model (object detection model, at least binary classifier)
- Check if it works across geographies
- How could we integrate synthetic data 
- Multispectral Enhancement (Add multispectral capabilities)
- Satellite Integration (Scale to satellite imagery)
- Integrate with meteorological data


### Final Product Vision
- Early warning system that would use satellite images to identify regions with exceptional dryness and heat, and that would be integrated with meterological data. So if for example, if region A has very high dryness/heat, and there is a lot of wind and no rain, that would set off an alarm
- High-fidelity RBG and Thermal cameras are installed in key locations to constantly monitor threats
- That would inform local and regional authorities on where to divert resources
- One of those resources are drones with RGB and thermal cameras. They could scan an area in a systematic way and precisely identify the locations and the scope of the fires


### Project pitch for research funding and investment 
- Serbia does not have any early warning wildfire system
- The return on such an investment would be very good
- Research is lacking in terms of evaluting model generelazation on different geographies
- Funds are needed for high performance model training, developing prototype product and collaborating with experts in the field of forestry, meteoralgy, drone operators and on-the-ground firefighters