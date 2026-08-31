# CareMap Africa — Product Concept & Strategy
## Find The Right Hospital, Right Now.

**Date:** August 31, 2026
**Location Focus:** Starting Port Harcourt, Nigeria → Nigeria → West Africa → Pan-African
**Problem Owner:** Patients, families, first-responders who assume "hospital = treats everything"

---

### 1. REFINED PRODUCT CONCEPT

#### One-Line Pitch
CareMap is a mobile-first directory + emergency navigation platform that matches patients to the nearest hospital that *actually* treats their condition, not just the nearest building with a signboard.

#### Core Problem (Refined)
In Africa, 3 layers of delay kill:
1.  **Information Delay:** Patient doesn't know where to go (goes to general hospital for stroke, needs neurology center).
2.  **Transit Delay:** Wastes 1-3 hours being referred from one facility to another.
3.  **Trust Delay:** Low digital literacy + fear of cost makes people call family instead of data.

Current solutions (Google Maps, hospital websites) list locations but NOT verified clinical capabilities, real-time availability, or plain-language condition mapping.

#### Vision
Become the **Google Maps + 911 Triage for specialized care in Africa** — in any language, on any phone, even offline.

#### Suggested Names (tested for simplicity)
1.  **CareMap** — intuitive, map-based, easy to say in any language
2.  **SAVI** — Save A Life, Verify Instantly
3.  **HospitaFind**
4.  **IleraMap** (Ilera = Health in Yoruba)

Tagline: *"No More Wrong Hospital."*

#### Who Is It For? (Personas)

**1. Mama Blessing (Primary User) - Low Digital Literacy**
- 42, trader in Mile 1, Port Harcourt. Smartphone but mainly WhatsApp/Facebook. Child has sickle cell crisis.
- Needs: Big icons, voice search in Pidgin, "Chest Pain" not "Cardiology", one-tap call.

**2. Daniel - Okada Rider / First Responder**
- Witnesses road accident. Needs nearest TRAUMA center, not eye clinic. Needs offline, fast, emergency button.

**3. Nurse Joy - Clinic Nurse**
- Works at primary health center. Needs to refer correctly. Needs referral pathway + WhatsApp shareable note.

**4. Dr. Emeka - Hospital Admin**
- Wants more appropriate patients, fewer wrong referrals. Willing to update his hospital's profile weekly if it brings insured patients.

---

### 2. FEATURES THAT MAKE IT PRACTICAL & IMPACTFUL

#### A. MVP Features (Must have for Prototype - Port Harcourt)

1.  **Condition-to-Specialty Translator**
    User doesn't search "cardiology". They type/select: "Chest pain", "Cannot breathe", "Belle dey pain for pregnant woman", "Pikin get fever". App maps to specialties using plain language dictionary in English, Pidgin, Hausa, Igbo, Yoruba, Swahili, French.
    Example: `chest pain + left arm pain + sweating` -> Cardiology + Emergency + Suggest calling ambulance.

2.  **Verified Hospital Directory Card**
    Each card shows:
    - Name, photo, verified badge
    - Specialties as ICONS + text (e.g., ❤️ Heart, 🤰 Mother & Child)
    - Distance, travel time (okada/car)
    - Status: OPEN 24H / Closed / Beds Available?
    - Cost tier: ₦ / ₦₦ / ₦₦₦, Insurance accepted (NHIS, private)
    - One-tap: [Call Hospital] [Get Directions] [Share on WhatsApp]

3.  **Map + List Dual View**
    Toggle between map pins (color-coded by specialty) and simple list sorted by nearest + best match. Uses OpenStreetMap + Leaflet (free, works offline with caching).

4.  **Emergency Mode**
    Big red SOS button on every screen. Press -> Shows 3 nearest EMERGENCY/TRAMA hospitals, auto-dials 112/767, shows what to tell dispatcher, shares location link.

5.  **Low-Literacy UX**
    - 3 big buttons on home: [I Need Hospital Now] [For Belle / Woman] [For Accident]
    - Icon-first, text-second
    - Voice Search (Web Speech API) - Speak in Pidgin
    - Text-to-Speech for results: "University of Port Harcourt Teaching Hospital, 2.3km, dem dey treat heart problem"
    - Font size toggle, high contrast

#### B. V2 Features (After validation - Nigeria)

6.  **Real-Time Verification System**
    - Hospital admin app to update: "Cardiologist on duty today? Yes/No"
    - Community verification: "Was this correct? Yes/No" after visit
    - USSD fallback: *347*XXX# to get 3 nearest hospitals via SMS (no internet needed)

