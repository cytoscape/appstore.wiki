This document provides instructions on how to setup an environment that can test and run the Cytoscape App Store via a development server. 

## Requirements

 * Linux or MacOS
 * make
 * git
 * [Miniconda](https://docs.conda.io/en/latest/miniconda.html) or [Anaconda](https://www.anaconda.com/products/individual)

## Cytoscape App Store on Mac/Linux for development/testing

The following commands will setup an environment that can run the tests/code
coverage of this application as well as startup a development server.

1. Open a terminal and run the following to setup Anaconda/Miniconda:

   ```Bash
   conda create -y -n appstore python=3.7
   conda activate appstore
   ```
1. Run the following in the same terminal:
 
   ```Bash
   # In lieu of git one can just download repo and unzip it
   git clone https://github.com/cytoscape/appstore.git
   cd appstore
   
   # currently these instructions only work from chrisdev branch
   git checkout chrisdev

   pip install -r requirements.txt
   ```
   **NOTE:** Currently these instructions only work on code from the `chrisdev` branch of this repo hence the `git checkout chrisdev` command above

   
1. To run unit tests invoke the following:

   ```Bash
   # To run tests
   make test
   ```

1. To start a development webserver run the following:

   ```Bash
   # To start a development webserver 
   make runserver
   ```
   
   On a webbrowser visit http://localhost:8000


For all other options run `make` with no arguments
