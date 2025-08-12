# TinyTroupe with UV Setup

This is a customized setup of [Microsoft's TinyTroupe](https://github.com/microsoft/tinytroupe) using [UV](https://docs.astral.sh/uv/) instead of conda for Python environment management.

## What's Different

- Uses **UV** for faster package management instead of conda
- Python 3.10 virtual environment created with `uv venv`
- All dependencies installed via `uv pip install -e .`
- Ready for development with editable installation

## Quick Start

1. **Activate the environment:**
   ```bash
   source .venv/bin/activate
   ```

2. **Set up API keys** (required):
   
   For OpenAI:
   ```bash
   export OPENAI_API_KEY="your-key-here"
   ```
   
   Or for Azure OpenAI:
   ```bash
   export AZURE_OPENAI_KEY="your-key-here"
   export AZURE_OPENAI_ENDPOINT="your-endpoint-here"
   ```

3. **Test the installation:**
   ```bash
   python -c "import tinytroupe; print('✅ TinyTroupe ready!')"
   ```

4. **Run examples:**
   ```bash
   jupyter lab
   # Open any notebook in the examples/ folder
   ```

## Configuration

Copy the example config if you want to customize settings:
```bash
cp examples/config.ini .
# Edit config.ini to customize model, API type, etc.
```

## Original Documentation

See the main [README.md](README.md) for complete TinyTroupe documentation, examples, and usage instructions.

## UV Benefits

- **Faster installs**: UV is significantly faster than pip/conda
- **Better dependency resolution**: More reliable dependency management
- **Lighter weight**: No need for full conda installation
- **Modern tooling**: Built with Rust for performance

---

*This setup maintains full compatibility with the original TinyTroupe while providing a modern Python development experience.*
