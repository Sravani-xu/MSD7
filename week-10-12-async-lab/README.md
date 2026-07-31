# Green AI Trade-Off Analysis

## Experiment Metrics Summary
- **Exp A (50% Data, 50 Epochs):** Accuracy = 87.25%, CO2 = 0.1165g
- **Exp B (50% Data, 100 Epochs):** Accuracy = 87.4%, CO2 = 0.1936g
- **Exp C (100% Data, 50 Epochs):** Accuracy = 88.98%, CO2 = 0.1779g
- **Exp D (100% Data, 100 Epochs):** Accuracy = 89.0%, CO2 = 0.3353g

## Conclusion & Analysis

### 1. Did doubling the dataset size double the accuracy? Did it double the emissions?
No, doubling the dataset size did not double accuracy (it only provided a slight improvement from ~87.25% to ~88.98%). However, emissions roughly doubled because processing twice as many samples required twice as much compute time.

### 2. Did doubling the epochs from 50 to 100 provide a meaningful accuracy boost, or did it just waste electricity?
Doubling the epochs from 50 to 100 provided minimal accuracy gains while doubling total energy consumed and CO2 emitted, meaning extra epochs mostly wasted electricity.

### 3. Which of the 4 models would you deploy to production and why?
**Winning Configuration: Experiment C (100% Data, 50 Epochs).**
- *Reasoning:* Experiment C yields near-optimal accuracy without wasting excess carbon on over-training to 100 epochs.
