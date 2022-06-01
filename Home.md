Welcome to the pero-ocr wiki!

## Installation

The instructions here document our experience with the installation of the PERO OCR web application.

### Preconditions

We tried the installation on a current Debian GNU stable.

### Install pero-ocr

`pero-ocr` is installed in a virtual Python environment with the following instructions.

```
# Create and enter a base directory for the installation.
mkdir -p ~/src/github/DCGM
cd ~/src/github/DCGM

# Create and activate the virtual Python environment.
python3.9 -m venv venv3.9
source venv3.9/bin/activate

# Get source code for pero-ocr.
git clone https://github.com/DCGM/pero-ocr.git
cd pero-ocr

# Edit setup.py and remove the line for tensorflow-gpu before continuing.
vim setup.py

# Run installation.
pip install .
```
