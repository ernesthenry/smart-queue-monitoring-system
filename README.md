# Smart Queue Monitoring System - Project

| Details            |              |
|-----------------------|---------------|
| Programming Language: |  [![Python 3.7](https://img.shields.io/badge/python-3.7-blue.svg)](https://www.python.org/downloads/release/python-370/) |
| Intel OpenVINO ToolKit: |[![OpenVINO 2020.2](https://img.shields.io/badge/openvino-2020.2-blue.svg)](https://software.intel.com/content/www/us/en/develop/tools/openvino-toolkit/choose-download.html)|
| Hardware Used: | Intel(R) Core(TM) i7-8750H CPU @ 2.20GHz |
| Device: | CPU |

This project demonstrates how to detect people in queues (in order to redirect them to shortest queue) using inference on pre-trained neural network with Intel OpenVINO framework.

The purpose of this project is to choose the right hardware suitable for a particular scenario. See [Scenarios.md](Scenarios.md)

## Main Tasks

The following pages will walk you through the steps of the project. At a high level, you will:

- [x] Propose a possible hardware solution
- [x] Build out your application and test its performance using multiple hardware types
- [x] Compare the performance to see which hardware performed best
- [x] Revise your proposal based on the test results

## Proposal Submission per Scenario

- Scenario 1: Manufacturing
    - FPGA

- Scenario 2: Retail Sector
    - CPU and IGPU

- Scenario 3: Transportation
    - VPU

### Results

The application was tested on a number of hardware and the results can be accessed [here.](Choose-the-Right-Hardware.pdf)

## Requirements

### Hardware

-   CPU/IGPU: i5-i7 Intel® Core™ processor with Iris® Pro graphics or Intel® HD Graphics.
-   VPU: [Intel® Neural Compute Stick 2 (NCS2)](https://newsroom.intel.com/news/intel-unveils-intel-neural-compute-stick-2/)
-   FPGA: [Mustang-F100-A10](https://www.qnap.com/en/product/mustang-f100)

### Software

-   [Intel® Distribution of OpenVINO™ Toolkit 2020.1](https://software.intel.com/content/www/us/en/develop/tools/openvino-toolkit.html)

## Usage

### Local
The application can be run locally using this command:

- Download the person detection model from the model zoo, which will produce `.xml` and `.bin` files.
```bash
python /opt/intel/openvino/deployment_tools/open_model_zoo/tools/downloader/downloader.py \
    --name person-detection-retail-0013
```

Run inference:
```bash
source /opt/intel/openvino/bin/setupvars.sh
python person_detect.py \
    --model models/person-detection-retail-0013 \
    --device CPU \
    --video original_videos/Manufacturing.mp4 \
    --output_path results/CPU \
    --max_people 3
```

**Run the different scenarios**
- [Manufacturing_Scenario.ipynb](Manufacturing_Scenario.ipynb)
- [Retail_Scenario.ipynb](Retail_Scenario.ipynb)
- [Transportation_Scenario.ipynb](Transportation_Scenario.ipynb)


**Author:** Kato Ernest Henry
