# CareMap Nigeria — Product Concept (Nigeria-Only Version)
## Find The Right Hospital for Naija, Right Now.

**Focus:** NIGERIA ONLY - 36 States + FCT
**Tagline:** *No More Waka Go Wrong Hospital*
**Problem:** For Naija, 1 wrong hospital = 2-3 hours lost + life at risk. Every hospital no dey treat every sickness.

---

### 1. WHY NIGERIA ONLY (Better Strategy)

Instead of pan-African, dominating Nigeria first is smarter:
- **One regulation:** MDCN, NHIA, NPHCDA, NITDA (NDPR)
- **One emergency system:** 112 (NCC), 767 (Lagos), 199 (FRSC)
- **Same languages:** English + Pidgin + Hausa + Yoruba + Igbo covers 90%
- **Telco partnership:** MTN, Airtel, Glo, 9mobile zero-rating easier with NCC
- **Market size:** 230M people, 40k+ hospitals/clinics, but no verified specialty map exists.

**Vision:** Become the official hospital finder for NHIA and State Health Insurance Schemes.

### 2. REFINED FOR NAIJA

**Name:** **CareMap Naija** or **HospitaFind Naija** - "Naija" builds instant trust vs "Africa"

**User Language Mapping (Critical for Naija):**
- English: "chest pain, pregnant, accident"
- Pidgin: "chest dey pain, belle dey pain, motor jam me, pikin dey hot"
- Hausa: "ciwon kirji, ciki, hadari" (for North)
- Yoruba: "irora àyà, oyun, ijamba" (for South-West)
- Igbo: "mgbu obi, ime, ihe mberede" (for South-East)

Your app will have language toggle on every screen.

**Geopolitical Coverage Plan:**
Phase 1: Rivers (Port Harcourt) + Lagos
Phase 2: Abuja + Kano + Ibadan
Phase 3: All 36 states - starting with Teaching Hospitals + Federal Medical Centres (FMCs) in each state capital (easy to verify, 100% have specialties).

### 3. FEATURES FOR NAIJA REALITY

**MVP for Naija:**
1. **State & LGA Filter:** Filter by State (Rivers, Lagos, FCT...) and LGA. People sabi their LGA.
2. **NHIS / State Insurance Filter:** "Show only hospitals wey dey collect NHIS / Rivers State Contributory Health Insurance / Lagos Ilera Eko". This is HUGE - people fear cost.
3. **Cost Transparency:** ₦ = Public/Primary (<5k), ₦₦ = Private general (5k-50k), ₦₦₦ = Private specialist (>50k)
4. **Verified by:** MDCN number, last verified date, "Verified by RSUTH doctor"
5. **One-tap:** Call, Directions (Google Maps), Share on WhatsApp, Share on Facebook (elders use FB)
6. **Emergency for Naija:** 
   - Button shows: CALL 112 (NCC National Emergency) or 767 (Lagos) or 199 (FRSC for road accident)
   - Shows nearest General Hospital + FMC + Teaching Hospital with 24H emergency
   - Text: "Tell them: Location, Wetin happen, Person age"

**V2 for Naija:**
7. **USSD for No-Data Users:** *347*194# - works on small phone. Example flow:
   ```
   Dial *347*194#
   Welcome to CareMap Naija
   1. Accident / Emergency
   2. Belle / Woman
   3. Pikin / Child
   4. Chest / Heart
   Reply with number...
   -> Sends SMS with 3 nearest hospitals + phone numbers
   ```
   Partner: Africa's Talking + MTN.

8. **Hospital Admin App (Simple):** For matron / CMD to update: "We get cardiologist today? Light dey? Bed dey?" Updates via WhatsApp bot if no smartphone.

9. **Referral Slip for PHCs:** Primary Health Centre (PHC) workers generate referral code. Receiving hospital sees code, no rejection.

10. **Ambulance:** Partner with Emergency Response Africa (Lagos), Life Savers (PH), FRSC. Show ETA.

### 4. DATA COLLECTION - NAIJA WAY

**Where to get data (No scraping):**
- **Source 1:** MDCN hospital register + Medical and Dental Council list of accredited hospitals
- **Source 2:** Each State Ministry of Health - Hospital Management Board (e.g., Rivers State Hospitals Management Board)
- **Source 3:** NHIA accredited provider list (public PDF) - 1000+ hospitals
- **Source 4:** Association of General and Private Medical Practitioners of Nigeria (AGPMPN) - state chapters
- **Source 5:** Field verification - NYSC doctors, Community Health Extension Workers (CHEWs)

**Start with 100 hospitals per state:**
- 1 Teaching Hospital (e.g., UPTH, LUTH, UCH Ibadan, AKTH Kano, UNTH Enugu, National Hospital Abuja)
- 1 Federal Medical Centre (FMC) per state
- 3 General Hospitals (state-owned)
- 5 Top private hospitals (from AGPMPN)

