# SHL Audio Grammar Scoring

## Public Score
Public Score: 0.918

## Approach
- Audio loaded using soundfile
- Extracted MFCC, ZCR, RMS features
- CatBoost Regressor with 5-fold CV
- Evaluated using RMSE and Pearson

## Main Files
- SHL_Audio_Grammar_Scoring.ipynb
- submission.csv
- requirements.txt