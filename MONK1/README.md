# MONKWAVES- Earning Platform Website

A modern, premium web application for the MONKWAVESearning platform built with HTML, CSS, and JavaScript.

## 🎨 Features

- **Modern Design**: Purple gradient theme with smooth animations and micro-interactions
- **Responsive Layout**: Works perfectly on desktop, tablet, and mobile devices
- **Premium Aesthetics**: Google Fonts (Inter), vibrant colors, glassmorphism effects
- **Smooth Animations**: Entrance animations, hover effects, and transitions
- **Complete User Flow**: Sign up → Sign in → Landing page → Payment activation

## 📁 File Structure

```
MONK1/
├── index.html              # Main landing page with 12+ earning methods
├── signin.html             # User sign in page
├── signup.html             # User registration page
├── payment-select.html     # Payment method selection page
├── payment-mtn.html        # MTN Uganda payment activation
├── payment-airtel.html     # Airtel Uganda payment activation
├── styles.css              # Complete design system and styles
└── README.md               # This file
```

## 🚀 Pages Overview

### 1. Landing Page (index.html)
- Hero section with call-to-action buttons
- Statistics section (20,000+ active users)
- About section with key benefits
- 12+ earning methods in animated grid:
  - Chat with Foreigners (UGX 10,000-20,000 daily)
  - Watch YouTube & TikTok Videos
  - Play Games
  - Listen to Music
  - Answer Trivia
  - Click Paid Ads
  - WhatsApp Status Views
  - Download Apps
  - Daily Login Bonus
  - Spin & Win
  - Complete Surveys
  - Instant Loans

### 2. Sign In Page (signin.html)
- Clean login form
- Username/Email and password fields
- Password visibility toggle
- "Forgot Password" link
- Link to sign up page

### 3. Sign Up Page (signup.html)
- Comprehensive registration form
- Fields: Username, Mobile Number, Email, Password, Confirm Password, Country
- Uganda country code (+256) with flag
- Password visibility toggles
- Terms and Privacy Policy acceptance
- Link to sign in page

### 4. Payment Selection Page (payment-select.html)
- Clean, modern interface for choosing payment method
- Three colorful buttons:
  - **Red button**: Pay with Airtel Uganda
  - **Yellow button**: Pay with MTN Uganda
  - **Green button**: Go to Dashboard
- Smooth entrance and staggered button animations
- Links to respective payment activation pages

### 5. Payment Pages
- **MTN Uganda** (payment-mtn.html): Dial *165*3#, ID: 484015
- **Airtel Uganda** (payment-airtel.html): Dial *185*9#, ID: 6374079
- Step-by-step payment instructions
- Copy-to-clipboard functionality
- Phone number input for activation
- Transaction tracking table
- Cross-linking between payment methods

## 🎨 Design System

### Color Palette
- **Primary Purple**: #7c3aed
- **Accent Orange**: #ff9d5c
- **Accent Yellow**: #fbbf24
- **Success Green**: #10b981
- **Gradients**: Purple gradient backgrounds

### Typography
- **Font Family**: Inter (Google Fonts)
- **Weights**: 300, 400, 500, 600, 700, 800
- **Smooth rendering**: Antialiased

### Components
- Buttons (Primary, Secondary, Success, Orange)
- Form inputs with focus states
- Cards with hover effects
- Animated method cards
- Payment instruction steps
- Transaction tables

## 🌟 Key Features

1. **Smooth Animations**
   - Fade-in entrance animations
   - Scroll-triggered card animations
   - Hover effects with transforms
   - Button ripple effects

2. **Interactive Elements**
   - Password visibility toggles
   - Copy-to-clipboard buttons
   - Form validation
   - Local storage for user sessions

3. **User Experience**
   - Clear navigation flow
   - Responsive design
   - Accessible forms
   - Loading states
   - Success feedback

## 🛠️ How to Use

1. **Open the website**:
   - Double-click `index.html` to open in your browser
   - Or right-click → Open with → Your preferred browser

2. **User Flow**:
   - Start at `index.html` (landing page)
   - Click "REGISTER NOW" → `signup.html`
   - Or click "LOGIN" → `signin.html`
   - After login, click any earning method
   - Complete payment activation (MTN or Airtel)

3. **Testing**:
   - All forms have validation
   - User data stored in localStorage
   - Payment activation simulates transaction verification

## 📱 Responsive Breakpoints

- **Desktop**: 1200px+ (optimal viewing)
- **Tablet**: 768px - 1199px
- **Mobile**: < 768px (stacked layout)

## 🎯 Browser Compatibility

- ✅ Chrome (recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Opera

## 💡 Technical Details

- **No dependencies**: Pure HTML, CSS, JavaScript
- **No build process**: Ready to run immediately
- **Local storage**: For user session management
- **SEO optimized**: Proper meta tags and semantic HTML
- **Performance**: Optimized animations and transitions

## 🎨 Customization

To customize colors, edit the CSS variables in `styles.css`:

```css
:root {
  --primary-purple: #7c3aed;
  --accent-orange: #ff9d5c;
  /* ... more variables */
}
```

## 📄 License

© 2025 MONKWAVES. All rights reserved.

---

**Built with ❤️ using modern web technologies**
