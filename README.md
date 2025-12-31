SATORU GOJO COMES TO LIFE

This is a generated picture of satoru gojo from Jujutsu Kaisen using an open source model. I am trying to recreate the moment before he opens his domain expansion(Infinite void).
Model name ="Tongyi-MAI/Z-Image-Turbo". It is a Alibaba Cloud's text-to-image model
The prompt used to create this picture was "masterpiece,high quality picture of Gojo Satoru when he is about to open his domain expansion. Make sure to get his face and fingers. Pay close attention to his blue eyes.". 
Since it was an open source model there was no api key needed and it was ran on a colab using the T4 GPU.
The main depedencies were:
from transformers import AutoTokenizer,AutoModelForCausalLM,BitsAndBytesConfig
from diffusers import PipelineQuantizationConfig
import torch
from diffusers import ZImagePipeline
!pip install bitsandbytes accelerate
!pip install git+https://github.com/huggingface/diffusers

