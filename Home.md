Welcome to the sd-webui-civbrowser wiki!

# How to set save folders by type [v1.10.0 and above]
Set the storage folder as a key-value pair using a JSON string. Set type to key and path to value.  
Paths can be set as relative or absolute paths. Relative paths are expressed with respect to the base path determined for each type.
## Base Path
The base path is the path that the relative path is based on. The most basic paths are the SD web UI folder path and `models_path` in modules.paths. However, there are also special ones such as `AestheticGradient`.  
Empty string `""` becomes base path.  

| Type | Base path | Description |
| --- | --- | --- |
| Checkpoint | `models_path`/StableDiffusion or `--ckpt-dir` setting |  |
| VAE | `models_path`/VAE or `--vae-dir` setting |  |
| TextualInversion | embeddings/ or `--embeddings-dir` setting |  |
| LORA | `models_path`/Lora or `--lora-dir` setting | |
| LoCon | `models_path`/LyCORIS or `--lyco_dir`,`--lyco_dir_backcompat` setting |  |
| Hypernetwork | `models_path`/hypernetworks or `--hypernetwork_dir` setting |  |
| AestheticGradient | extensions/stable-diffusion-webui-aesthetic-gradients/aesthetic_embeddings |  |
| Controlnet | `models_path`/ControlNet |  |
| Upscaler | `models_path`/OtherModels/Upscaler |  |
| MotionModule | `models_path`/OtherModels/MotionModule |  |
| Poses | `models_path`/OtherModels/Poses |  |
| Wildcards | `models_path`/OtherModels/Wildcards |  |
| Workflows | `models_path`/OtherModels/Workflows |  |
| Other | `models_path`/OtherModels/Other |  |
## Example
Default setting example
```
{
 "Checkpoint": "",
 "VAE": "",
 "TextualInversion": "",
 "LORA": "",
 "LoCon": "",
 "Hypernetwork": "",
 "AestheticGradient": "",
 "Controlnet": "ControlNet",
 "Upscaler": "OtherModels/Upscaler",
 "MotionModule": "OtherModels/MotionModule",
 "Poses": "OtherModels/Poses",
 "Wildcards": "OtherModels/Wildcards",
 "Workflows": "OtherModels/Workflows",
 "Other": "OtherModels/Other"
}
```


