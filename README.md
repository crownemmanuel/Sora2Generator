# Sora 2 Generator

A simple, beautiful web UI that connects directly to OpenAI's Sora 2 API for video generation. No subscriptions, no third-party providers - just pay OpenAI's standard API rates.

## 🌐 Live Demo

**[https://crownemmanuel.github.io/Sora2Generator/](https://crownemmanuel.github.io/Sora2Generator/)**

## 🎬 What is This?

This is a straightforward web interface for generating AI videos using OpenAI's Sora 2 API. Instead of paying for expensive third-party subscriptions, you can use this tool with your own OpenAI API key and only pay for what you use at OpenAI's official API rates.

## ✨ Features

- **Direct API Connection**: Connects straight to OpenAI's Sora API
- **No Subscriptions**: Pay only for what you generate at API cost rates
- **Text-to-Video**: Generate videos from text descriptions
- **Image-to-Video**: Animate your images into videos
- **Real-time Price Calculator**: See the exact cost before generating
- **Multiple Models**: Choose between Sora 2 and Sora 2 Pro
- **Multiple Resolutions**: Support for portrait and landscape formats
- **Secure**: API keys stored locally in your browser
- **Clean UI**: Modern, responsive design

## 💰 Pricing

The tool uses OpenAI's official Sora API pricing:

| Model | Resolution | Price per Second |
|-------|-----------|------------------|
| sora-2 | 720×1280 (Portrait) | $0.10 |
| sora-2 | 1280×720 (Landscape) | $0.10 |
| sora-2-pro | 720×1280 (Portrait) | $0.30 |
| sora-2-pro | 1280×720 (Landscape) | $0.30 |
| sora-2-pro | 1024×1792 (Portrait) | $0.50 |
| sora-2-pro | 1792×1024 (Landscape) | $0.50 |

## 🚀 Getting Started

1. Open the tool in your browser
2. Get your OpenAI API key from [https://platform.openai.com/api-keys](https://platform.openai.com/api-keys)
3. Paste your API key into the tool (it's saved securely in your browser)
4. Choose your settings:
   - Generation mode (Text or Image)
   - Model (Sora 2 or Sora 2 Pro)
   - Resolution
   - Duration (4, 8, or 12 seconds)
5. Check the price estimate
6. Click "Generate Video" and wait for your video!

## 🔒 Privacy & Security

- Your API key is stored locally in your browser using localStorage
- No data is sent to any third-party servers
- All API calls go directly to OpenAI
- Your videos are generated and stored locally in your browser

## 📋 Requirements

- Modern web browser (Chrome, Firefox, Safari, Edge)
- OpenAI API key with Sora access
- Sufficient API credits in your OpenAI account

## 🛠️ Technical Details

This is a single HTML file with embedded CSS and JavaScript. No build process, no dependencies, no backend required. Just open `index.html` in your browser and start generating videos.

### Supported Features:
- Text-to-Video generation
- Image-to-Video generation (with automatic image resizing)
- Concurrent video generation
- Real-time status tracking
- Video download functionality
- API key management

## 📝 License

This project is open source and available for anyone to use.

## 🤝 Contributing

Feel free to fork, modify, and submit pull requests. This is a community tool!

## ⚠️ Disclaimer

This tool requires a valid OpenAI API key and access to the Sora API. Video generation costs are charged directly to your OpenAI account. Please monitor your usage and costs accordingly.

