Welcome to the TurbineDAQ wiki!

## Running 

TurbineDAQ is designed to be portable, i.e., it does not need to be installed. Simply clone the repository and execute `turbinedaq.py` (with Python 2.7 32-bit on Windows). 


## Creating a new project

1. Fork the [TurbineDAQ project template repo](https://github.com/petebachant/TurbineDAQ-project-template). 
2. Edit `Config/turbine_properties.json` with a text editor to reflect the turbines to be used in the experiment.
3. Create CSVs of test matrix sections in `Config/Test plan`. This can be done with a text editor or spreadsheet application (be sure to export to CSV, not e.g. *.xlsx). Note that currently run numbers should start from zero, until [issue #56](https://github.com/petebachant/TurbineDAQ/issues/56) is fixed. 