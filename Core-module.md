By "**Core module**" we refer to the essential component of our project dedicated to training the agents. This module, crafted in Python, focuses on the critical task of model training, laying the foundation for the development of intelligent agents.

## Prerequisites

* Python 3.11 (https://www.python.org/downloads/)
* Required Python packages listed in `requirements.txt`

## Setup

1. **Verify Python Version:** Ensure you have Python 3.11 installed. You can check the version by running `python3 --version` in your terminal.
2. **Install Dependencies:** Navigate to the `core` directory of the cloned repository. Install the required Python packages using pip:

```bash
pip install -Ur requirements.txt
```

3. **Install Pre-commit Hooks _(Developers only)_:**

```bash
pre-commit install
```

4. **Create Environment File:** Copy the provided `env.template` file and rename it to `.env` inside the `core` directory.
5. **Set Configuration Values:** Edit the `.env` file and provide values for the configuration settings as prompted by the comments within the file. 
Additional configuration options can be found in `settings.yaml` file.

**Optional: GPU Acceleration**

This project uses PyTorch. If you want to leverage GPU acceleration for faster processing, refer to the PyTorch installation instructions for your specific hardware setup: https://pytorch.org/get-started/locally/
