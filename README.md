# \# FlyGuard: Fruit-Fly-Connectome Defect Detection (Experiment)

# 

# I tested whether the real fruit fly brain wiring (FlyWire connectome), run as a

# spiking simulation, can act as a feature extractor for finding defects in product photos.

# 

# \## Pipeline

# 1\. Product photo -> 2 simple image numbers (share of bright pixels, brightness spread)

# 2\. Numbers -> firing rates (Hz) for two groups of input neurons

# 3\. Whole-brain simulation (139,255 neurons) -> output firing rates (a "fingerprint")

# 4\. Classifier on the fingerprint -> good vs defect

# 

# \## Results so far

# \- Synthetic test (24 fake products, 3 types): fly-brain fingerprints 0.86 accuracy,

# &#x20; plain classifier on the raw inputs 1.00. The fly brain keeps the information,

# &#x20; but adds nothing on this easy task.

# \- Real bottle photos: (to be filled in)

# 

# \## Honest notes

# \- The fly connectome has no built-in defect detector. The brain is used as a fixed

# &#x20; feature extractor, and the classifier is trained on its output.

# \- The cartoon/animation idea is a visual metaphor, not part of the measurement.

# \# FlyGuard: Fruit-Fly-Connectome Defect Detection (Experiment)

# 

# I tested whether the real fruit fly brain wiring (FlyWire connectome), run as a

# spiking simulation, can act as a feature extractor for finding defects in product photos.

# 

# \## Pipeline

# 1\. Product photo -> 2 simple image numbers (share of bright pixels, brightness spread)

# 2\. Numbers -> firing rates (Hz) for two groups of input neurons

# 3\. Whole-brain simulation (139,255 neurons) -> output firing rates (a "fingerprint")

# 4\. Classifier on the fingerprint -> good vs defect

# 

# \## Results so far

# \- Synthetic test (24 fake products, 3 types): fly-brain fingerprints 0.86 accuracy,

# &#x20; plain classifier on the raw inputs 1.00. The fly brain keeps the information,

# &#x20; but adds nothing on this easy task.

# \- Real bottle photos: (to be filled in)

# 

# \## Honest notes

# \- The fly connectome has no built-in defect detector. The brain is used as a fixed

# &#x20; feature extractor, and the classifier is trained on its output.

# \- The cartoon/animation idea is a visual metaphor, not part of the measurement.

# 

# \## Credits

# \- Fly brain model: Shiu et al., https://github.com/philshiu/Drosophila\_brain\_model

# \- Connectome data: FlyWire, https://flywire.ai

# \- Images: MVTec AD, bottle category (CC BY-NC-SA 4.0), not included in this repo

