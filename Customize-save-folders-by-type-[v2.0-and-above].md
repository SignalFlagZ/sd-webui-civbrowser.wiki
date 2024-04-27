Set the storage folder as a key-value pair using a JSON string. Set type to key and path to value.  
Paths can be set as relative or absolute paths. Use a relative path from the “models/” folder.
## Base Path
`models\` in SD web UI folder.

## Examples
Default setting example
```
{
 "Checkpoint": "Stable-diffusion",
 "VAE": "VAE",
 "TextualInversion": "../embeddings",
 "LORA": "Lora",
 "LoCon": "Lora/_LyCORIS",
 "DoRA": "Lora/_DoRA",
 "Hypernetwork": "hypernetworks",
 "AestheticGradient": "../extensions/stable-diffusion-webui-aesthetic-gradients/aesthetic_embeddings",
 "Controlnet": "ControlNet",
 "Upscaler": "OtherModels/Upscaler",
 "MotionModule": "OtherModels/MotionModule",
 "Poses": "OtherModels/Poses",
 "Wildcards": "OtherModels/Wildcards",
 "Workflows": "OtherModels/Workflows",
 "Other": "OtherModels/Other"
}
```

