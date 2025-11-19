# Installing PyTorch, TensorFlow, and JAX on Apple Silicon

## Python Version Compatibility

**Recommended**: Python 3.11 or 3.12 for best compatibility.

**Python 3.13**: Supported but requires latest package versions (see notes below).

## Setup

Create a virtual environment and update pip:

```bash
$ python3 -m venv .venv
$ source .venv/bin/activate
$ pip install -U pip
```

## Install PyTorch

```bash
$ pip install torch torchvision torchaudio
```

PyTorch natively supports Apple Silicon MPS (Metal Performance Shaders).

## Install TensorFlow

```bash
$ pip install tensorflow
```

**Note**: As of TensorFlow 2.16+, the unified `tensorflow` package works natively on Apple Silicon with Metal acceleration. The separate `tensorflow-macos` and `tensorflow-metal` packages are no longer needed and have been deprecated.

## Install JAX with Metal (MPS) Support

### For Python 3.11 / 3.12:

```bash
$ pip install jax-metal
```

This will install compatible versions of JAX, JAXlib, and ml_dtypes automatically.

### For Python 3.13:

```bash
$ pip install --upgrade jax-metal
```

**Important**: Python 3.13 requires the latest versions of JAX packages. If you encounter compatibility issues with Python 3.13, consider using Python 3.11 or 3.12 instead.

**Note on JAX MPS Support:**
- JAX uses the METAL backend to access Apple Silicon GPUs (MPS - Metal Performance Shaders)
- The `jax-metal` package provides the Metal plugin for JAX
- JAX will automatically detect and use the Metal device if available
- You can explicitly select devices using `jax.devices("gpu")` for Metal or `jax.devices("cpu")` for CPU
- JAX's Metal support is experimental but provides significant performance improvements on Apple Silicon

### Troubleshooting

If you encounter the error `AttributeError: module 'pkgutil' has no attribute 'ImpImporter'`:
- This is a Python 3.13 compatibility issue with older package versions
- Solution: Use `pip install --upgrade jax-metal` to get the latest compatible versions
- Alternative: Use Python 3.11 or 3.12 for better compatibility with all packages

