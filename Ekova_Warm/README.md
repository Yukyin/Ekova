# Ekova Warm 🫂
🫶 Ekova Warm is an emotional-holding companion.  
✍️ Write how you feel, then get gentle reflection and warm support, no rushing into what to do next.





## What it does ✨
Ekova Warm helps you feel held and less alone in the moment:

- 🫧 Validate and name what you’re feeling without judging.  
- 🧸 Stay with the emotion first, before problem-solving.  
- 🌙 Offer gentle grounding and a small next step only if you want.  



## Quickstart 🚀

### 1. Dependencies
```bash
conda create -n ekova-warm python=3.10 -y
conda activate ekova-warm
cd /path/to/ekova-warm
pip install -r requirements.txt
```

### 2. Run with Gradio
```bash
python ekova_warm_demo.py \
  --lora ekova-warm-lora-oss \
  --host 0.0.0.0 --port 7866
```
> An open LoRA adapter is recommended and available [here]([available upon acceptance]). You can also train your own LoRA with your own data.


## Dataset and Examples 📊
- This OSS release is intended to be used with a LoRA adapter trained on de-identified versions of the original data.

- The original internal version relies on a private LoRA adapter trained on non-de-identified data and therefore cannot be open-sourced at this time. For a trial of the original version, please contact the author.

- We provide comparative examples between the OSS release and the original internal version here: **[`EXAMPLES.md`](EXAMPLES.md)**. 


