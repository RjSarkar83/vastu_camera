# ArtVision Cams — v17 (Ultra-minimal welcome)

v17 = v16 ka sab kuch + welcome screen se **saara bhaari text hata diya** (user request). Ab welcome par sirf: logo → "कैमरा चुनें" → 2 camera cards → (recce: site form) → Start. Neeche v16 ka changelog bhi hai.

## 🆕 v17 me kya hata

| Hataya | Kahan tha |
|---|---|
| `ArtVision · भारत के लिए बनाया गया • पारदर्शी और सरल` (made-in line) | logo ke neeche |
| `🧭 दिशा-कैमरा · 🎨 रेसी-कैमरा — जो चाहिए वो चुनें` (tagline) | camera cards ke upar |
| `🎨 नई रेसी — 4 चीज़ें भरें …` (recce hint card) | recce mode welcome |
| `🏷️ साइट और साइज़` + `✍️ एक बार भरें → 📸 ढेरों फ़ोटो` (form heading + subtitle) | recce form card — heading rakhi, subtitle hataya |
| `ये ऐप भरोसेमंद क्यों है?` (trust details, 7 lines) | Start button ke neeche |

Unka CSS + i18n dict entries bhi saaf. **Zero functional change** — koi feature/workflow nahi hata.

---

# v16 (Minimal details)

यह **v16** है। v15 के सारे features वही हैं — बस पूरे ऐप का text छोटा, साफ़ और **emoji/icon-first** कर दिया गया (welcome cards, 3-step lists, settings hints, help modal, mark modal, pause overlay)। लंबे वाक्य हटे, काम emoji बताते हैं:
🧭 दिशा · 📐 डिग्री · 📍 GPS · 🏷️ साइट · 🎨 रेसी · ✏️ मार्किंग · 📏 साइज़ · 🧱 मटेरियल · 🏙️ टाउन · 📁 folder · ⚑ समस्या · ⚡ तेज़ शॉट · 📦 ZIP · 🔋 पावर-सेव · 💤 idle

हिंदी/English दोनों में emoji दिखते हैं। कामकाज में कोई बदलाव नहीं — कोई feature नया या हटा नहीं। नीचे v13/v14/v15 sections में पुराना ब्यौरा है।

## 🆕 v16 में क्या बदला

- Welcome: दोनों camera cards 1-line emoji summary; "नई रेसी" hint compact (🏷️ साइट · 📏 साइज़ · 🧱 मटेरियल · 🏙️ टाउन → 8 shots)
- 3-step lists (Vastu + Recce): हर step 1 short line + emoji
- Settings: हर row ka hint chhota (🔋 power-save, 💤 idle, ⚡ तेज़ शॉट, 📦 ZIP टाइप-फ़ोल्डर)
- Help / Mark / Pause overlays: emoji-led short lines
- Gallery / report headings: 🖼️ गैलरी, 📁 फ़ोल्डर, 🧾 सेशन
- Fix: welcome `<b>` nesting structure — camera view ab सही जगह (mobile 390×844 verified)

---

## 📦 ZIP में क्या है (कुल 8 files)

| फ़ाइल | काम |
|---|---|
| `index.html` | पूरा ऐप (CSS+JS+दोनों logos embed — अकेले भी चलती है) |
| `manifest.json` | PWA install + 2 shortcuts (Vastu / Recce) |
| `sw.js` | Offline shell (network-first, v16 cache) |
| `logo-primary-white.png` | फ़ोटो पर सफ़ेद watermark logo (stamp) |
| `icon.svg` / `icon-192.png` / `icon-512.png` | App icons |
| `README.md` | यही गाइड |

Removed: `logo-primary.png`, `logo-mark.png` (अब HTML में embed), कोई build/temp फ़ाइल नहीं।

## 🚀 अपडेट कैसे करें

1. ZIP खोलें → सारी फ़ाइलें अपने `vastu_camera` repo में upload करें (replace करते समय "Add files" से सभी एक साथ डालें)।
2. Commit → GitHub Pages 1–2 मिनट में live।
3. पुराना version दिखे तो: tab पूरा बंद कर फिर खोलें (या DevTools → Service Workers → Unregister)।

---

## 🎨 v11 में और Minimal क्या हुआ

- **Welcome page सिर्फ़ 1 screen:** logo (bina भारी chip), 2 camera cards, Auto/सामने/पीछे segment, Start — बस।
- **"3 steps" अब collapsible** — default बंद, ज़रूरत पर खोलें। पेज आधा छोटा।
- **Trust & device-help** भी flat collapsible rows (boxes/shadows हटे)।
- Recce accent-कम: session badge, summary, filename अब neutral grey — coral सिर्फ़ जहाँ ज़रूरी (shutter, error, delete)।
- **Camera chrome पतला:** chips 10.5px translucent, compass 72px, mini-card हल्का।
- **Zoom control** अब दाईं तरफ़ बीच में — direction strip / mini-card / bottom bar से कोई टकराव नहीं।

## 🐛 v11 Bug Fixes (tested)

