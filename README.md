# SLS Digital Agency - Portfolio Website

A stunning, high-performance portfolio website for a digital marketing agency featuring advanced animations, 3D elements, and modern UI design.

## 🚀 Features

### Core Features
- ✨ **Modern UI/UX** - Clean, professional design with glassmorphism effects
- 🎨 **3D Animations** - Interactive Three.js scenes with floating geometric shapes
- 🎭 **Framer Motion** - Smooth page transitions and scroll animations
- 📱 **Fully Responsive** - Mobile-first design that works on all devices
- ⚡ **High Performance** - Optimized images, code splitting, and lazy loading
- 🎯 **SEO Optimized** - Meta tags, sitemap, robots.txt, and structured data
- 🔒 **Type Safe** - Built with TypeScript for better development experience

### Pages & Sections

#### Home Page
- Hero section with 3D animated background
- Services overview with interactive cards
- Animated stats counter
- Portfolio preview
- Client testimonials carousel
- Call-to-action section

#### Services Page
- Detailed service cards with expand/collapse functionality
- 7 comprehensive services:
  - Photo Editing
  - Video Editing
  - Reels Creation
  - Social Media Management
  - Social Media Reach
  - Ad Campaigns
  - SEO Marketing
- Process workflow visualization
- Pricing tiers

#### Portfolio Page
- Filterable project grid
- Case study modals with detailed information
- Before/After comparisons
- Project metrics and results
- Category filtering

#### Contact Page
- Multi-step form with validation
- Real-time form validation using Zod
- Contact information cards
- Social media links
- FAQ section

#### About Page
- Company story and mission
- Core values showcase
- Team member profiles
- Career opportunities section

## 🛠️ Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **3D Graphics**: Three.js, React Three Fiber, Drei
- **Smooth Scrolling**: Lenis
- **Form Handling**: React Hook Form
- **Validation**: Zod
- **Charts**: Recharts
- **Icons**: Lucide React
- **Image Optimization**: Next.js Image

## 📦 Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd sls-digital-agency
```

2. **Install dependencies**
```bash
npm install
```

3. **Run the development server**
```bash
npm run dev
```

4. **Open your browser**
Navigate to [http://localhost:3000](http://localhost:3000)

## 🏗️ Project Structure

```
sls-digital-agency/
├── app/                        # Next.js App Router pages
│   ├── about/                  # About page
│   ├── contact/                # Contact page
│   ├── portfolio/              # Portfolio page
│   ├── services/               # Services page
│   ├── layout.tsx              # Root layout
│   ├── page.tsx                # Home page
│   ├── globals.css             # Global styles
│   ├── sitemap.ts              # SEO sitemap
│   └── robots.ts               # SEO robots.txt
├── components/                 # React components
│   ├── 3d/                     # Three.js 3D components
│   ├── about/                  # About page components
│   ├── contact/                # Contact page components
│   ├── portfolio/              # Portfolio components
│   ├── sections/               # Home page sections
│   ├── services/               # Services components
│   ├── Navigation.tsx          # Main navigation
│   ├── Footer.tsx              # Footer component
│   └── SmoothScroll.tsx        # Smooth scroll wrapper
├── lib/                        # Utility functions
│   └── utils.ts                # Helper functions
├── public/                     # Static assets
├── tailwind.config.ts          # Tailwind configuration
├── tsconfig.json               # TypeScript configuration
├── next.config.mjs             # Next.js configuration
└── package.json                # Dependencies

```

## 🎨 Customization

### Colors
Edit `tailwind.config.ts` to customize the color scheme:
```typescript
colors: {
  primary: { ... },  // Blue shades
  accent: { ... },   // Purple/Pink shades
}
```

### Content
1. **Services**: Edit `components/services/ServiceCards.tsx`
2. **Portfolio**: Edit `components/portfolio/PortfolioGrid.tsx`
3. **Team**: Edit `components/about/TeamSection.tsx`
4. **Contact Info**: Edit `components/contact/ContactInfo.tsx`

### Images
Replace placeholder images with your own:
- Use high-quality images (min 1920x1080 for hero sections)
- Optimize images before uploading
- Update image URLs in component files

### SEO
Update SEO information in:
- `app/layout.tsx` - Default metadata
- Individual page files - Page-specific metadata
- `app/sitemap.ts` - Sitemap URLs
- `app/robots.ts` - Robots rules

## 🚀 Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Import project in [Vercel](https://vercel.com)
3. Configure environment variables (if any)
4. Deploy!

### Other Platforms
The app can be deployed to any platform that supports Next.js:
- Netlify
- AWS Amplify
- Railway
- DigitalOcean App Platform

Build command:
```bash
npm run build
```

Start command:
```bash
npm start
```

## ⚡ Performance Optimizations

### Implemented
- ✅ Image optimization with Next.js Image
- ✅ Code splitting and lazy loading
- ✅ Smooth scrolling with Lenis
- ✅ Optimized 3D rendering
- ✅ CSS optimization with Tailwind
- ✅ Font optimization with Next/Font

### Recommendations
- Use WebP format for images
- Implement CDN for static assets
- Enable compression in production
- Monitor with Lighthouse and Web Vitals

## 🔧 Scripts

```bash
# Development
npm run dev          # Start dev server

# Production
npm run build        # Build for production
npm start            # Start production server

# Linting
npm run lint         # Run ESLint
```

## 📝 Form Integration

The contact form is currently set up with client-side validation. To integrate with a backend:

1. **Option 1: API Route**
   - Create `app/api/contact/route.ts`
   - Add your email service (SendGrid, Resend, etc.)

2. **Option 2: Form Service**
   - Use services like Formspree, Formspark, or Web3Forms
   - Update form action in `components/contact/ContactForm.tsx`

3. **Option 3: Database**
   - Set up Prisma with your database
   - Store submissions for later review

## 🎯 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📄 License

This project is licensed under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 💬 Support

For support, email hello@slsdigital.com or create an issue in the repository.

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Framer Motion](https://www.framer.com/motion/)
- [Three.js](https://threejs.org/)
- [Unsplash](https://unsplash.com/) for placeholder images

---

Built with ❤️ by SLS Digital Agency

