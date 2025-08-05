**Steps** 
- Build Foundation Model (object detection model, at least binary classifier)
- How could we integrate synthetic data 
- Multispectral Enhancement (Add multispectral capabilities)
- Satellite Integration (Scale to satellite imagery)
- Integrate with meteorological data

### Possible Research Questions
- How could synthethic data be leveraged to improve fire detection?
- How can multimodal fusion of RGB, thermal/IR, LiDAR, and multispectral imagery improve early fire detection, especially in visually complex environments
- Can a model trained on UAV data (FireMan-UAV-RGBT, FLAME 2) generalize to satellite data for early-stage detection, and vice versa


### Fire recognition datasets
- [Fire Man UAV Finland](https://zenodo.org/records/13732947)
  - Video frames (RGB + Thermal)
  - YOLO‑format bounding boxes
  - Object detection, multimodal fusion

- [D-Fire](https://github.com/gaiasd/DFireDataset?tab=readme-ov-file)
  - RGB still images
  - 21 500 images
  - YOLO bounding-boxes 
  - Object detection (fire/smoke)

- [FLAME 2](https://ieee-dataport.org/open-access/flame-2-fire-detection-and-modeling-aerial-multi-spectral-image-dataset?check_logged_in=1)
  - Video frames (RGB + IR)
  - Frame-wise fire/smoke binary
  - Best for Classification, segmentation
  - per-frame labels only; no pixel masks by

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

