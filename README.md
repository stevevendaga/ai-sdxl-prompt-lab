# AI image prompting with controlled SDXL seeds

A text-to-image notebook explores prompt wording using SDXL Turbo and automatic device selection.

[Read the notebook](main.ipynb)

## Try it

Render a classroom in two lighting conditions using a fixed seed. Compare shadows and composition.

## Setup

Copy `.env.example` to `.env` and fill in HF_TOKEN. Keep this file local.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```
