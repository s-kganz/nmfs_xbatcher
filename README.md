This is a tutorial on using xbatcher for deep learning projects, delivered for the NMFS hack hours on May 8th, 2026.

## Setup

First, clone the repository:
```
git clone https://github.com/s-kganz/nmfs_xbatcher.git
cd nmfs_xbatcher
```
Then, install dependencies. 
**If on Google Colab or a JupyterHub**, add dependencies with the uv pip interface:
```
uv pip install -r pyproject.toml --group remote --no-cache
``` 
**Otherwise**, you can just install to a local venv and run your notebook from there.
```
uv sync --no-dev --group remote
```

You can then follow along in `autoencoder.ipynb`.
