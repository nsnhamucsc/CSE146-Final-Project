# README
## Expected Repository Structure:
In the same directory as ```transfer_learning.ipynb```, there should be a directory called data with all the images. The data directory should have two folders within it, one called train and another called test. The notebook is looking to read ```/data/train``` and ```/data/test```. This structure mirrors the structure of the repository in the Kaggle enviroment. 

## Running Training:
To run training, open the Jupyter notebook using Jupyter Lab or Jupyter Notebook and run all but the last cell. Doing so should generate ```vit-l-16-last.pth```, which are the model weights.

## Running Inference: 
To run inference, the weights stored in ```vit-l-16-last.pth``` must be present. These can be obtained in multiple ways. One is to train the model locally and obtain the model weights. The other is to go to the Google Drive link stored in ```google_drive_weights.md```, download the weights, then move them to the directory that ```transfer_learning.ipynb``` is stored in. If ```vit-l-16-last.pth``` is present, then you can run the last cell in ```transfer_learning.ipynb``` to generate the model predictions. The predictions will be saved to ```submission.csv```.

## Leaderboard Screenshot:
![Kaggle Leaderboard](leaderboard.png)