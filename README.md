# SUVIDHA - Smart Urban Digital Helpdesk Assistant

<div align="center">

![SUVIDHA Logo](https://img.shields.io/badge/SUVIDHA-Kiosk-0066cc?style=for-the-badge)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

**A modern, touch-optimized public kiosk application for government services**

[Live Demo](#) • [Documentation](./BACKEND_API_DOCS.md) • [Report Bug](#) • [Request Feature](#)

</div>

---

## 🏆 C-DAC Hackathon 2026

This project was developed for the C-DAC Smart Cities Hackathon, focusing on creating an accessible, multilingual digital helpdesk for urban services.

## ✨ Features

### 🎯 Core Services
- ⚡ **Electricity** - New connections, load changes, complaints, bill payments
- 🔥 **Gas** - Service requests, meter installations, billing
- 💧 **Water** - Connection management, complaints, payments
- 🗑️ **Waste Management** - Collection schedules, complaints

### 💳 Bill Payment System
- 📊 View outstanding bills with due dates and late fees
- 💰 Multi-select bill payment
- 🎨 5 payment methods: UPI, Card, Cash, Net Banking, Wallet
- 🧾 Digital receipts with QR codes
- ⚠️ Automatic late fee calculation
- 📱 Mock bill data for demonstration

### 🌐 User Experience
- 🌍 **Bilingual Support** - English & Hindi (with regional language support)
- 📱 **Touch-Optimized** - Large buttons and intuitive navigation
- 🎨 **Modern UI** - Gradients, animations, glassmorphism effects
- 🔐 **Authentication** - OTP verification & Guest mode
- 📄 **Digital Receipts** - QR codes for request tracking
- 📊 **Status Tracking** - Real-time request monitoring
- ♿ **Accessibility** - High contrast mode, screen reader support

## 🚀 Quick Start

### Prerequisites
- Node.js 18 or higher
- npm or bun package manager

### Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/suvidha-kiosk.git
cd suvidha-kiosk

# Install dependencies
npm install

# Start development server
npm run dev
```

Open [http://localhost:8080](http://localhost:8080) to view the app.

## 📦 Available Scripts

```bash
# Development
npm run dev          # Start dev server on port 8080

# Production
npm run build        # Build for production
npm run preview      # Preview production build

# Code Quality
npm run lint         # Run ESLint
npm run type-check   # Run TypeScript compiler check
```

## 🎨 Tech Stack

### Frontend
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite 5
- **Styling**: Tailwind CSS + Shadcn/UI components
- **State Management**: Zustand
- **Data Fetching**: TanStack Query (React Query)
- **Forms**: React Hook Form + Zod validation
- **Routing**: Custom routing logic
- **Date Handling**: date-fns
- **QR Codes**: qrcode.react
- **Icons**: Lucide React

### Backend
- **Database**: PostgreSQL (via Supabase)
- **API**: Supabase Edge Functions
- **Authentication**: Supabase Auth
- **Storage**: Supabase Storage

## 📁 Project Structure

```
suvidha-kiosk/
├── src/
│   ├── components/          # React components
│   │   ├── ui/             # Shadcn UI components
│   │   ├── BillCard.tsx    # Bill display card
│   │   ├── BillPayment.tsx # Payment flow component
│   │   ├── Dashboard.tsx   # Main dashboard
│   │   ├── PaymentMethodSelector.tsx
│   │   ├── PaymentReceipt.tsx
│   │   └── ...
│   ├── lib/
│   │   ├── api.ts          # API client functions
│   │   ├── hooks.ts        # React Query hooks
│   │   ├── mockBills.ts    # Demo bill data generator
│   │   ├── serviceData.ts  # Service configurations
│   │   ├── store.ts        # Zustand state management
│   │   ├── translations.ts # i18n translations
│   │   └── utils.ts        # Utility functions
│   ├── pages/
│   │   └── Index.tsx       # Main app routing
│   ├── index.css           # Global styles & design system
│   └── main.tsx            # App entry point
├── supabase/
│   └── functions/          # Edge functions
├── public/                 # Static assets
├── .env.example            # Environment variables template
├── vercel.json             # Vercel deployment config
└── README.md               # This file
```

## 🎯 Bill Payment Demo

The application includes realistic mock bills for demonstration purposes:

### Sample Bills by Service Type

| Service | Bills | Amount Range | Features |
|---------|-------|--------------|----------|
| Electricity | 3 bills | ₹1,250 - ₹1,420 | Late fees, overdue indicators |
| Gas | 2 bills | ₹850 - ₹920 | Billing periods, due dates |
| Water | 3 bills | ₹450 - ₹510 | Multi-month tracking |
| Waste | 1 bill | ₹200 | Monthly collection fee |

**Features:**
- Automatic late fee calculation (2% per month)
- Overdue indicators with visual alerts
- Multi-bill selection and payment
- Payment simulation with transaction IDs
- Digital receipt generation

## 🔧 Environment Variables

Create a `.env` file in the root directory:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

> **Note**: Get these values from your Supabase project settings at [supabase.com](https://supabase.com)

## 🌐 Deployment

### Deploy to Vercel (Recommended)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/suvidha-kiosk)

Or manually:

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel --prod
```

### Deploy to Netlify

```bash
# Build the project
npm run build

# Deploy dist folder to Netlify
# Or use drag-and-drop at app.netlify.com/drop
```

See [deployment guide](./docs/DEPLOYMENT.md) for more options.

## 🎨 Design System

### Color Palette
- **Primary**: Government Blue (#2c5282)
- **Accent**: Teal (#2c7a7b)
- **Success**: Green (#2f855a)
- **Warning**: Amber (#d69e2e)
- **Destructive**: Red (#e53e3e)

### Service Colors
- **Electricity**: Yellow (#f59e0b)
- **Gas**: Orange (#f97316)
- **Water**: Blue (#3b82f6)
- **Waste**: Green (#10b981)

### Typography
- **Primary Font**: Inter
- **Hindi Font**: Noto Sans Devanagari

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Team

**Project developed for C-DAC Hackathon 2026**

## 🙏 Acknowledgments

- C-DAC for organizing the Smart Cities Hackathon
- Supabase for backend infrastructure
- Shadcn/UI for beautiful component library
- The open-source community

## 📞 Support

For support, email your-email@example.com or open an issue on GitHub.

---

<div align="center">

**Made with ❤️ for Digital India**

[⬆ Back to Top](#suvidha---smart-urban-digital-helpdesk-assistant)

</div>
