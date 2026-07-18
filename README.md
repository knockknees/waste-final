# 🌍 Waste Management Classification System

A social internship project that provides an AI-powered waste classification and management system. Users can upload images of waste objects and receive guidance on reducing, reusing, or recycling them according to the waste hierarchy principle.

> **Note:** This copy of the project had several build-breaking and functional bugs fixed before delivery — see `CHANGES.md` for the full list (corrupted config files, broken eco-points/badges wiring, and an object-classification matching bug that made most real photos fall back to generic advice).

## 🎯 Features

- **📸 AI Image Classification**: Automatically identifies waste items using TensorFlow.js and MobileNet
- **♻️ Waste Hierarchy Guidance**: Provides reduce, reuse, and recycle suggestions following the waste management hierarchy
- **🎮 Gamification System**: Earn eco-points and level up based on proper waste management choices
- **📊 Analytics Dashboard**: Track your waste management impact and carbon footprint savings
- **📋 History Tracking**: Keep a record of all classified waste items
- **🏆 Badges & Achievements**: Unlock badges as you progress in sustainable waste management
- **💾 Local Data Storage**: All data is stored locally in your browser

## 🛠️ Tech Stack

- **Frontend**: React 18 + TypeScript
- **ML/AI**: TensorFlow.js + MobileNet
- **State Management**: React Hooks
- **Storage**: Browser localStorage
- **Styling**: CSS3 with custom design system
- **Build Tool**: Vite

## 📦 Installation

### Prerequisites
- Node.js 16+
- npm or yarn

### Steps

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Start development server**
   ```bash
   npm run dev
   ```

3. **Build for production**
   ```bash
   npm run build
   ```
   This produces a static `dist/` folder ready to deploy anywhere.

## 🚀 Deploying it (for your submission link)

This is a Vite + React app, so unlike a plain static site it needs a **build step** before it can be hosted.

**Option A — Netlify (drag-and-drop, no account needed for a quick demo):**
1. Run `npm install && npm run build` locally
2. Go to https://app.netlify.com/drop
3. Drag the generated `dist/` folder onto the page — you get a live URL instantly

**Option B — Netlify / Vercel via GitHub (recommended for ongoing work):**
1. Push this project to a GitHub repo
2. Import it on https://app.netlify.com or https://vercel.com
3. Build command: `npm run build` — Publish/output directory: `dist`
4. Deploy — you get a live URL that auto-updates on every push

## 📱 How to Use

1. **Upload an Image**: Click on the upload area or drag-and-drop an image of any waste object
2. **View Classification**: The app will identify the object and show:
   - Object name and material type
   - Waste classification priority (Reduce → Reuse → Recycle → Dispose)
   - Specific tips for each category
   - Eco-points earned
3. **Save to History**: Click "Save to History" to add it to your records
4. **Track Progress**: View your statistics, badges, and environmental impact in the Dashboard

## 📁 Project Structure

```
src/
├── types/
│   └── index.ts              # Core TypeScript interfaces
├── utils/
│   └── wasteDatabase.ts      # Waste classification database & helpers
├── services/
│   ├── imageClassifier.ts    # TensorFlow.js integration
│   ├── ecoPointsEngine.ts    # Gamification logic
│   └── storageService.ts     # LocalStorage management
├── hooks/
│   ├── useWasteHistory.ts    # Waste history management
│   ├── useImageClassifier.ts # Image classification hook
│   └── useUserProfile.ts     # User profile management
├── components/
│   ├── ImageUploader.tsx     # Image upload component
│   ├── ResultDisplay.tsx     # Classification result display
│   └── Dashboard.tsx         # Main dashboard component
├── styles/
│   ├── App.css               # Global styles
│   ├── Dashboard.css         # Dashboard styles
│   ├── ImageUploader.css     # Uploader styles
│   └── ResultDisplay.css     # Result display styles
├── App.tsx                   # Main app component
└── main.tsx                  # App entry point
```

## 🎮 Gamification System

### Eco Points
- **Reduce**: 100 points (most impactful)
- **Reuse**: 75 points
- **Recycle**: 50 points
- **Dispose**: 25 points (least preferred)

### Badges
- 🛡️ **Eco Warrior** - 500+ eco points
- ⭐ **Recycling Rockstar** - 2000+ eco points
- 👑 **Reduce Ruler** - 1000+ points from reduce items
- 🧠 **Reuse Guru** - 1200+ points from reuse items
- 🏆 **Sustainability Champion** - 1500+ eco points
- 🌍 **Planet Protector** - 3000+ eco points
- 👨‍🎓 **Waste Master** - 5000+ eco points

### Levels
- Level increases every 500 eco points
- Unlock new achievements as you level up

## 📊 Analytics Features

Track your impact:
- Total waste items scanned
- Material breakdown (plastic, paper, glass, metal, etc.)
- Waste priority distribution
- CO₂ saved estimates
- Daily eco-points trends

## 🌱 Waste Hierarchy

The app follows the standard waste management hierarchy:

1. **REDUCE** 🛑 - Most impactful
   - Avoid purchasing unnecessary items
   - Buy products with minimal packaging

2. **REUSE** ♻️
   - Extend the life of products
   - Donate or share items
   - Creative repurposing

3. **RECYCLE** 🔄
   - Process materials into new products
   - Check local recycling programs

4. **DISPOSE** 🗑️ - Last resort
   - Proper disposal for hazardous waste
   - Landfill as final option

## 🔧 Customization

### Add More Waste Items
Edit `src/utils/wasteDatabase.ts` and add new object classifications to the `wasteDatabase` object. If the object might be returned by MobileNet under a different label name (e.g. "water bottle" vs. your key "plastic bottle"), add it to the `ALIASES` map in the same file so it actually gets matched.

### Adjust Eco Points
Modify `src/services/ecoPointsEngine.ts` to change point values and badge thresholds.

### Change Color Scheme
Update CSS variables in `src/styles/App.css`:
```css
:root {
  --primary-color: #27ae60;
  --secondary-color: #2ecc71;
  --accent-color: #f39c12;
  /* ... */
}
```

## 🚀 Future Enhancements

- [ ] Backend API integration for data persistence
- [ ] User authentication system
- [ ] Social features (share achievements, community leaderboard)
- [ ] Advanced analytics and reports
- [ ] Mobile app version
- [ ] Offline support with service workers
- [ ] Multi-language support
- [ ] AR visualization for waste items
- [ ] Integration with local recycling facilities

## 📄 License

This project is open source and available under the MIT License.

---

**Made with 🌍 for a sustainable future**
