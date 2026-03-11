# 🤚 SIGNIFY.AI — Speech/Text to Indian Sign Language Converter

**Breaking communication barriers through accessible sign language technology.**

---

## 📋 Overview

SIGNIFY.AI is a web-based system that converts speech and typed text into animated Indian Sign Language (ISL) GIFs in real-time. The platform is designed to empower communication for the deaf and hard of hearing community with:

- ✅ **Real-time speech-to-sign translation**
- ✅ **LiveSign Interpreter™** - Continuous speech-to-sign with meeting minutes
- ✅ **Intelligent word processing** (GIF lookup, proper noun detection, stopword filtering)
- ✅ **Enhanced fingerspelling** - Only for proper nouns (names, places)
- ✅ **Meeting Minutes Generator** - Auto-download timestamped transcripts
- ✅ **Interactive Sign Library** with search and filters
- ✅ **Flashcards & Quiz** for learning ISL
- ✅ **Accessibility-first design** (high contrast, large fonts, keyboard navigation)
- ✅ **Fully offline-capable** - No external API dependencies

---

## 🎯 Core Features

### 1. **Speech to Sign Translation**
- Click the microphone button and speak naturally
- Your speech is converted to text and then to ISL GIFs
- See the sequence of signs animated on screen

### 2. **Intelligent Processing Pipeline**
```
Input Text
    ↓
Normalize (lowercase, remove punctuation)
    ↓
Tokenize (split into words)
    ↓
For each word:
    ├─ Check GIF dictionary → PLAY GIF
    ├─ Check if NAME → FINGERSPELL with letter GIFs
    ├─ Check if STOPWORD → SKIP (don't display)
    └─ Unknown word → FINGERSPELL with letters
    ↓
Display animated sequence
```

### 3. **Enhanced Proper Noun Detection** 🆕
A word is fingerspelled as a **proper noun (name/place)** if:
- ✓ Word was **capitalized** in the original input
- ✓ Word is **NOT in the GIF dictionary**
- ✓ Word is **NOT in stopwords list**
- ✓ Word contains **only alphabetic characters** (no numbers/symbols)
- ✓ Word is **NOT a common sentence starter** (The, This, etc.)

Example: "Hello Ishitha from Mumbai" →
- "Hello" → GIF (if in dictionary) or skip
- "Ishitha" → Fingerspell (CAPITAL + NOT in dict + NOT stopword + NOT sentence starter)
- "from" → Skip (stopword)
- "Mumbai" → Fingerspell (CAPITAL + NOT in dict + NOT stopword)

### 4. **Sign Library**
- Browse all available ISL signs
- Search by keyword
- Filter by category (Greetings, Common, etc.)
- Click to preview and play animations

### 5. **Learning Mode**
- **Flashcards**: Flip through ISL signs with word associations
- **Quiz**: Guess the word from the sign
- **Progress Tracking**: Monitor your learning journey

### 6. **LiveSign Interpreter™ Mode** 🆕
- **Continuous Speech Recognition**: Speak naturally without manual start/stop
- **Real-time GIF Carousel**: See signs appear as you speak
- **Live Captions**: View transcribed text in real-time
- **Meeting Minutes Generator**: Auto-download timestamped transcripts
- **Keyboard Accessible**: Full Tab/Enter navigation, Escape to stop
- **Format**: `Meeting_Minutes_SignifyAI_<timestamp>.txt`

**How to Use:**
1. Navigate to "🎙️ LiveSign™" in the menu
2. Click "▶ Start Interpreter"
3. Speak continuously - signs appear automatically
4. Click "⏹ Stop & Download Minutes" when done
5. Meeting transcript downloads automatically

---

## 🛠️ Technical Stack

### Backend
- **Flask** (Python web framework)
- **Web Speech API** (browser-based speech recognition)
- **RESTful JSON API** for translation requests

### Frontend
- **HTML5 / CSS3** (responsive, mobile-first)
- **Vanilla JavaScript** (no dependencies for core functionality)
- **Neon design system** with gradient effects and animations

### Accessibility
- High contrast mode for visually impaired users
- Keyboard navigation support
- ARIA labels and semantic HTML
- Large font size options
- Reduced motion preferences

