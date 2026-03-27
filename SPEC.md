# WeMuslim Clone - Islamic Web App Specification

## Project Overview
- **Project Name**: WMuslim - Your Islamic Companion
- **Type**: Next.js Web Application
- **Core Functionality**: Comprehensive Islamic lifestyle app with prayer times, Quran, duas, qibla direction, and more
- **Target Users**: Muslims worldwide seeking daily Islamic resources

## UI/UX Specification

### Layout Structure
- **Header**: Fixed navigation with logo, main menu, search
- **Hero**: Full-width hero with prayer times widget
- **Content Sections**: Cards-based layout for features
- **Footer**: Links, newsletter, social media
- **Responsive**: Mobile-first, breakpoints at 640px, 768px, 1024px

### Visual Design

#### Color Palette
- **Primary**: `#1a5f4a` (Deep Islamic Green)
- **Secondary**: `#c9a227` (Golden/Brass)
- **Accent**: `#8b2332` (Burgundy/Maroon)
- **Background**: `#0d1f17` (Dark Forest Green)
- **Surface**: `#142822` (Card background)
- **Text Primary**: `#f5f5f0` (Off-white)
- **Text Secondary**: `#a8b5a5` (Muted green)
- **Gradient**: `linear-gradient(135deg, #0d1f17 0%, #1a3d2e 100%)`

#### Typography
- **Font Family**: 
  - Headings: "Amiri" (Arabic-style serif)
  - Body: "Nunito" (clean sans-serif)
  - Arabic: "Amiri Quran"
- **Sizes**: 
  - H1: 3rem/48px
  - H2: 2rem/32px
  - H3: 1.5rem/24px
  - Body: 1rem/16px

#### Spacing
- Base unit: 8px
- Section padding: 80px vertical
- Card padding: 24px
- Gap between cards: 24px

#### Visual Effects
- Cards: Subtle glow effect with green
- Hover: Scale 1.02 with shadow
- Buttons: Gradient backgrounds with hover animations
- Background: Geometric Islamic patterns (subtle)
- Loading: Animated moon/star

### Components
1. **Navigation Bar** - Sticky, glass-morphism effect
2. **Prayer Times Widget** - Current prayer, countdown, all times
3. **Feature Cards** - Icon, title, description, action
4. **Quran Reader** - Surah list, verses, translation
5. **Dua Cards** - Category, Arabic text, translation
6. **Qibla Compass** - Animated compass with direction
7. **Hijri Calendar** - Current date, upcoming events
8. ** Mosque Finder** - Map placeholder, search
9. **Search Bar** - Global search with instant results
10. **Footer** - Links, contact, social icons

## Functionality Specification

### Core Features
1. **Prayer Times** - Auto-detect location, display 5 prayer times with countdown
2. **Quran** - 114 surahs, verses, translations (English)
3. **Daily Duas** - Morning/Evening duas, post-prayer duas
4. **Qibla Direction** - Compass-based qibla finder
5. **Hijri Calendar** - Current hijri date, important dates
6. **99 Names of Allah** - Beautiful display with meanings
7. **Islamic Events** - Calendar of Islamic events
8. **Tasbih** - Digital prayer beads counter

### Data
- All data embedded (Quran, duas, 99 names, prayer times calculation)
- Location-based prayer times using browser geolocation
- Offline-capable with service worker

### SEO Features
- Semantic HTML5
- Meta tags, Open Graph, JSON-LD
- Sitemap, robots.txt
- Fast loading, image optimization
- Server-side rendering

## Acceptance Criteria
- [ ] App loads without errors
- [ ] Prayer times display correctly
- [ ] All 114 surahs accessible
- [ ] Duas display with Arabic + translation
- [ ] Qibla compass shows direction
- [ ] Mobile responsive at all breakpoints
- [ ] SEO meta tags present
- [ ] Fast LCP under 2.5s