7.  **Referral Pathway & Digital Slip**
    Clinic can generate referral code + SMS to receiving hospital. Reduces rejection. Patient shows code.

8.  **Triage Chatbot (Rule-based, not LLM heavy)**
    5-question flow: "Is patient breathing? Is there bleeding?" -> Suggests urgency level and facility type. NOT a diagnosis tool - disclaimer heavy.

9.  **Ambulance & Cost Integration**
    Partner with private ambulance networks (e.g., Emergency Response Africa). Show estimated ambulance ETA + cost. Wallet integration.

#### C. Future / Scale Features (Pan-African)

10. **Offline PWA + IVR Line**
    Works without data after first visit. Call center number for feature phones: press 1 for trauma, 2 for maternity etc. in local languages.

11. **Insurance & NHIA Integration**
    Filter: "Show only hospitals that accept my HMO"

12. **Hospital Performance Transparency**
    Anonymized wait times, maternal mortality rates (from verified sources), patient ratings.

---

### 3. CHALLENGES & MITIGATION STRATEGIES

#### CHALLENGE 1: Data Collection - The Biggest Hurdle
**Problem:** No central, accurate database of hospital specialties in Africa. Many facilities have outdated Google listings. Specialties change when doctors travel.

**Mitigation:**
- **Phase 1 - Manual Curation (Port Harcourt):** Start with 50-100 hospitals. Physically visit or call. Use Medical & Dental Council of Nigeria (MDCN), Rivers State Ministry of Health list, and WHO SARA survey data. Interns + medical students as data collectors.
- **Phase 2 - Partnerships:** Partner with State Ministries of Health, Association of General and Private Medical Practitioners of Nigeria (AGPMPN), teaching hospitals. Offer them free dashboard.
- **Phase 3 - Crowd + Incentive:** Hospitals update their own profile to get more patients. Give "Verified by CareMap + Ministry of Health" badge. Gamify.
- **Data Schema:** Keep it simple: Hospital_ID, Name, GPS, Address, Phone (verified), Specialties (multi-select from 15), Sub-specialties, 24/7 Emergency (Y/N), Equipment (e.g., CT Scan, ICU), Doctors count, Last verified date.

#### CHALLENGE 2: Accuracy & Trust - Life-or-Death Stakes
**Problem:** Wrong info = death + lawsuit. Hospital says it does neurosurgery but surgeon only comes once a month.

**Mitigation:**
- **3-Layer Verification:** 1) Self-reported by hospital admin, 2) Phone verification by CareMap team every 30 days, 3) Community feedback after visit ("Did they treat X?").
- **Confidence Score:** Show "Verified 2 days ago by hospital" vs "Reported by community, not verified".
- **Legal:** Clear disclaimer: "This is an information guide, not medical advice. Always call hospital before going." Register as health information service, not provider.
- **Avoid Real-time Bed Claims in MVP:** Don't claim "3 beds free" unless you have API. Use "Usually has beds" + phone confirmation.

#### CHALLENGE 3: Partnerships with Hospitals
**Problem:** Private hospitals fear transparency, public hospitals have bureaucracy.

**Mitigation:**
- **Value Proposition:** Don't ask for money initially. Offer FREE patient funnel. "We send you patients who actually need your specialty."
- **Start with Private:** Private hospitals in PH (like Meridian, Palmars) are more responsive. Get 10 champions, then use them to convince public.
- **MoU with Government:** Approach Rivers State Primary Health Care Board with pilot data: "We reduced referral delay by X% in 3 months". Align with state health insurance goals.

#### CHALLENGE 4: Connectivity, Literacy, & Business Model
- **Connectivity:** Build as PWA < 2MB, cache for offline, provide USSD/SMS version. Partner with MTN/Airtel for zero-rated data.
- **Literacy:** Test UI with 20 market women in Port Harcourt. Use icons from healthicons.org, Pidgin audio.
- **Monetization (to sustain):**
  Year 1: Grants (GSMA, Gates Foundation, CcHub), Sponsorships
  Year 2: B2B - Hospitals pay $20/mo for premium listing + analytics. HMOs pay for API.
  Year 3: Commission on ambulance referrals, teleconsult.

#### CHALLENGE 5: Regulation
Need to comply with NDPR (Nigeria Data Protection), not store patient health data initially. No diagnosis, only information.

---

### 4. STEP-BY-STEP ROADMAP: From Idea to Pan-African Scale

