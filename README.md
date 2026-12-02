## Prototype Development for Image Generation Using the Stable Diffusion Model and Gradio Framework

### AIM:
To design and deploy a prototype application for image generation utilizing the Stable Diffusion model, integrated with the Gradio UI framework for interactive user engagement and evaluation.

### PROBLEM STATEMENT:

To develop an AI-based image generation application that converts text descriptions into images using the Stable Diffusion model. The application provides a user-friendly Gradio interface where users can enter prompts and generate images easily.

### DESIGN STEPS:

#### STEP 1:Import Libraries and Load API Key
```
1.Import the required Python libraries such as Gradio, Requests, PIL, and Base64.
2.Load the Hugging Face API key securely using a .env file.
3.Configure the Stable Diffusion API endpoint.
```
#### STEP 2:Implement Image Generation
```
1.Create a function to accept text prompts from the user.
2.Send the prompt to the Stable Diffusion model using the API.
3.Receive the generated image and convert it into PIL image format.
```
#### STEP 3: Develop Gradio Interface
```
1.Create an interactive interface using gr.Interface().
2.Add a textbox for entering image prompts.
3.Display the generated image in the output section.
4.Launch the application for user interaction.
```
### PROGRAM:
```
# STEP 2: Import libraries
import torch
import gradio as gr

from diffusers import StableDiffusionPipeline
from PIL import Image
from IPython.display import display

print("All libraries imported successfully!")
print("Gradio Version:", gr.__version__)
print("Torch Version:", torch.__version__)


# STEP 3: Configure Stable Diffusion model

model_id = "stable-diffusion-v1-5/stable-diffusion-v1-5"

device = "cuda" if torch.cuda.is_available() else "cpu"

dtype = torch.float16 if device == "cuda" else torch.float32

print("Device:", device)
print("Model configuration completed!")


# STEP 4: Load the model

pipe = StableDiffusionPipeline.from_pretrained(
    model_id,
    torch_dtype=dtype
)

pipe = pipe.to(device)

print("Stable Diffusion model loaded successfully!")


# STEP 5: Create image generation function

def generate_image(prompt):

    if not prompt.strip():
        raise gr.Error("Please enter an image prompt!")

    try:

        result = pipe(
            prompt,
            num_inference_steps=25,
            guidance_scale=7.5
        )

        image = result.images[0]

        return image

    except Exception as e:

        raise gr.Error("Image generation error: " + str(e))


print("Image generation function created successfully!")


# STEP 6: Test image generation

prompt = "A beautiful pink butterfly in 3D, with sparkling wings in a magical garden"

result = generate_image(prompt)

display(result)


# STEP 7: Create Gradio interface

demo = gr.Interface(

    fn=generate_image,

    inputs=gr.Textbox(
        label="Enter your prompt",
        placeholder="Describe the image you want to generate",
        lines=3
    ),

    outputs=gr.Image(
        type="pil",
        label="Generated Image"
    ),

    title="AI Image Generation using Stable Diffusion",

    description="Generate AI images using text prompts.",

    examples=[
        "A beautiful pink butterfly in 3D",
        "A dog playing in a green park",
        "A futuristic city at night",
        "A beautiful sunset over mountains"
    ],

    allow_flagging="never"
)

print("Gradio interface created successfully!")


# STEP 8: Launch application

demo.launch(share=True)

```
### OUTPUT:
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/39e250de-ed51-4a6c-a6e7-08da1677e214" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/e74db495-0d4b-4d27-a93e-c34aece72860" />

### RESULT:

Thus, the prototype application for image generation was successfully designed and developed using the Stable Diffusion model and Gradio framework. The application accepts text prompts and generates corresponding AI images through an interactive user interface.
