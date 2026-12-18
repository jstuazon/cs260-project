# CS 260 Project: Evaluating Prompting-based Detection of Requirements Quality Defects
By: Justin Philip S. Tuazon

Submitted in partial fulfillment of the requirements of CS 260 under Dr. Susan Pancho-Festin

1st semester, A.Y. 2026-2027

University of the Philippines Diliman

# About
This repository contains relevant artifacts in the preparation of the project, Evaluating Prompting-based Detection of Requirements Quality Defects.

# Repository Structure
The repository contains several directories
1. The directory `input_data` contains the raw dataset, as well as the processed datasets. The processed datasets are the ones that served as direct inputs to execution scripts.
2. The five approaches discussed in the paper have the corresponding folders:
    - The directory `prompting` contains the scripts and the outputs for the zero-shot and few shot approaches.
    - The directory `frozen_feature_extractor` contains the scripts and the outputs for the frozen feature extractor approach.
    - The directory `light_fine_tuning` contains the scripts and the outputs for the lightweight fine-tuning approach.
    - The directory `full_fine_tuning` contains the scripts and the outputs for the full fine-tuning approach.
3. The directory `evaluation` compiles the results from the different approaches. It also contains the evaluation script (i.e., evaluating the outputs of the approaches), as well as the outputs of the evaluation (e.g., figures).

# Usage
In general, the folders for the approaches are standalone and independent. The main and only script in each folder is the corresponding `.ipynb` file. The `.ipynb` file is the main and only entry point for running the approach. To run the `.ipynb` file of an approach, simply edit the constants `BASE_FOLDER`, `TRAIN_DATA_FILE`, `TEST_DATA_FILE`, and `OUTPUT_PATH` accordingly, in the `Constants` section of the notebook.

Meanwhile, for the evaluation phase, the main and only script in the corresponding folder is the lone `.ipynb` file. The evaluation notebook references the root folder (i.e., the folder where the notebook is located). As such, simply reproduce the structure inside the `evaluation` directory and run the notebook. Note that the `predictions` and `results` subdirectories must be populated with the corresponding files. However, the `figures` subdirectory is populated by the outputs of the notebook, as well as the `stat_tests` directory inside `results`. Note that the files placed in the `predictions` and `results` subdirectories were taken from the outputs of the different approaches (e.g., from `prompting`) and named accordingly. Moreover, the `.xlsx` files in the root of `evaluation` must be included at the top-level of the `evaluation` directory. These are the processed datasets taken from `input_data`.

The `requirements.txt` file contains the `Python` dependencies. Simply run `%pip install -r requirements.txt` in an appropriate notebook cell to install the dependencies.