1. **Marking editor बंद करने पर camera अटकता था** — X / backdrop / Escape से बंद करने पर कैमरा paused रह जाता था। अब हमेशा auto-resume। ✅
2. **"कोई कैमरा नहीं मिला" error card side-panel के नीचे छिप जाता था** — नए user के लिए Retry/Upload दबाया ही नहीं जा पाता था। अब error पर panel अपने आप बंद, card सबसे ऊपर (z-58), buttons tap-able। ✅
3. **Camera double-start race** (flip/retry दो बार दबाने पर संघर्ष) — guard लगाया। साथ ही `resumeCamera` अब active stream को दोबारा शुरू नहीं करता। ✅

Clean-up: 3 unused functions, 1 unused SVG symbol, 2 dead CSS rules हटाए। JS console errors: **0**।

## ✅ Final Test (headless Chrome + fake camera)

- Camera start → GPS → zoom 1.5× → capture → stamped photo ✅
- Direction panel, quick strip, grid toggle, settings ✅
- Gallery → HTML report + CSV download ✅
- Recce: form → filename auto → marking → save → PDF ✅
- Error path: permission denied → error card → upload se aage ✅
- 320px phone → dark mode → कोई overflow नहीं ✅

## 🧭 दोनों कैमरे (वैसे ही)

1. **Architecture & Construction Vastu Camera** — दिशा, डिग्री, GPS, साइट डिटेल्स, वास्तु सुझाव, compass, session, report।
2. **Branding Recce Camera** — सिर्फ़ line marking (pen/line/arrow/box/point+note), साइज़ + मटेरियल caption, auto filename, session report, PDF।

कोई server नहीं, कोई login नहीं, कोई CDN नहीं — सब कुछ आपके device पर।

## 🆕 v12 — नाम में date/time/location + Folder gallery + Bulk ZIP

### 1. 📄 File name (दोनों कैमरे)
- **Vastu:** `Gwalior_North_2026-12-06_14-32-09_26p2183_78p1828.jpg`
  (Site/Town · दिशा · **date** · **time** · **GPS location**)
- **Recce:** `City_Center_Store_20x10ft_Flex_2026-12-06_14-32-09_26p2183_78p1828.jpg`
- Welcome → **“गैलरी फ़ोल्डर — town / store”** में Town और Area एक बार भरें — नाम + folder दोनों में लगेंगे।

### 2. ✏️ गैलरी से Edit
- हर gallery photo पर **Edit** button — marking editor खुलता है।
- पहले की marking भी load होती है, उसमें जोड़ें/हटाएँ (Undo/Clear) और दोबारा सेव।
- **Vastu photos** पर भी edit चलता है (line/arrow/box/point) — फ़ोटो पर stamp वैसा ही रहता है।
- Photo modal में भी **Edit** button।

### 3. 📁 Town / Store wise folders
- Gallery में photos **`Town / Folder`** headers के साथ group होती हैं।
- **Move** button → किसी भी फ़ोटो का folder बदलें (जैसे `Gwalior / Main_Road Store`)।
- **Folders** button → folder-view ↔ flat-view toggle।

### 4. 📦 Bulk download (सभी फ़ोटो एक ZIP)
- Gallery → **“सभी ZIP”** — कोई library/CDN नहीं, अपना lightweight ZIP writer।
- ZIP में असली फ़ोल्डर स्ट्रक्चर:
  ```
  Gwalior/
    Main_Road/
      Gwalior_North_2026-12-06_02-46-43_26p2183_78p1828.jpg
    _photos.csv     ← date, time, GPS, site, direction, size, material
    _README.txt
  ```
- 50–100 photos भी एक टैप में (progress button पर दिखता है)।

### 🐛 इसी के साथ fix
- Vastu records में `app` field missing था → edit/save गलत branch में जाता था। अब ठीक।
- नाम duplicate होने से बचाने के लिए folder-prefix सिर्फ custom folder पर।
- Old photos (bina folder) अपने आप site/date folder में दिखती हैं — data नहीं टूटता।

---

Made for ArtVision · भारत के लिए बनाया गया — पारदर्शी और सरल


---

## 🆕 v13 — Recce Camera (brief/recce को ध्यान में रखकर)

### 1. 🎯 8-direction coverage (सबसे बड़ा बदलाव)
Camera screen के ऊपर पतली पट्टी: **N NE E SE S SW W NW**।
- जिस दिशा का shot हो गया → **हरा ✓**, जो अभी चल रही है → सफ़ेद, बाकी धूसर।
- बायीं ओर live गिनती: **रेसी 3/8**.
- कवर हुई पिल पर tap → उस फ़ोटो का preview खुलता है; खाली पिल पर tap → वह दिशा select।

### 2. 🏷️ Shot type chips (shutter के ऊपर)
**दृश्य · दीवार · सामग्री · समस्या · रेफ़रेंस** — जो chip on है वही tag फ़ोटो के साथ सेव होता है।
- **समस्या** चुनते ही अगली फ़ोटो issue के रूप में flag हो जाती है (लाल ⚑)।
- उसी chip को दोबारा tap → उस shot के लिए **नोट** लिख सकते हैं (फ़ोटो के साथ सेव होगा)।

