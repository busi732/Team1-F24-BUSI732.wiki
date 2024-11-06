**Steps for getting started in Visual Studio**
1. Install Anaconda or Miniconda. 

2. Clone this Repository
* Open VS Code
* Open the terminal
* Clone the repository with this command

"git clone https://github.com/busi732/Team1-F24-BUSI732.git"

"cd Team1-F24-BUSI732"

3. Set Up 732_turbine_env Environment
* Run this command in the terminal to create a new Conda environment

"conda env create -f environment.yml"

4. Activate the Environment
* Run this code in the terminal

"conda activate 732_turbine_env"

5. Add the Environment to Jupyter
* Run this code to ensure the environment is running in Jupyter notebooks

"python -m ipykernel install --user --name=732_turbine_env --display-name "Python (732_turbine_env)""
