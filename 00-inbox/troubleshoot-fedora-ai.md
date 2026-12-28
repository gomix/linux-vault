# Troubleshooting Fedora with AI

Intro... bla bla.. `goose` + `ramalama` + `Linux MCP Server`.

```
; tools installation
$ sudo dnf install goose ramalama -y

; download and run model (local inference server)
$ ramalama serve qwen2.5:7b
Downloading hf://bartowski/Qwen2.5-7B-Instruct-GGUF ...
Trying to pull hf://bartowski/Qwen2.5-7B-Instruct-GGUF ...
Downloading Qwen2.5-7B-Instruct-Q4_K_M.gguf
100% |███████████████████████████████████████████████████|    4.36 GB/   4.36 GB   4.45 MB/s        0s
Trying to pull quay.io/ramalama/ramalama:0.26...
Pulling image //quay.io/ramalama/ramalama:0.26 inside systemd: setting pull timeout to 5m0s
Getting image source signatures
Copying blob c2b1fe9d1845 done   | 
Copying blob acf0c5d97c7c done   | 
Copying config 503d6f1f8b done   | 
Writing manifest to image destination
503d6f1f8bb5ad1862da4797eaf805a6e12c8c88fe1762b89166dcab392788c4
0.00.004.682 I srv  llama_server: initializing ...
0.00.038.892 I cmn  common_param: common_params_print_info: verbosity = 3 (adjust with the `-lv N` CLI arg)
0.00.039.215 W srv  server_setup: security: no API key is set and CORS allows all origins (see https://github.com/ggml-org/llama.cpp/pull/25655)
0.00.040.911 I srv    load_model: loading model '/mnt/models/Qwen2.5-7B-Instruct-Q4_K_M.gguf'
0.00.286.680 W load: control-looking token: 128247 '</s>' was not control-type; this is probably a bug in the model. its type will be overridden
0.05.486.524 I cmn          init: llama threadpool init, n_threads = 10
0.08.071.990 I srv    load_model: initializing, n_slots = 4, n_ctx_slot = 32768, kv_unified = 'true'
0.08.075.959 I srv  server_run_i: model loaded
0.08.075.968 I srv  server_on_li: listening on http://[::]:8080

$ pip install linux-mcp-server
```
goose config
```
$ cat ~/.config/goose/config.yaml
OPENAI_HOST: http://localhost:8080
OPENAI_BASE_PATH: v1/chat/completions
GOOSE_PROVIDER: openai
GOOSE_MODEL: library/qwen2.5
extensions:
  chatrecall:
    enabled: false
    type: platform
    name: chatrecall
    description: Search past conversations and load session summaries for contextual memory
    display_name: Chat Recall
    bundled: true
    available_tools: []
  extensionmanager:
    enabled: true
    type: platform
    name: Extension Manager
    description: Enable extension management tools for discovering, enabling, and disabling extensions
    display_name: Extension Manager
    bundled: true
    available_tools: []
  skills:
    enabled: true
    type: platform
    name: skills
    description: Load and use skills from relevant directories
    display_name: Skills
    bundled: true
    available_tools: []
  code_execution:
    enabled: false
    type: platform
    name: code_execution
    description: Goose will make extension calls through code execution, saving tokens
    display_name: Code Mode
    bundled: true
    available_tools: []
  todo:
    enabled: true
    type: platform
    name: todo
    description: Enable a todo list for goose so it can keep track of what it is doing
    display_name: Todo
    bundled: true
    available_tools: []
  apps:
    enabled: true
    type: platform
    name: apps
    description: Create and manage custom Goose apps through chat. Apps are HTML/CSS/JavaScript and run in sandboxed windows.
    display_name: Apps
    bundled: true
    available_tools: []
```

```
$ goose session
( O)> qué está ocupando la memoria de mi fedora?
Para verificar qué está ocupando la memoria en tu sistema Fedora, podemos utilizar algunas herramientas comunes como `free`, `top`, `htop`, o `ps`. Estas herramientas nos proporcionarán información detallada sobre el uso de la memoria y los procesos que están consumiendo recursos.
...
```