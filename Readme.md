Libraries Used:
pandas – for loading and processing CSV files
numpy – for numerical operations
matplotlib & seaborn – for visualizations
sklearn – for preprocessing, train-test split, metrics
torch (PyTorch) – for building and training deep learning models
tqdm – for progress bars during training
warnings – to suppress unwanted warning messages



How to Run the Code:
Make sure the following files are in the same folder (unzipped from the ZIP):
    pirvision_office_dataset1.csv (both datasets were identical)
    team_43.ipynb
    team_43.pth

Open and run the notebook file:
    team_43.ipynb

The model checkpoint will automatically be saved as:
    team_43.pth

You can evaluate the model using the provided function:
    evaluate_model("pirvision_office_dataset1.csv", "team_43.pth")