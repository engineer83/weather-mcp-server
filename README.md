## 🌦️ Weather MCP Server Setup with UV

This guide walks you through installing [UV](https://github.com/astral-sh/uv)—a fast Python package manager—and running your weather server.

---

### 📦 Step 1: Install UV

UV is a drop-in replacement for pip and virtualenv, optimized for speed and reliability.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

> ✅ This installs `uv` globally. You can verify it with:
> ```bash
> uv --version
> ```

---

### 🚀 Step 2: Run the Weather Server

Use UV to automatically create a virtual environment and run your server:

```bash
uv run weather.py
```

This will:
- Create a `.venv` if one doesn’t exist  
- Install dependencies from `pyproject.toml` or `requirements.txt`  
- Launch your weather server using the MCP protocol

---
