# # When to Send Out Staff and How Many Bikes to Put Out

CS-430 Machine Learning, Final Project (individual)

## Research question
Can a bike-sharing operator in Washington, DC predict hourly rentals from time of day, calendar, and weather accurately enough to decide when to schedule staff and how many bikes to put out?

## Summary
Supervised regression on the Capital Bikeshare hourly data (2011-2012, 17,379 rows). I compared a mean baseline, Linear Regression, Random Forest, and a tuned Gradient Boosting model on a random 80/20 split. Random Forest performed best (RMSE 70.4, MAE 46.0, R² 0.844, compared with a baseline RMSE of 178.0). Hour of day was the most important feature, and errors were largest at the commute peaks (8 AM, 5 PM, 6 PM).

## Files
- `CS430_FinalProject___When_to_send_out_staff_and_how_many_bikes_to_put_out.ipynb`: the full analysis (exploration, preparation, models, interpretation, answer)
- `CS430_IndependentFinalProject_WrittenReport.pdf`: written report
- `bike_sharing_hour.csv`: dataset
- `bike_sharing_Readme.txt`: the dataset's original readme

## How to run
1. Open the notebook in Google Colab (or Jupyter).
2. Upload `bike_sharing_hour.csv` and update the file path in the "Load the Dataset" cell. The notebook currently reads it from Google Drive at `/content/drive/MyDrive/Colab Notebooks/FinalProject/`, so change the path to wherever the file is.
3. Run all cells from top to bottom (Runtime > Run all). The grid search takes about a minute.
4. Requires Python 3 with pandas, numpy, matplotlib, and scikit-learn. All are preinstalled in Colab. A random seed of 42 is used wherever randomness is involved.

## Data
Bike Sharing Dataset, UCI Machine Learning Repository. Fanaee-T, H., & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*. CC BY 4.0.

## AI use statement
I used AI tools (Claude and Gemini in Colab) to explain concepts, help plan the structure of the project, suggest code, and help debug errors. I ran, checked, and edited all the code myself, and I understand and can explain everything in the notebook and report. [Add anything specific, for example: AI helped me find that my first run had leaked the target into the features.]
