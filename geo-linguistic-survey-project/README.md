# Geo-Linguistic Survey of Pakistan 🇵🇰

A comprehensive web platform for documenting and preserving Pakistan's rich linguistic heritage. Developed for the Centre for Languages and Translation Studies (CeLTS) at Allama Iqbal Open University (AIOU), Islamabad.

## 🌟 Features

### Survey Management System
- **Multi-Form Survey Structure**: Forms A, B, C with sequential access control
- **Dynamic Participant Responses**: Form B supports 1-20 participants with individual response tracking
- **Open-ended Corpus Questions**: 20 cultural and linguistic questions
- **Word Translation List**: 238 words for translation documentation

### Authentication & User Management
- **Dual Role System**: Admin and Surveyor accounts
- **Demo Credentials Available**: Quick testing with pre-configured accounts
- **Registration System**: New surveyors can apply with admin approval workflow
- **Role-based Dashboards**: Customized interfaces for administrators and field surveyors

### Speech Recognition
- **Multi-language Support**: Urdu, English, Punjabi, Sindhi, Pashto
- **Voice Input**: Available on all text fields and text areas
- **RTL Support**: Proper right-to-left text handling for Urdu/Arabic scripts
- **Real-time Transcription**: Instant voice-to-text conversion

### Data Tracking
- **Live Statistics**: Dynamic survey counter on homepage
- **Progress Monitoring**: Individual and team performance metrics
- **Regional Distribution**: Track surveys by province and district
- **Daily/Weekly/Monthly Reports**: Comprehensive analytics for administrators

## 🚀 Quick Start

### Option 1: Standalone HTML (Easiest)

1. Open `public/standalone.html` in any modern web browser
2. No installation required!

### Option 2: React Development Setup

1. **Install Node.js** (version 14 or higher)

2. **Install dependencies**:
```bash
npm install
```

3. **Start development server**:
```bash
npm start
```

4. **Open in browser**:
```
http://localhost:3000
```

### Option 3: Serve Standalone Version

```bash
npm run serve:standalone
```
Then open: `http://localhost:8080/standalone.html`

## 🔑 Demo Credentials

### Admin Account
- **Email**: admin@celts.edu.pk
- **Password**: admin123

### Surveyor Account
- **Email**: surveyor@celts.edu.pk
- **Password**: survey123

## 📁 Project Structure

```
geo-linguistic-survey-project/
├── src/                        # React source files
│   ├── GeoLinguisticSurvey.jsx   # Main component (3000+ lines)
│   ├── App.js                     # App wrapper
│   ├── index.js                   # Entry point
│   └── index.css                  # Styles with Tailwind
├── public/                     # Public assets
│   ├── index.html                # React HTML template
│   └── standalone.html           # Standalone version
├── docs/                       # Documentation
│   └── USER_GUIDE.md             # User guide
├── package.json               # Dependencies
└── README.md                  # This file
```

## 📋 Survey Forms

### Form A - Individual Survey
- Personal information
- Language proficiency
- Education background
- Digital literacy
- Social media usage

### Form B - Participatory Method (Enhanced)
- **Dynamic Participants**: 1-20 group members
- **Individual Tracking**: Each participant's responses recorded separately
- **7 Questions per Person**:
  1. Mother tongue usage occasions
  2. Language of wider communication
  3. Language regions
  4. Similar languages
  5. Top community languages
  6. Cultural pride moments
  7. Language dreams

### Form C - Community Leader Interview
- Leadership information
- Language preservation strategies
- Community initiatives
- Policy recommendations

## 🎤 Speech Recognition Guide

1. **Select Language**: Choose from dropdown (UR/EN/PA/SD/PS)
2. **Click Microphone**: Button turns red when recording
3. **Speak Clearly**: System transcribes in real-time
4. **Click Again**: Stop recording
5. **Edit if Needed**: Manual corrections possible

### Supported Languages
- **Urdu** (ur-PK) - اردو
- **English** (en-US)
- **Punjabi** (pa-PK) - ਪੰਜਾਬੀ
- **Sindhi** (sd-PK) - سنڌي
- **Pashto** (ps-PK) - پښتو

## 💻 Technical Requirements

### Browser Compatibility
- Chrome 90+ (Recommended)
- Firefox 85+
- Safari 14+
- Edge 90+

### Required Browser APIs
- Web Speech API (for voice input)
- Local Storage (for session data)
- Modern JavaScript (ES6+)

## 🔧 Development

### Build for Production
```bash
npm run build
```

### Run Tests
```bash
npm test
```

### Customize Configuration
- Edit `src/GeoLinguisticSurvey.jsx` for component logic
- Modify `src/index.css` for styling changes
- Update `package.json` for dependencies

## 📊 Features Breakdown

### For Administrators
- Approve/reject surveyor registrations
- Monitor real-time survey submissions
- View regional distribution maps
- Track surveyor performance
- Export survey data (coming soon)

### For Surveyors
- Submit surveys with voice input
- Track personal progress
- View assigned areas
- Access survey history
- Start new surveys quickly

## 🌐 Deployment

### Deploy to GitHub Pages
```bash
npm run build
# Deploy build folder to GitHub Pages
```

### Deploy to Netlify
1. Build the project: `npm run build`
2. Drag `build` folder to Netlify

### Deploy to Vercel
```bash
npm i -g vercel
vercel
```

## 🤝 Contributing

We welcome contributions! Please:
1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see LICENSE file for details.

## 🏢 About CeLTS

The Centre for Languages and Translation Studies (CeLTS) at Allama Iqbal Open University (AIOU) is dedicated to:
- Preserving Pakistan's linguistic heritage
- Advancing Urdu language technologies
- Supporting multilingual education
- Conducting linguistic research

## 📞 Contact

**Project Director**: Dr. [Name]  
**Email**: director.celts@aiou.edu.pk  
**Research Team**: linguistic.survey@aiou.edu.pk  
**Website**: [www.aiou.edu.pk](http://www.aiou.edu.pk)

## 🙏 Acknowledgments

- Allama Iqbal Open University (AIOU)
- Centre for Languages and Translation Studies (CeLTS)
- Field surveyors across Pakistan
- Community language activists
- All participating respondents

## 🚦 Status

- ✅ Authentication System
- ✅ Survey Forms (A, B, C)
- ✅ Speech Recognition
- ✅ Dynamic Participant Tracking
- ✅ Admin Dashboard
- ✅ Surveyor Dashboard
- ✅ Real-time Statistics
- ⏳ Data Export Feature (Coming Soon)
- ⏳ Offline Mode (Coming Soon)
- ⏳ Mobile App (Planned)

---

**Version**: 1.0.0  
**Last Updated**: January 2025  
**Developed with ❤️ for Pakistan's Linguistic Heritage**
