# No le regales tus datos a Sam Altman

## Ollama

### Comandos

```
ollama pull qwen3:latest # Descarga el modelo desde ollama
ollama run qwen3:latest # Ejecuta el modelo en la consola de comandos
ollama rm qwen3:latest # Elimina el modelo del equipo
```

## Docker 

### Comandos
```
docker model pull ai/gemma3
docker model run ai/gemma3
```

| Feature   | Ollama             | Docker                        |
|-----------|--------------------|-------------------------------|
| Arquitectura | El modelo se ejecuta dentro del Servicio de Ollama | El modelo se ejecuta en el host, no en un contenedor |
| Integración | Standalone, con CLI y API | Integración directa con Docker Desktop, Compose, CLI y API |
| API | OpenAI-compatible en localhost:11434 | OpenAI-compatible en localhost:12434 | 
| Ecosistema | Autocontenido | Nativo en el ecosistema docker. Funciona con COmpose, Grafana... |


## Interfaces Gráficas

### Open Web UI
- Interfaz web
- Accesible a traves de la red
- Se puede levantar desde docker de manera muy sencilla:

```
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main
```

### AnythingLLM
- Aplicación de escritorio
- Ejecutable como servicio en servidor
- Accesible a traves de la red
