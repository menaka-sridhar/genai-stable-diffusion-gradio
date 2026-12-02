## Prototype Development for Image Generation Using the Stable Diffusion Model and Gradio Framework

### AIM:
To design and deploy a prototype application for image generation utilizing the Stable Diffusion model, integrated with the Gradio UI framework for interactive user engagement and evaluation.

### PROBLEM STATEMENT:

To develop an AI-based image generation application that converts text descriptions into images using the Stable Diffusion model. The application provides a user-friendly Gradio interface where users can enter prompts and generate images easily.

### DESIGN STEPS:

#### STEP 1:Import Libraries and Load API Key

1.Import the required Python libraries such as Gradio, Requests, PIL, and Base64.
2.Load the Hugging Face API key securely using a .env file.
3.Configure the Stable Diffusion API endpoint.

#### STEP 2:Implement Image Generation

1.Create a function to accept text prompts from the user.
2.Send the prompt to the Stable Diffusion model using the API.
3.Receive the generated image and convert it into PIL image format.

#### STEP 3: Develop Gradio Interface

1.Create an interactive interface using gr.Interface().
2.Add a textbox for entering image prompts.
3.Display the generated image in the output section.
4.Launch the application for user interaction.

### PROGRAM:
```
import os
import gradio as gr
import requests
import io
from PIL import Image
from dotenv import load_dotenv

print("All libraries imported successfully!")
print("Gradio Version:", gr.__version__)

# Load Hugging Face API key
load_dotenv()
HF_API_KEY = os.getenv("HF_API_KEY")

if not HF_API_KEY:
    raise ValueError("API key not found. Check your .env file.")

print("Hugging Face API key loaded successfully!")

# Configure API endpoint
API_URL = os.environ.get("HF_API_TTI_BASE")

if not API_URL:
    raise ValueError("HF_API_TTI_BASE endpoint is not configured.")

headers = {
    "Authorization": "Bearer " + HF_API_KEY,
    "Content-Type": "application/json"
}

print("Stable Diffusion API configured successfully!")

# Image generation function
def generate_image(prompt):

    response = requests.post(
        API_URL,
        headers=headers,
        json={"inputs": prompt},
        timeout=180
    )

    response.raise_for_status()

    # Convert response into image
    image = Image.open(io.BytesIO(response.content))
    return image

print("Image generation function created successfully!")

# Test image generation
prompt = "A beautiful pink butterfly in 3D, with sparkling wings in a magical garden"

result = generate_image(prompt)
display(result)

# Create Gradio interface
demo = gr.Interface(
    fn=generate_image,
    inputs=gr.Textbox(
        label="Enter your prompt",
        placeholder="Describe the image you want to generate"
    ),
    outputs=gr.Image(label="Generated Image"),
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

# Launch application
demo.launch(share=True)
```

### OUTPUT:
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/470ed0cf-6a96-45e8-a4f5-9bc948d3b7ba" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/e74db495-0d4b-4d27-a93e-c34aece72860" />

### RESULT:

Thus, the prototype application for image generation was successfully designed and developed using the Stable Diffusion model and Gradio framework. The application accepts text prompts and generates corresponding AI images through an interactive user interface.
