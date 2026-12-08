### EX10 [PROJECT] Sentimental Analysis on Any Dataset Using Rapidminer
### NAME: Mohanaprabha D
### REG NO: 212225040254
### DATE: 08.12.2026 
### AIM: To create a project for Sentimental Analysis on Any Dataset a Using Rapidminer
### Description: 
<div align = "justify">

### Procedure:
1) ***Import Excel data***
    <p>a. Drag the "Read Excel" operator from the IO folder onto the process canvas.
    <p>b. Double-click on the operator to open its configuration panel.
    <p>c. Specify the path to the Excel file you want to analyze.
    <p>d. Configure options such as sheet selection, header inclusion, etc.
    <p>e. Click on the "Run" button to execute the operator and import the Excel data.
2) ***Perform sentiment analysis with Generate Attributes operator***
    <p>a. Drag the "Generate Attributes" operator from the Operators panel onto the canvas.
    <p>b. Connect the output of the "Extract Sentiment" operator to the input of the "Generate Attributes" operator.
    <p>c. Double-click on the "Generate Attributes" operator to configure it.
    <p>d. Specify a name for the new sentiment attribute you want to generate (e.g., "Sentiment").
    <p>e. Choose the sentiment analysis algorithm, "VADER."
    <p>f. Click on the "Run" button to perform sentiment analysis on the Excel data and generate the sentiment attribute.
3) ***Interpret and export the results***
    <p>a. Analyze the sentiment analysis results from the generated visualizations.
    <p>b. If desired, drag the "Write Excel" operator onto the canvas to export the sentiment analysis results to a new Excel file.
    <p>c. Connect the output of the visualization operator(s) to the input of the "Write Excel" operator.
    <p>d. Configure the file path and other settings for the Excel export.
    <p>e. Click on the "Run" button to export the sentiment analysis results to a new Excel file.

### Output:
<img width="1465" height="742" alt="Screenshot 2026-12-08 151328" src="https://github.com/user-attachments/assets/1d62bfa2-bd8d-4a57-b0c6-71a98f3eaaf1" />

<img width="1223" height="708" alt="Screenshot 2026-12-08 151348" src="https://github.com/user-attachments/assets/86201cf1-7790-4541-8638-11ea24b59b3f" />

<img width="1232" height="645" alt="Screenshot 2026-12-08 151410" src="https://github.com/user-attachments/assets/05213872-6212-4e3b-a9a7-5d100adf7dc1" />

<img width="1225" height="645" alt="Screenshot 2026-12-08 151426" src="https://github.com/user-attachments/assets/17c9d79d-f820-4b51-a092-fddfdb706e7b" />


### Result:
The Sentiment Analysis project was successfully implemented using RapidMiner with the Naive Bayes algorithm. The model achieved an accuracy of 49.17%, and the results were evaluated using a confusion matrix.
