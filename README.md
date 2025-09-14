# Turning PDFs into Podcasts 🎧  

This project shows how to turn research paper PDFs into podcast episodes using an end-to-end **GenAI pipeline**: parsing → summarization → dialogue → voice.  

## 📖 Read the Article  
For a full walkthrough of this project, check out my Medium post:  
👉 [Turning PDFs into Podcasts: Building an End-to-End Gen AI Audio Pipeline](https://medium.com/@priyankarotte/turning-pdfs-into-podcasts-building-an-end-to-end-ai-audio-pipeline-5a54036274b7)  

## 📂 Repo Structure  
```
data/        # input research papers (PDFs)  
output/      # generated podcasts (MP3 examples)  
requirements.txt  
PDF_to_Podcast_Application.ipynb  
```

## 🚀 Steps in the Pipeline  
1. **Document Ingestion & Analysis**  
   - Parse PDFs with **GROBID**  
   - Summarize long sections with **LED (allenai/led-base-16384)**  
2. **Conversational Script Generation**  
   - Turn summaries into dialogue with **Mistral 7B Instruct**  
3. **Voice Synthesis**  
   - Generate realistic voices with **ElevenLabs**  

## 🔧 Quickstart  
```bash
# Setup
pip install -r requirements.txt

# (Optional) run GROBID with Docker
docker run --rm -p 8070:8070 lfoppiano/grobid:0.8.0
```

Set API keys (Hugging Face + ElevenLabs) as environment variables, then open the notebook:  
```bash
jupyter notebook PDF_to_Podcast_Application.ipynb
```  

## 🙌 Credits  
- **GROBID** (PDF parsing)  
- **AllenAI LED** (summarization)  
- **Mistral 7B Instruct** (dialogue)  
- **ElevenLabs** (TTS)  
