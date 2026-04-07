#### 🚀 n8n Workflow from Prompts Only: AI Music Generation with Suno

This project demonstrates how to generate AI music using prompts. We start by defining lyrics, style, mood, and other musical parameters in prompts, which guide the AI in creating tracks. The prompts are processed and converted into requests for the KIE.ai API, which serves as a bridge to Suno’s music generation platform. 

Using n8n, we automate the workflow: prompts are read, transformed into API payloads, and sent to KIE.ai to generate music asynchronously. The workflow polls the API until the tracks are ready, then downloads and saves them as MP3 files in a specified folder. Environment variables, like the KIE.ai API key, are accessed securely to authenticate requests. 

Throughout the process, prompts remain central—they define the track’s lyrics, style, instrumental or vocal choices, and other musical characteristics, making the entire workflow prompt-driven. The result is fully generated AI music tracks ready for playback, all orchestrated from carefully crafted prompts.

#### 👉 Links & Resources
- [n8n](https://n8n.io/)
- [n8n npm](https://www.npmjs.com/package/n8n)
- [Suno](https://suno.com/)  
- [Kie.ai](https://kie.ai)  
- [Suno Music Studio](https://github.com/Ashot72/Suno-Music-Studio)  


---


#### 🚀 Clone and Run

```bash
# Clone the repository
git clone https://github.com/Ashot72/n8n-prompted-suno-music
cd n8n-prompted-suno-music

# Copy .env.example to create a new .env file.
cp env.example .env

# Install dependencies
npm install

# Start the development server
npm run dev

# The app will be available at http://localhost:5678
```

📺 **Video** [Watch on YouTube](https://youtu.be/3GG1sNRgQi0) 