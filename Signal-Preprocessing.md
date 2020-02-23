Before the data extraction, a preprocessing step is applied by performing a baseline removal; to compute the baseline of the signal, two consecutive median filters of 200-ms and 600-ms is applied and then,this baseline is substracted to the original signal obtaining the baseline corrected ECG signal.

```  
baseline = medfilt(MLII, 71) 
baseline = medfilt(baseline, 215) 

# Remove Baseline
for i in range(0, len(MLII)):
    MLII[i] = MLII[i] - baseline[i]

# TODO Remove High Freqs

# median_filter1D
baseline = medfilt(V1, 71) 
baseline = medfilt(baseline, 215) 

# Remove Baseline
for i in range(0, len(V1)):
    V1[i] = V1[i] - baseline[i]
```  
