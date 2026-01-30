# WeTrip - Student Travel Matching Platform

🎓✈️ A modern web application for students to find travel companions who match their vibe, budget, and schedule.

## Features

- **Student Verification**: Email verification for .edu and .ac.uk addresses
- **Smart Matching**: AI-powered compatibility scoring based on:
  - Date overlap
  - Shared interests
  - Budget preferences
  - Travel pace
- **Real-time Chat**: Communicate with matched travel pals
- **Smart Expense Splitting**: Track and split trip expenses easily
- **Trip Ratings**: Build trust through post-trip reviews

## Tech Stack

- **Frontend**: HTML5, CSS3 (Tailwind CSS)
- **JavaScript**: Vanilla JS (no frameworks)
- **Storage**: localStorage (demo/MVP)
- **Deployment**: Vercel-ready

## Quick Start

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/wetrip.git
cd wetrip
```

2. Open `index.html` in your browser:
```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

Or use a local server:
```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve
```

Then visit `http://localhost:8000`

### Deploy to Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/wetrip)

**Manual deployment:**

1. Install Vercel CLI:
```bash
npm install -g vercel
```

2. Deploy:
```bash
vercel
```

3. Follow the prompts and your site will be live!

## Project Structure

```
wetrip/
├── index.html          # Home page (sign up/login)
├── onboarding.html     # Profile setup & verification
├── matching.html       # Trip builder & matching system
├── matched.html        # Chat, expense split, ratings
├── README.md           # This file
└── vercel.json         # Vercel configuration
```

## Usage Guide

### 1. Sign Up
- Use any `.edu` or `.ac.uk` email address
- Create a password

### 2. Create Profile
- Fill in basic info (name, birthday, intro)
- Select travel preferences:
  - Pace: Chill / Balanced / Intense
  - Interests: Food, Museums, Hiking, etc.
  - Budget: Budget / Mid / Comfort
- Verify student email
- (Optional) Add phone verification

### 3. Create a Trip
- Enter destination (e.g., "Paris")
- Set travel dates
- Choose budget tier
- Set preferences (1:1 or group, gender preference)

### 4. Match & Connect
- View compatibility scores (0-100%)
- See why you match (shared interests, date overlap, etc.)
- Send match requests
- Start chatting when accepted

### 5. Plan Together
- **Chat**: Coordinate plans in real-time
- **Split Expenses**: Track who paid what
- **Rate Trip**: Leave feedback after the trip

## Demo Users

The app includes 8 demo users for testing. Try searching for trips to:
- **Paris** (March 2026) - Most demo users
- **Barcelona** (April 2026)
- **Amsterdam** (April 2026)
- **London** (June 2026)

## Configuration

All data is stored in browser `localStorage` for demo purposes. In production, you would integrate:
- Backend API (Node.js, Python, etc.)
- Database (PostgreSQL, MongoDB, etc.)
- Real authentication system
- Payment processing for expense settlement

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - see LICENSE file for details

## Contact

For questions or support, email: hello@wetrip.com

## Roadmap

- [ ] Backend integration
- [ ] Real-time notifications
- [ ] Mobile app (React Native)
- [ ] Payment integration
- [ ] Multi-language support
- [ ] Advanced safety features
- [ ] Social media integration

---

Made with ❤️ by students, for students