#### PHASE 0: RESEARCH & VALIDATION (Weeks 1-4) - WHERE YOU ARE NOW
- [ ] **Week 1:** Interview 30 people in Port Harcourt: 15 patients/families who experienced wrong referral, 10 nurses/doctors, 5 ambulance drivers. Document stories.
- [ ] **Week 2:** Build hospital database v0.1 for Port Harcourt: 50 hospitals in spreadsheet with 12 columns. Verify by calling each.
- [ ] **Week 3:** Create paper prototype + WhatsApp prototype. Test: Send broadcast "If you have chest pain, where would you go?" Measure understanding.
- [ ] **Week 4:** Define success metrics: Time-to-right-hospital, % users who found specialty, verification rate.

#### PHASE 1: MVP PROTOTYPE (Weeks 5-10) - BUILD THIS NOW
- [ ] **Tech:** PWA using HTML/CSS/JS + Leaflet + Firebase/Supabase for DB. No need for native app yet.
- [ ] **Content:** Pidgin + English condition dictionary (100 conditions -> 15 specialties). Map Port Harcourt data.
- [ ] **Features:** Search by condition/specialty/location, map view, emergency button, call/directions, WhatsApp share.
- [ ] **Launch:** Test with 100 users (nurses, students, market association). Collect feedback in person. Iterate weekly.
- **Goal:** 500 searches, 70% say "found helpful", 30 hospitals verified.

#### PHASE 2: PILOT & PARTNERSHIPS (Months 3-6) - RIVERS STATE
- [ ] Register business, get MoU with Rivers State Ministry of Health.
- [ ] Hire 2 field officers for verification.
- [ ] Build Hospital Admin Portal (simple) for hospitals to update status.
- [ ] Launch USSD: *347*123# (partner with VAS provider like Afriqpay). Test with feature phones.
- [ ] Integrate 2 ambulance partners.
- [ ] Apply for grants: CcHub, GSMA Mobile for Development, Nigeria Health Innovation Challenge.
- **Goal:** 5,000 users, 150 hospitals in Rivers State, 1 hospital partner paying.

#### PHASE 3: NIGERIA SCALE (Months 7-18)
- [ ] Expand to Lagos, Abuja, Kano using same playbook. Replicate field team model.
- [ ] Add Hausa, Yoruba, Igbo voice prompts. Partner with language labs.
- [ ] Build API for HMOs and healthtechs (Helium Health, Reliance HMO).
- [ ] Add real-time signals: "Doctor on duty" toggle via hospital admin app.
- [ ] Monetize: Premium listings, analytics dashboard for state govts.
- **Goal:** 100k users, 1,000 hospitals, break-even in 2 states.

#### PHASE 4: PAN-AFRICAN SCALE (Year 2-3)
- [ ] Choose next markets based on similar problem + English/French: Ghana, Kenya, Rwanda (strong digital health policy).
- [ ] Localize: French for Francophone Africa, Swahili for East Africa. Partner with Africa CDC, WHO AFRO.
- [ ] Platform: Native Android (lite <5MB), IVR call center, partnerships with telcos for zero-rating.
- [ ] AI Triage (carefully): Use validated symptom checker like Ada Health API, but always with human fallback.
- **Goal:** 1M users across 5 countries, recognized referral tool.

#### TECH STACK RECOMMENDATION (Cheap, Scalable, African Context)
- **Frontend:** PWA - React or even vanilla JS for speed, Leaflet + OpenStreetMap, hosted on Vercel/Netlify
- **Backend:** Supabase (free tier, Postgres, Auth, Real-time) or Firebase
- **Database:** Start with Google Sheets -> Supabase. Keep schema lean.
- **USSD/SMS:** Africa's Talking, Termii, or Onfon
- **Voice:** Web Speech API + pre-recorded audio for low-literacy
- **Analytics:** PostHog (privacy-friendly), no patient data storage
- **Cost:** MVP < $100/month to run

#### KEY METRICS TO TRACK FROM DAY 1
1. Search-to-Call rate (did they call hospital after search?)
2. Time saved (self-reported vs baseline)
3. Verification freshness (% hospitals verified <30 days)
4. Wrong referral rate (feedback: "They couldn't treat me")
5. Retention (do nurses reuse it?)

---

### Final Thought
Don't build "a directory of all hospitals in Africa" on day 1. Build "the most trusted way to find trauma and maternity care in Port Harcourt when you have no time to waste." Nail one city, one use case (accident + childbirth = highest mortality), then expand. The trust you earn from 50 perfectly verified hospitals is worth more than 5,000 unverified listings.

**Next Action for You:** Pick 20 hospitals in PH this week and call them. Ask: "What are your top 3 specialties? Are you open 24/7 for emergency? Can I list you for free?" Their response will teach you more than any document.

Good luck — this can save lives.
