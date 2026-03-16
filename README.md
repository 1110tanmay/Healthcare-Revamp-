#### Note: window-2 branch has the latest code

# Disease Ontology

Codebase for a new Flutter project for the Disease Ontology Application.
Link: https://rushadw.github.io/asuteam13-healthcare-revamp/

In case there is server error:

1. Clone the project.
2. Switch to window_2 branch.
3. Make sure latest version of python 3 is installed and open terminal in flaskApp directory.
   4a. For mac: run the following commands first:
   i. python3 -m venv path/to/venv
   ii. source path/to/venv/bin/activate
   iii. python -m pip install -r 'requirements.txt'  
   4b. For windows: run the following command = "pip3 install -r 'requirements.txt'.
4. After all the packages are successfuly installed run the following command - "python flask_app.py --host-name=0.0.0.0 --port=5001".
5. Launch the website again.

Hello,

About our project: Abstract—This project focuses on developing an extensive ontology of diseases by combining different healthcare datasets to ensure that access and usability of the data are warranted. We will combine 3 to 4 different datasets, those that involve various health aspects such as age, diagnosis, region etc. into one source where information related to the diseases and more around the same can be queried. The ontology will be hosted on an online server to perform better and scale in the United States. A user-friendly front-end will be built to support an interactive querying experience where the user could select options. These options will build SPARQL queries in the back-end based on their inputs and return relevant data. This project thus intends to give health professionals and researchers a strong tool in analyzing disease patterns toward better health outcomes.

Tech stack that we used: Front-end and logic handling: Flutter/Dart. For the API handling and JSON parsing: Flask. For the backend (Queries): SPARQL. Hosting: Used GRAPHDB for the SPARQL engine. Used Microsoft Azure, for hosting the SPARQL engine.
