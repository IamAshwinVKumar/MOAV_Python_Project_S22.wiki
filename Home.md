Welcome to the MOAV_Python_Project_S22 wiki!

# Prediction model for WWTP parameters (GUI)

***

> ***Motivation***: The rapid urbanization and the increasing wastewater discharge demands improving the efficiency of wastewater treatment plants (WWTP).This can help reduce operating costs and helps towards sustainable goals. Machine learning is considered the latest solution for exploring the possibilities of improving WWTP operating status in future period by modelling. The primary indicators that affects the WWTP's efficiency are influent Chemical oxygen demand (COD), Nitrate concentration etc. Predicting the COD values can give us an idea about the energy consumption of the WWTP.  

> ***Objective***: To predict COD parameter of WWTP using random forest model, display plot of recorded and predicted values using a GUI. 

> ***Python libraries***: pandas, matplotlib, tkinter, sklearn

Web URL to our Git Repository
```
https://github.com/IamAshwinVKumar/MOAV_Python_Project_S22.git
```
## Theory
### Random Forest model (RF) 
Leo Breiman and Adele Cutler are the creators of the widely used machine learning technique known as random forest, which mixes the output of various decision trees to produce a single outcome. Its widespread use is motivated by its adaptability and usability because it can solve classification and [regression problems](https://en.wikipedia.org/wiki/Regression_analysis).

## List of files:
1. `config.py` : Used to serve as an initial setting to call all necessary libraries and global variables.
2. `Data_handling.py`: Custom class for data handling.
3. `main.py`: Script responsible for the main functions.
4. `plot.py`: Custom class to plot the recorded and predicted value of Chemical oxygen demand(COD) parameter.
5. `log_file.py`: Used for recording events in a Log file.
6. `GUI.py`: The Graphical user interface(GUI), a stand-alone script incorporating all the programs.

## Running Instructions:
Firstly, we need to run `Data_handling.py` to extract the collected time series data starting from 2006 to 2021 (Source:ISWA) and combine the sorted data in one Excel file. Then, `main.py` is used to calculate the prediction model called "Random Forest model (RF Model)". The purpose of `main.py` is to split the combined data (output of `Data_handling.py`) into two necessary datasets for RF Model calculation: the training dataset and the test dataset. As the output of `main.py`, we are able to calculate the prediction result and the accuracy of our model. With the aim of comparison of the calculated and recorded data, we use `plot.py` in which we got the neat graph of the comparison. Last but not least, using `GUI.py`, the whole process of the prediction project could be checked.