### Storage
- **ISL_Gifs/**: Source GIF files for signs
- **letters/**: Letter images for fingerspelling (A-Z)
- **static/GIFS/**: Organized GIF folders
  - `isl_words/`: Complete ISL vocabulary
  - `fingerspelling/`: A-Z letter images

---

## 📁 Project Structure

```
smritiMain_Enhanced/
├── app.py                          # Flask backend
├── requirements.txt                # Python dependencies
├── README.md                       # This file
├── ISL_Gifs/                      # Source ISL GIFs (to be populated)
├── letters/                       # A-Z fingerspelling images (to be populated)
├── static/
│   ├── css/
│   │   ├── style.css             # Main stylesheet
│   │   └── canva.css             # Design system (neon theme)
│   ├── js/
│   │   ├── main.js               # Web Speech API handler
│   │   ├── translate.js          # Translation page logic
│   │   ├── livemode.js           # 🆕 LiveSign Interpreter™ logic
│   │   └── site.js               # Global utilities
│   ├── images/                   # UI images (logos, icons)
│   └── GIFS/
│       ├── isl_words/            # ISL vocabulary
│       └── fingerspelling/       # A-Z letter GIFs
└── templates/
    ├── base.html                 # Base layout (navigation, header, footer)
    ├── home.html                 # Landing page
    ├── index.html                # Speech to Sign page
    ├── interpreter.html          # 🆕 LiveSign Interpreter™ page
    ├── library.html              # Sign Library
    ├── learn.html                # Lessons & Quiz
    ├── feedback.html             # Feedback & FAQ
    └── settings.html             # Accessibility settings
```

---

## 🚀 Getting Started

### Prerequisites
- **Python 3.8+**
- **pip** (Python package manager)
- **Modern browser** (Chrome, Edge, or Safari recommended)

### Installation

1. **Navigate to project directory**
   ```bash
   cd smritiMain_Enhanced
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Add GIF assets** (Optional for testing)
   - Place ISL sign GIFs in `ISL_Gifs/` folder
   - Place fingerspelling letter images in `letters/` folder
   - Supported formats: `.gif`, `.png`, `.jpg`
   - Letter files should be named: `A.jpg`, `B.jpg`, ..., `Z.jpg`

4. **Run the Flask server**
   ```bash
   python app.py
   ```

5. **Open in browser**
   ```
   http://localhost:5000
   ```

---

## 📚 API Reference

### `POST /api/translate`
Translates input text to ISL sign sequence.

**Request:**
```json
{
  "text": "Hello, how are you?"
}
```

**Response:**
```json
{
  "type": "sequence",
  "assets": [
    {
      "type": "gif",
      "url": "/isl_gifs/hello.gif",
      "word": "hello",
      "delay": 800
    },
    {
      "type": "letter",
      "url": "/letters/H.jpg",
      "letter": "H",
      "word": "how",
      "delay": 400
    }
  ],
  "sequence": [...],
  "original_text": "Hello, how are you?"
}
```

### `GET /api/list`
Lists all available ISL signs.

**Response:**
```json
{
  "items": [
    {"name": "hello", "url": "/isl_gifs/hello.gif"},
    {"name": "thankyou", "url": "/isl_gifs/thankyou.gif"},
    ...
  ]
}
```

### `POST /api/feedback`
Submits user feedback.

**Request:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "message": "Great app, but please add more signs!"
}
```

---

## 🎨 Design System (Neon Theme)

### Color Palette
- **Primary Cyan**: `#00f5d4` (high contrast, accessible)
- **Primary Blue**: `#0099ff` (accents)
- **Primary Purple**: `#6f00ff` (highlights)
- **Primary Pink**: `#ff006e` (alerts)
- **Dark Background**: `#0a0e27`
- **Text Primary**: `#ffffff`
- **Text Secondary**: `#b0b8c8`

### Features
- Glass morphism effects (frosted glass appearance)
- Smooth gradients and animations
- Accessible color contrast (WCAG AA compliant)
- Responsive grid layouts
- Dark mode optimized

---

## ♿ Accessibility Features

### Keyboard Navigation
- Tab through all interactive elements
- Enter/Space to activate buttons
- Arrow keys to navigate tabs and cards

### Screen Reader Support
- ARIA labels on all buttons and controls
- Semantic HTML structure
- Alt text on all images

### Vision Accessibility
- **High Contrast Mode**: Enhanced colors and borders
- **Large Font Sizes**: Up to 24px+ adjustable
- **Reduced Motion**: Disables animations for sensitive users
- **High DPI Support**: Sharp graphics on all devices

### Audio Accessibility
- Visual indicators for all audio feedback
- Transcript display for user input
- Captions available (when enabled)

---

## 🔄 Processing Pipeline Details

### Step 1: Normalization
```
Input: "Hello, How are YOU?"
Lowercase & remove punctuation: "hello how are you"
```

### Step 2: Tokenization
```
Words: ["hello", "how", "are", "you"]
Keep case map: {"hello": false, "how": true, "are": false, "you": false}
```

### Step 3: Smart Word Processing

For each word:

**"hello"** (lowercase) →
- Check GIF dict: ✓ Found → TYPE: "gif"
- Asset: `/isl_gifs/hello.gif`

**"How"** (capitalized) →
- Check GIF dict: ✗ Not found
- Check if name: ✓ Capitalized + not in dict + not stopword + alphabetic
- TYPE: "name" → Fingerspell: H-O-W

**"are"** (lowercase) →
- Check GIF dict: ✗ Not found
- Check if name: ✗ Not capitalized
- Check stopwords: ✓ Found → TYPE: "skip" (don't display)

**"you"** (lowercase) →
- Check GIF dict: ✗ Not found
- Check if name: ✗ Not capitalized
- Check stopwords: ✓ Found → TYPE: "skip" (don't display)

### Result Sequence
```
Display:
1. GIF: "hello" (800ms delay)
2. Letters: H, O, W (400ms each)
Total: ~2.4 seconds
```

---

## 📦 Deployment

### Local Development
```bash
python app.py
# Server runs on http://localhost:5000
```

### Production Deployment

#### Option 1: Render (Recommended)
1. Push to GitHub
2. Connect GitHub repo to Render
3. Set environment: Python
4. Build command: `pip install -r requirements.txt`
5. Start command: `gunicorn app:app`

#### Option 2: Heroku
```bash
heroku create your-signify-app
git push heroku main
```

#### Option 3: Firebase Hosting (Frontend Only)
- Use Flask API as backend
- Deploy static files to Firebase Hosting
- Update API endpoints in JavaScript

---

## 🔐 Security & Privacy

### Data Handling
- Speech inputs are **NOT logged** or stored on the server
- Transcripts are stored **locally in browser** (optional)
- No personal data collection beyond feedback
- HTTPS recommended for production

### Best Practices
- Use environment variables for sensitive config
- Validate all API inputs on backend
- Implement rate limiting for API endpoints
- Add CORS headers for cross-origin requests

---

## 📊 Stopwords List

Common English words that are skipped without fingerspelling:

```
a, an, and, are, as, at, be, but, by, for, from, has, he, her, hers, his, how, i, 
if, in, into, is, it, its, me, my, no, of, on, or, she, so, that, the, to, too, us, 
was, we, what, when, where, which, who, why, with, you, your, yours, can, could, 
should, would, will, do, does, did, have, had, having, am, been, being, very, more, 
most, other, same, such, this, that, these, those, each, every, all, both, few, only, 
some, just, not, then, them, any, there, here
```

---

## 🐛 Troubleshooting

### Speech Recognition Not Working
- **Solution**: Use Chrome or Edge browser
- Check microphone permissions in browser settings
- Ensure stable internet connection
- Verify microphone is connected and working

### GIFs Not Showing
- Verify `.gif`, `.png`, or `.jpg` files are in `ISL_Gifs/` folder
- Check file names are lowercase (e.g., `hello.gif` not `Hello.gif`)
- Clear browser cache (Ctrl+Shift+Delete)
- Check browser console for 404 errors

### Font Size Changes Not Applied
- Check browser zoom level (Ctrl+0 to reset)
- Clear localStorage and refresh (F12 → Application → Clear Storage)
- Try a different browser to isolate the issue

### Slow Performance
- Reduce number of assets in sequence
- Optimize GIF file sizes (< 500KB recommended)
- Use lazy loading for images
- Check browser performance in DevTools

---

## 🤝 Contributing

We welcome contributions! Please:
1. Report bugs via the feedback form
2. Suggest new ISL signs or phrases
3. Contribute fingerspelling images
4. Improve accessibility features
5. Add new languages/sign variants

---

## 📄 License

This project is open-source and available for educational and accessibility purposes.

---

## 🙏 Acknowledgments

- **Indian Sign Language (ISL)** community for inspiration
- **Deaf and hard of hearing community** for feedback and support
- Built with ❤️ for accessibility

---

## 📞 Contact & Support

- **Email**: support@signify.ai
- **GitHub Issues**: Report bugs and request features
- **Feedback Form**: Share suggestions directly in the app

---

## 🎉 Future Roadmap

- [x] LiveSign Interpreter™ real-time meeting mode ✅ **COMPLETED**
- [x] Meeting Minutes Generator with timestamped downloads ✅ **COMPLETED**
- [x] Enhanced proper noun detection for fingerspelling ✅ **COMPLETED**
- [ ] Multi-language support (ASL, BSL, LSF, etc.)
- [ ] AI-powered sign suggestions
- [ ] Mobile app (iOS/Android)
- [ ] Video tutorial library
- [ ] User-generated content (community signs)
- [ ] Advanced NLP for complex sentences
- [ ] Integration with video conferencing tools (Zoom, Teams, Meet)

---

**Last Updated:** November 30, 2025  
**Version:** 1.0.0  
**Status:** Production Ready  
**Maintained by:** SIGNIFY.AI Team