### 3. ⚑ Issue flag button
नीचे **समस्या** बटन एक tap में flag on/off। Camera पर कुल flags गिनती दिखती है। Flag अपने आप उस फ़ोटो के साथ जाता है, अगली फ़ोटो के लिए अपने आप हट जाता है।

### 4. 📐 Level line + दिशा toast
Viewfinder में हल्की level line (sensor on हो तो tilt के साथ) — सीधी wall/floor shot के लिए।
हर shot के बाद toast: **"उत्तर · दीवार ✓"** — confirmation एक नज़र में।

### 5. 🗂️ Gallery — recce के हिसाब से
- Filters: **सभी · ⚑ समस्याएँ · दृश्य · दीवार · सामग्री · समस्या · रेफ़रेंस** (गिनती के साथ)।
- हर card पर shot-type badge (issue = लाल ⚑)।
- Card info में अब: shot type · दिशा · डिग्री।

### 6. 📊 Coverage हर जगह
- **Session panel:** "कवरेज 3/8" + बाकी दिशाएँ + issue count।
- **Session report (HTML/PDF):** summary में coverage + missing directions + ⚑ count; हर फ़ोटो के नीचे shot type व दिशा।
- **ZIP:** `_README.txt` में `Recce coverage: 3/8 · missing: NE, SE…`; CSV में नए columns `shot_type`, `issue`।

### 7. ⚡ Teezi ke liye
- Settings → **तेज़ शॉट (Quick shot)**: marking editor खुले बिना सीधे सेव (recce में तेज़ चलने के लिए)।
- Top bar में site card: **Shri Ram Nagar · 20×10ft** — हर नाम auto।
- Puraani photos/settings वैसी ही रहेंगी — कोई data loss नहीं (नए fields पुरानी photos में खाली दिखेंगे)।

### 📁 ZIP में (8 files)
`index.html`, `manifest.json`, `sw.js`, `README.md`, `icon.svg`, `icon-192.png`, `icon-512.png`, `logo-primary-white.png`


---

## 🆕 v14 — Recce complete (handover)

### 1. 📁 ZIP में शॉट-प्रकार के फ़ोल्डर
`Gwalior/Shri_Ram_Nagar/` के अंदर अब:
- **दीवार/** · **सामग्री/** · **समस्याएँ/** · **दृश्य/** · **रेफ़रेंस/**
- issue वाली दृश्यफ़ोटो अपने आप **समस्याएँ/** में जाती है।
- चाहें तो Settings → "ZIP में शॉट-प्रकार के फ़ोल्डर" बंद कर flat रख सकते हैं।

### 2. 📊 Folder header पर coverage badge
गैलरी में हर town/store header पर: **कवरेज 3/8** (पूरा होने पर हरा) + **⚑ 2** issues — एक नज़र में पता चल जाता है कौन-सा store अधूरा है।

### 3. 📄 Type-wise smart report
रेसी रिपोर्ट (HTML/PDF) अब shot-type के section में लगती है — **दीवार (2) → सामग्री (2) → समस्याएँ (1) → रेफ़रेंस (1)**। हर फ़ोटो के नीचे shot type + दिशा + डिग्री। Summary में coverage + बाकी दिशाएँ + ⚑ count।

### 4. 🔔 अधूरी रेसी पर बड़ा reminder
"सेशन खत्म" दबाने पर अगर 8 में से कुछ दिशाएँ बाकी हैं, तो एक साफ़ dialog:
- आठों directions का grid (हरे = हो गए, धूसर = बाकी)
- बाकी दिशाओं की list + ज़रूरी शॉट (दीवार/सामग्री) अगर कोई नहीं लिया
- 2 बटन: **शूटिंग जारी रखें** या **रिपोर्ट / PDF देखें** (उसके बाद सेशन खत्म)
- सब पूरा हो तो बिना रोक के सीधे रिपोर्ट।

### 📁 ZIP में (8 files)
`index.html`, `manifest.json`, `sw.js`, `README.md`, `icon.svg`, `icon-192.png`, `icon-512.png`, `logo-primary-white.png`


---

## 🆕 v15 — Final polish (welcome)

- **नई रेसी hint** — recce चुनते ही welcome पर हरा कार्ड: "नई रेसी — 4 चीज़ें भरें, बस" (साइट · साइज़ · मटेरियल · टाउन)।
- **स्मार्ट शुरू बटन** — recce में बटन "रेसी शुरू करें" दिखता है।
- **साइट नाम ज़रूरी** — बिना साइट नाम के रेसी शुरू नहीं होगी (साफ़ संदेश), ताकि किसी भी फ़ोटो का नाम अधूरा न बने।
- बाकी सब v14 जैसा — v13/v14 का कोई फ़ीचर नहीं हटा।

### ✅ Final test tally
| Suite | Result |
|---|---|
| v14 handover suite | 19/19 |
| v14 final E2E (ZIP extracted copy) | 17/17 |
| v13 regression (features intact) | 31/31 |
| v13 ZIP E2E | 14/14 |
| Console/page errors | 0 |

> हर अपडेट के बाद पुराना version दिखे तो tab पूरा बंद कर फिर खोलें (या DevTools → Service Workers → Unregister)।