**Data Schema for Naija:**
Hospital Name, State, LGA, Address, GPS, Phone (MTN/Glo verified), MDCN Reg No, Specialties (15), 24H? (Y/N), NHIS? (Y/N), State Insurance? (e.g., Ilera Eko), Cost tier, Last verified, Verified by (name + phone), Photo.

### 5. CHALLENGES - NAIJA SPECIFIC

**1. Light & Network:** App must be <2MB PWA, work offline after first load. Cache hospital data for user's state. No heavy images.

**2. Trust:** Nigerians trust word-of-mouth + religious leaders. Solution: Get endorsement from NMA (Nigerian Medical Association) state chapter, and from traditional rulers / market women leaders in PH.

**3. Regulation:** Must register with NITDA for NDPR (don't store patient health data). Add disclaimer: "Na information we dey give, no be doctor advice. Call hospital first."

**4. Money:** Hospitals won't pay at first. Business model for Naija:
   - Year 1: Grants (CcHUB, GSMA, Tony Elumelu Foundation, Lagos State Science & Tech)
   - Year 2: Hospitals pay ₦10k/month for premium + HMOs pay for API (₦50 per referral)
   - Year 3: State governments pay for dashboard (e.g., Rivers State pays to see referral gaps)

**5. Quack Hospitals:** Many unregistered. Solution: Only list MDCN-registered + show MDCN number. Red flag if not verified in 60 days.

### 6. ROADMAP - NAIJA ONLY

**PHASE 0: RESEARCH (Weeks 1-4) - Port Harcourt**
- Interview 30 people for Mile 1, Rumuola, Borokiri: "Wen last you go wrong hospital? Wetin happen?"
- Build sheet of 80 hospitals in Rivers State (all LGAs)
- Test WhatsApp broadcast: "If person get chest pain for PH, where e go go?"

**PHASE 1: MVP - Rivers + Lagos (Weeks 5-12)**
- Build Naija PWA (prototype ready)
- Cover Rivers (80) + Lagos (100) = 180 hospitals verified
- Features: Search in Pidgin, State/LGA filter, NHIS filter, SOS, WhatsApp share
- Test with 200 users: 50 nurses/CHEWs, 50 okada riders, 100 market women/students
- Success: 1000 searches, 80% find hospital, 50% call hospital

**PHASE 2: PILOT - 6 Zones (Months 4-9)**
- Add: Abuja (FCT), Kano (North-West), Ibadan (South-West), Enugu (South-East), Maiduguri (North-East)
- Total: 7 states, ~600 hospitals
- Build: USSD *347*194#, Hospital Admin WhatsApp Bot, Hausa/Yoruba/Igbo translations (hire translators)
- Partnerships: MoU with NHIA, MoU with 2 State Health Insurance Agencies (Rivers + Lagos), FRSC for accident data
- Goal: 20k users, 2 ambulance partners

**PHASE 3: ALL 36 STATES (Months 10-24)**
- Use NYSC + CHEW network for verification: Each state has 2 field officers (corpers)
- Build API for healthtechs: Helium Health, RelianceHMO, Clafiya, etc.
- Launch State Dashboards: Show government where specialty gaps dey (e.g., "Bayelsa no get neurosurgeon")
- Monetize: Premium listings ₦10k/mo, HMO API, State gov dashboard ₦500k/year
- Goal: 500k users, 5,000 hospitals, break-even

**PHASE 4: NATIONAL STANDARD (Year 3)**
- Become official referral tool for NHIA
- Integrate with National Emergency Number 112 (NCC)
- IVR line: Call 122 for CareMap voice (for illiterate)
- Add telemedicine triage with licensed doctors (NMA approved)

### 7. TECH FOR NAIJA

- **Frontend:** PWA, vanilla JS or React, Leaflet + OpenStreetMap (free, no Google billing wahala)
- **Backend:** Supabase (Postgres, free tier) or Firebase - host for Naija
- **USSD/SMS:** Africa's Talking, Termii, Bulk SMS Nigeria
- **Hosting:** Vercel + Cloudflare (fast for Naija network)
- **Size:** <2MB total, no video, compressed images
- **Offline:** Service worker caches user's state hospitals

### 8. METRICS FOR NAIJA

1. Time to right hospital (target: reduce from 2hrs to 30mins)
2. Wrong referral rate: % wey go hospital wey no fit treat them (target <10%)
3. Call-through rate: % wey call hospital after search (target >40%)
4. Verification freshness: % hospitals verified <30 days (target >80%)
5. NHIS usage: % users wey filter for NHIS

**Final:** For Naija, trust > tech. If market women for Mile 1 trust your app because e dey speak Pidgin and e show correct phone number wey dey pick, you don win. Start with Rivers, nail am, then Lagos go beg you to come.

Next step: Call 20 hospitals for PH this week. Ask them for MDCN number + specialties. Na your MVP data be that.
