# NYC taxi tip prediction with NVIDIA

I compared CPU and NVIDIA T4 performance on 2,298,343 cleaned NYC taxi trips in Google Colab. The measured stages took 24.64 seconds on CPU and 14.11 on GPU, a 1.75 times speedup in this run.

Adapted from the [Google and NVIDIA codelab](https://codelabs.developers.google.com/accelerated-ml-with-gpus). The Enterprise L4 was unavailable, so I ran the exercise on a T4 in regular Colab. The benchmark excludes package setup and download time.

## Results

Model | Tip RMSE in dollars
:---|---:
Linear regression | 2.4319
Random forest | 2.3046
XGBoost | 2.2791
Ensemble | 2.2784

The ensemble weights were fitted to the predictions being scored. The small improvement needs independent validation. The forest produced a Treelite compatibility warning but completed.

## Reproduce

Open the notebook in a fresh Colab GPU session. The example downloads public January 2024 yellow taxi data. The last cell removes the temporary data directory. Use a fresh session with no existing data folder.

Code adapted from Google under the Apache License 2.0. This copy removes runtime data and replaces the introduction.

OpenAI Codex assisted with troubleshooting, validation and documentation.

[View notebook](taxi-tips.ipynb)
