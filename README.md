# 🎬 ViralTube - YouTube Metadata Generator

> AI-powered tool that generates viral-optimized YouTube titles and descriptions using Google Gemini AI with strategic copywriting patterns for maximum engagement and CTR.

## 🚀 Features

✨ **Viral Title Generation**
- Strategic hook words (Why, How, NEVER, STOP, etc.)
- Curiosity gap optimization
- Character-limited formatting (max 55 chars)
- Emoji strategic placement
- 3D Animation & Satisfying tags

📝 **Optimized Descriptions**
- SEO-keyword integration
- Curiosity-driven opening
- Relevant hashtag suggestions
- Under 150 words (YouTube best practice)

💾 **History Tracking**
- View past generations
- Quick reference for similar content

🎨 **Beautiful UI**
- Modern dark theme
- Real-time AI generation
- Optimization badges

## 🛠️ Built With

- **Frontend:** HTML, CSS, JavaScript
- **AI Engine:** Google Gemini API
- **Hosting:** Google AI Studio (Free tier)

## 📋 How It Works

1. Enter your video topic/focus keyphrase
2. Add key selling points (optional)
3. Click "Generate Viral Meta"
4. AI generates optimized title & description
5. Results saved to history

## 💡 Title Generation Strategy

### Hook Words
- "Why" - Questions that create curiosity
- "How" - How-to format (evergreen)
- "NEVER" - Prohibitive hooks
- "STOP" - Imperative calls
- "What Happens When" - Cause & effect
- "The Real Reason" - Revealing secrets

### Key Characteristics
✓ Short & Punchy (max 55 characters)
✓ Curiosity Gap - viewers NEED the answer
✓ Strategic Emoji Placement (1-2 at end)
✓ Question or Command Format
✓ Optional: "(3D Animation)" or "Satisfying" tags

### Example Titles
- "How Sugar Actually Melts Your Enamel 🍭"
- "Why You Never Feel This Bite 🩸"
- "STOP Cleaning Your Ears Like This! 👂🚫"
- "NEVER Pinch a Bee Sting! 🐝 Here is Why"
- "Deepest Ingrown Hair Removal 😱 Satisfying"

## 🌐 Live Demo

Access the app at: [Google AI Studio Platform](https://aistudio.google.com)

## 📦 Repository Structure

```
.
├── index.html                 # Main HTML file
├── metadata.json             # App configuration
├── types.ts                  # TypeScript types
├── services/
│   └── geminService.ts      # Gemini API integration
├── components/
│   ├── OptimizationBadges.tsx   # Quality indicators
│   └── HistoryItem.tsx          # History component
├── App.tsx                  # Main React component
├── .gitignore              # Git ignore rules
└── README.md               # This file
```

## 🔧 Setup Instructions

### For Google AI Studio

1. Go to [Google AI Studio](https://aistudio.google.com/)
2. Sign in with your Google account
3. Create a new app from this repository
4. Deploy and start generating viral titles!

### Running Locally (Node.js)

```bash
# Clone the repository
git clone https://github.com/93choudhv-lang/viraltube-youtube-generator.git
cd viraltube-youtube-generator

# Install dependencies
npm install

# Get your Google Gemini API key
# Visit: https://aistudio.google.com/app/apikey

# Add your API key to environment
export GEMINI_API_KEY=your_api_key_here

# Run development server
npm run dev

# Build for production
npm run build
```

## 🔑 Required API Keys

- **Google Gemini API**: Free tier available
  - Get key: https://aistudio.google.com/app/apikey
  - Daily quota: 60 requests/minute

## 💰 Cost

✅ **Completely FREE**
- Google Gemini API free tier
- No subscription required
- No hidden costs

## 📊 Use Cases

- YouTube Content Creators
- Digital Marketers
- Social Media Managers
- Video Production Teams
- Automation Enthusiasts

## 🎯 Best Practices

1. **Be Specific**: More details = better titles
2. **Add Context**: Include niche/industry info
3. **Use Selling Points**: Highlight unique angles
4. **Review Results**: AI output is starting point
5. **Test Variations**: Generate multiple versions

## 🐛 Troubleshooting

### API Key Issues
- Ensure API key is valid and has Gemini access
- Check quota limits
- Regenerate key if needed

### Generation Errors
- Verify internet connection
- Check API rate limits
- Try shorter topic descriptions
- Clear browser cache

## 📈 Performance Tips

- Keep topic descriptions under 50 words
- Use clear, specific keywords
- Include 2-3 selling points for best results
- Refresh page if generation times out

## 🤝 Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

MIT License - feel free to use for commercial projects

## 🙏 Credits

Built with inspiration from Macro3D's viral YouTube strategy.

## 📞 Support

For issues or questions:
- Open a GitHub Issue
- Check existing discussions
- Review the troubleshooting section

## 🚀 Roadmap

- [ ] YouTube Shorts optimization
- [ ] Multi-language support
- [ ] A/B testing variants
- [ ] Analytics integration
- [ ] Batch title generation
- [ ] Custom brand voice templates

---

**Made with ❤️ for Content Creators**

If you find this helpful, please ⭐ star the repository!
