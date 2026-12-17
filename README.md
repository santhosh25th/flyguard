\# FlyGuard: Can a Simulated Fruit Fly Brain Carry Defect Information?



An experiment using the real fruit fly connectome (FlyWire, 139,255 neurons) as a fixed

"feature extractor" for finding defective products. Proof of concept, not a production system.



\## Pipeline

1\. Bottle photo -> ResNet18 patch-distance score vs. 209 good training bottles

&#x20;  ("how unlike a normal bottle is this?")

2\. Score -> firing rates (Hz) for two groups of sugar-sensing input neurons

3\. Whole-brain spiking simulation (Shiu et al. model, 0.2 s per image) -> firing rates of 274 neurons

4\. Logistic regression on those rates -> good vs defect



The fly brain is frozen: its connections never change. Only the final classifier is trained.



\## Results

MVTec AD "bottle" test set: 83 images (20 good, 63 defect), 5-fold cross-validation repeated 10 times.



| Method | AUC | Balanced accuracy |

|---|---|---|

| ResNet score (s\_max) alone | 0.999 | 0.960 |

| Plain classifier on the 2 values sent to the brain | 0.998 | 0.963 |

| \*\*Fly brain fingerprints (274 neurons)\*\* | \*\*0.996\*\* | \*\*0.969\*\* |



\*\*What this shows:\*\* the simulated fly connectome carried the defect information through to its

output, matching a plain classifier. It did not improve on it. The detection itself comes

from the ResNet scores.



An earlier attempt with crude hand-made features (bright-pixel share, brightness spread)

gave fly-brain AUC 0.563, close to chance. Better input information was what mattered.



\## Limits

\- Only 20 good test images, one product type, controlled photos.

\- No fixed decision threshold, so the miss rate is not measured.

\- The scoring choice (s\_max) and the input Hz ranges were set while looking at the test set,

&#x20; so the true numbers are probably a bit lower.

\- One 0.2 s simulation per image, about 75 s of compute each, so not real time.



\## Credits

\- Fly brain model: Shiu et al., https://github.com/philshiu/Drosophila\_brain\_model

\- Connectome: FlyWire (https://flywire.ai)

\- Images: MVTec AD, bottle category (CC BY-NC-SA 4.0), not included in this repo

\- The patch-distance scoring is a simplified version of known methods such as PatchCore



\## Future work

Use only the neurons that carry the signal, an accept/reject readout from the fly's feeding

circuit, and fly-style learning rules.

