# Wangyi Li · Charlotte

Biomedical Engineering at the University of Hong Kong

I work with EEG signals and computational models. One question connects my projects. When a result changes, how much comes from the signal, and how much comes from the way we process it?

## Selected work

### [Does a motor imagery decoder work on a new person?](https://github.com/lwyCHLT/motor-imagery-eeg-generalization)

I compared two ways of splitting 225 EEG trials from five people. A CSP + LDA decoder averaged **67.98% balanced accuracy** on new runs from familiar participants and **53.20%** on participants held out entirely. The repository includes the individual scores and code to check each prediction.

![Five participants, two ways to test an EEG decoder](pilot.png)

### [Can a streaming filter reproduce a continuous recording?](https://github.com/lwyCHLT/realtime-biomedical-signal-processing)

A 64-channel EEG replay matched the continuous causal filter sample for sample. The toolkit measures processing time separately from queueing and shows what happens when the consumer falls behind.

### [How much computation does a firing-rate sweep need?](https://github.com/lwyCHLT/computational-neuroscience-lif-models)

For experiments that need only spike counts, a batched simulation took **0.087 s** versus **1.836 s** for individual voltage traces on the test host. Both methods returned identical counts across 256 input currents.

---

**Tools** · Python, NumPy, SciPy, MNE, scikit-learn and PyTorch
