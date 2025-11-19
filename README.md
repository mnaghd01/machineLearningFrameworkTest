# Installing PyTorch, TensorFlow, and JAX on Apple Silicon

Create a virtual environment and update pip:

```
$ python3 -m venv .venv
$ source .venv/bin/activate
$ pip install -U pip
```

Install Torch:

```
$ pip install torch torchvision torchaudio
```

Install TensorFlow:

```
$ pip install tensorflow tensorflow-macos tensorflow-metal
```

Install JAX with Metal (MPS) support for Apple Silicon:

```
$ pip install jax-metal ml_dtypes==0.2.0 jax==0.4.26 jaxlib==0.4.26
```

**Note on JAX MPS Support:**
- JAX uses the METAL backend to access Apple Silicon GPUs (MPS - Metal Performance Shaders)
- The `jax-metal` package provides the Metal plugin for JAX
- JAX will automatically detect and use the Metal device if available
- You can explicitly select devices using `jax.devices("gpu")` for Metal or `jax.devices("cpu")` for CPU
- JAX's Metal support is experimental but provides significant performance improvements on Apple Silicon

