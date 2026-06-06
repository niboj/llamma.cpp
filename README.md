# llama.cpp + Qwen Coder

Ce projet lance un serveur `llama.cpp` via Docker Compose avec un modele GGUF Qwen Coder en quantification `Q4_K_M`.

Par defaut, la configuration utilise l'image officielle `ghcr.io/ggml-org/llama.cpp:server` et un modele local monte depuis `./models`.

## Demarrage CPU

```bash
docker compose up -d
```

Le serveur ecoute ensuite sur :

```text
http://localhost:8080
```

Endpoint compatible OpenAI :

```text
http://localhost:8080/v1/chat/completions
```

## Demarrage NVIDIA CUDA

Il faut avoir NVIDIA Container Toolkit installe sur l'hote.

```bash
docker compose -f docker-compose.yml -f docker-compose.cuda.yml up -d
```

Pour utiliser CUDA, adaptez aussi `.env` :

```dotenv
LLAMA_CPP_CUDA_IMAGE=ghcr.io/ggml-org/llama.cpp:server-cuda
GPU_LAYERS=999
```

## Demarrage Intel OpenVINO NPU

Pour les Intel Core Ultra / AI PC avec NPU integre, utilisez le backend
OpenVINO de `llama.cpp`. Ce chemin est surtout utile en installation native,
car l'image Docker par defaut de ce projet n'active pas le backend OpenVINO.

Materiel vise :

- Intel CPU
- Intel GPU integre ou discret
- Intel NPU, notamment Core Ultra Series 1 et Series 2

Installez d'abord Intel OpenVINO Toolkit, puis initialisez l'environnement du
terminal.

Windows, depuis un Native Tools Command Prompt, en adaptant la version si
necessaire :

```bat
"C:\Program Files (x86)\Intel\openvino_2026.0\setupvars.bat"
```

Linux :

```bash
source /opt/intel/openvino/setupvars.sh
```

Clonez et compilez `llama.cpp` avec OpenVINO :

```bash
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build/ReleaseOV -G Ninja -DCMAKE_BUILD_TYPE=Release -DGGML_OPENVINO=ON
cmake --build build/ReleaseOV --parallel
```

Lancez ensuite une inference en ciblant le NPU. Gardez une taille de contexte
explicite et raisonnable, car certains modeles declarent une fenetre tres
grande qui peut echouer sur NPU.

```bash
GGML_OPENVINO_DEVICE=NPU ./build/ReleaseOV/bin/llama-cli -m model.gguf -c 512 -p "Hello!"
```

## Configuration

Les variables principales sont dans `.env` :

- `MODEL_HF` : modele Hugging Face au format `repo:quant`.
- `MODEL_DIR` : dossier local contenant les fichiers GGUF.
- `MODEL_PATH` : chemin du modele GGUF dans le conteneur.
- `LLAMA_CPP_IMAGE` : image Docker utilisee en mode CPU.
- `LLAMA_CPP_CUDA_IMAGE` : image Docker utilisee avec `docker-compose.cuda.yml`.
- `LLAMA_HOST_PORT` : port expose sur l'hote.
- `CONTEXT_SIZE` : taille du contexte.
- `GPU_LAYERS` : nombre de couches dechargees sur GPU en mode CUDA.
- `LLAMA_CACHE_DIR` : dossier local du cache de telechargement.
- `HF_TOKEN` : token Hugging Face optionnel.

## Test rapide

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen-coder",
    "messages": [
      {"role": "user", "content": "Ecris une fonction Python fibonacci iterative."}
    ],
    "temperature": 0.2
  }'
```
