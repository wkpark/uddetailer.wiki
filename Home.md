Welcome to the μ Detection Detailer wiki

## Screen shots
### Live preview with sd-webui

https://github.com/wkpark/uddetailer/assets/232347/35fbd7ca-ecaa-4685-859e-b1eadac1a626

| Original | Masked Preview | Inpaint |
| -------- | -------------- | ------- |
| ![00068-1108509048](https://github.com/wkpark/uddetailer/assets/232347/756933b9-e63a-4b52-af43-56fcdce6ee2e) | ![00062-1108509048](https://github.com/wkpark/uddetailer/assets/232347/c987aedf-af93-4e58-8e97-36046793b57a) | ![00063-1108509048](https://github.com/wkpark/uddetailer/assets/232347/346ec807-a2d0-4c8c-b24e-a016728b488a) |

### Main controls
![image](https://github.com/wkpark/uddetailer/assets/232347/7f297cc3-4379-43d0-a74e-91183a78f42c)


### Advanced Inpainting options
![image](https://github.com/wkpark/uddetailer/assets/232347/1de41641-8289-4061-9109-4bdada36b295)
- you can change `sampler`, `sampling steps`, `denoise strength`, `CFG scale`, `CLIP skip`, `checkpoint`, and `VAE`
- these global advanced options are applied to each selected model and inpainting step.
- inpainting options could be override by "Override inpainting options" under the model_a, model_b

### Inpainting helper
Inpainting helper helps you to te

st your settings quickly.
- drop or open your generated image. It automatically reads prompt and webui settings from the image and applies the current detailer's settings to generate an inpainting result.
- or automatically read the selected image of the current gallery and generate an inpainting image.
![image](https://github.com/wkpark/muddetailer/assets/232347/ed1844ba-96c8-4aa8-ac10-d1e375473d3e)

