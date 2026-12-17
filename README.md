# Diabetes Classification: Random Forest vs XGBoost, built with ChatGPT and Claude

MSc Data Science, Machine Learning and Neural Networks (7PAM2021), individual assignment.
Student: Surya Prakash Vaddewata (25011513)

## Files
| File | Description |
|---|---|
| `claude_version.ipynb` | Full pipeline written by Claude (Sonnet 5.5): cleaning + EDA, baseline models, tuning + evaluation |
| `chatgpt_version.ipynb` | The same three stages written by ChatGPT (GPT-5.6 Luna), using identical prompts |
| `MLNN_assignment_data_2026A.xlsx` | The raw dataset provided for the assignment |

## How to run the notebooks

Both notebooks are made for Google Colab. Open a notebook in Colab and use **Runtime → Run all**.
You will need the dataset file `MLNN_assignment_data_2026A.xlsx`, which is included in this repo. Download it first so you can upload it when the notebook asks.

### Claude version (`claude_version.ipynb`)
1. When asked, upload `MLNN_assignment_data_2026A.xlsx`.
2. That's it. Stage 1 saves `diabetes_cleaned.csv`, and stages 2 and 3 find it automatically in the same session.

### ChatGPT version (`chatgpt_version.ipynb`)
1. When stage 1 asks, upload `MLNN_assignment_data_2026A.xlsx`.
   Stage 1 saves the cleaned data in the Colab folder `diabetes_cleaning_eda_outputs/` and also downloads the files to your computer.
2. **Note:** stage 2 looks for `diabetes_cleaned_for_modeling.csv` in the main Colab folder, not in `diabetes_cleaning_eda_outputs/`, so it will ask you to upload it.
   Upload `diabetes_cleaned_for_modeling.csv` from your Downloads folder (stage 1 downloaded it automatically).
3. Stage 3 then runs on its own, using the file saved by stage 2.

I have kept the code exactly as each AI tool wrote it, so this upload step is part of the comparison (see the report).
