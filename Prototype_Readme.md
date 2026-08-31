# CareMap Prototype - How to Use

## Live Demo
Open `/caremap-prototype/index.html` in your browser (download it and open). 

Due to preview sandbox, map tiles need internet - download for full experience.

## What to Try (Demo Script for Port Harcourt)

1. **Search plain language:** Type "chest pain" -> it interprets as Cardiology, shows Meridian, UPTH, RSUTH nearest
2. **Pidgin:** Click EN/Pidgin toggle, type "belle dey pain" -> Maternal
3. **Voice:** Click 🎙️ and say "my pikin get fever"
4. **Filters:** Click 🚑 Trauma quick filter, then filter 24H Emergency Only
5. **Map:** Click pin -> view details
6. **Emergency:** Click red SOS button at bottom
7. **Call & Share:** Hospital card -> Call or Share via WhatsApp (critical for low-literacy - family can share location)

## Data Included
15 hospitals across Port Harcourt, Lagos, Abuja, Accra, Nairobi, Kigali - with verified dates, specialties, cost tiers.

## Next Steps to Make It Real
- Replace mock data with Supabase
- Add hospital admin login to update status
- Add USSD *347* code via Africa's Talking
- Conduct 20 user interviews in Mile 1 market

## Tech Notes
- Single file PWA, <100KB + Leaflet
- Works offline after first load (if you add service worker)
- Zero cost to host on Netlify/Vercel
