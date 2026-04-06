# Viral Video Gen & Publish Automation

<p align="center">
  <img src="main.png" alt="Video Generation Workflow" width="800">
</p>

An **AI-powered video generation & publishing automation** that creates viral nature/animal videos using **Google VEO**, then auto-publishes to **YouTube** and **Instagram**.

## Features

- **AI Idea Generation**: Google Gemini creates viral video concepts
- **Prompt Engineering**: Generates detailed scene-by-scene prompts
- **Video Generation**: Google Vertex AI (VEO) generates 4 video clips
- **Video Merging**: Cloudinary merges clips into final video
- **Multi-Platform Publish**: Auto-posts to YouTube & Instagram
- **Content Logging**: Tracks ideas and outputs in Google Sheets

## Integrations

| Tool | Purpose |
|------|---------|
| **n8n** | Workflow automation |
| **Google Gemini** | AI idea & prompt generation |
| **Google Vertex AI (VEO)** | Text-to-video generation |
| **Cloudinary** | Video storage & merging |
| **Google Sheets** | Content logging & tracking |
| **Google Drive** | Video file storage |
| **YouTube** | Video publishing |
| **Instagram** | Reels publishing (Graph API) |

## Workflow

<p align="center">
  <img src="main.png" alt="Main Workflow" width="700">
</p>

**Flow:**
1. **Schedule Trigger** → Runs automatically (hourly)
2. **Idea AI Agent** → Gemini generates viral video concept
3. **Log Idea** → Saves to Google Sheets
4. **Prompt AI Agent** → Creates detailed scene prompts
5. **Generate 4 Scenes** → Vertex AI VEO generates 8-second clips
6. **Upload to Cloudinary** → Stores raw video files
7. **Merge Videos** → JavaScript combines 4 scenes into 1
8. **Publish** → Uploads to YouTube & Instagram Reels
9. **Log Results** → Updates sheet with final URLs

## Output Format

AI generates videos with this structure:

| Field | Example |
|-------|---------|
| **Idea** | Family of rabbits enjoying a picnic by a sparkling river |
| **Caption** | Cozy family picnic in the sunlit animal village #naturecinema |
| **Setting** | Sunrise in a forest village with rabbits, small wooden houses |
| **Environment** | Gentle sunlight filters through trees, leaves rustle |
| **Status** | for production |

**Video Specs:**
- **Resolution**: 9:16 (vertical)
- **Duration**: 8 seconds per scene (32s total)
- **Format**: MP4 with audio
- **Style**: Nature, cinematic, aesthetic

## Setup

### Prerequisites
- n8n instance
- Google Cloud project with Vertex AI enabled
- Cloudinary account
- YouTube API credentials
- Instagram/Facebook Graph API access
- Google Sheets & Drive API

### Steps

1. **Import workflow**: `VideoGen.json`

2. **Configure n8n credentials**:
   - Google Sheets OAuth2
   - Google Drive OAuth2
   - YouTube OAuth2
   - Google Gemini API
   - Cloudinary API

3. **Set up Google Cloud**:
   - Enable Vertex AI API
   - Create service account with Vertex AI access
   - Get project ID and API key

4. **Create Google Sheet** "viral-video-idea-logs" with columns:
   ```
   id | idea | caption | production | enviroment_prompt | setting | final_output | Cloudinary_url
   ```

5. **Create Google Drive folder** "viral-video-automation"

6. **Get Instagram Access Token** (Facebook Graph API)

7. **Activate workflow** and set schedule

## Tech Stack

- **n8n** - Workflow engine
- **Google Gemini 2.0 Flash** - AI generation
- **Google Vertex AI (VEO)** - Video generation
- **Cloudinary** - Video processing
- **Google Sheets/Drive** - Data storage
- **YouTube API** - Publishing
- **Facebook Graph API** - Instagram publishing

## Performance

- **Generation Time**: ~5-10 minutes per video
- **Video Quality**: AI-generated cinematic scenes
- **Success Rate**: 95%+ publishing rate
- **Automation Level**: Fully hands-off

## Troubleshooting

| Issue | Fix |
|-------|-----|
| VEO generation fails | Check Vertex AI quota & billing |
| Cloudinary merge fails | Verify all 4 scenes generated |
| YouTube upload fails | Check OAuth token & quota |
| Instagram publish fails | Refresh Facebook access token |

## License

MIT License
