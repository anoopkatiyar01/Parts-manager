# Shakti Traders – Parts Manager

Ek hi HTML file wala dukaan app: **billing, stock aur warranty tracker** — tyres, fibre parts aur batteries ke liye.
Internet ke bina bhi chalta hai (PWA). Saara data phone ke browser me (localStorage) rehta hai.

**Build:** v5.4.61 · 25 Dec 2026

---

## Files

| File | Kaam |
|---|---|
| `index.html` | Poora app — UI, billing, warranty, settings, cloud sync (ek hi file) |
| `manifest.json` | PWA details (naam, icon, theme colour) |
| `sw.js` | Service worker — offline cache |
| `icon-192.png`, `icon-512.png` | App icons |

---

## Chalane ka tarika

**Local test:** `index.html` ko browser me khol lo. Bas.

**Phone par install (recommended):**
1. Repo ko GitHub Pages par publish karo (Settings → Pages → branch `main`, folder `/root`).
2. Phone Chrome me `https://<username>.github.io/Parts-manager/` kholo.
3. Chrome menu → **Add to Home screen**. Ab app ki tarah khulega, offline bhi chalega.

> Service worker sirf `https://` (ya `localhost`) par register hota hai. File se kholne par bhi app chalega, par offline cache nahi banega.

---

## Kya-kya kar sakta hai

### 1. Stock managers (teen alag apps)
- **Tyre Rate Manager** — company, size, pattern, rate (retail/wholesale), stock
- **Fibre Parts Manager** — vehicle, model, MRP, rate, stock
- **Battery Manager** — brand, model, capacity, warranty, rate, stock
- Har app me apna bulk price update, CSV export aur backup hai.

### 2. Bill banana
- Parts search karke bill me daalo, qty/rate badlo, retail/wholesale price list switch karo.
- Discount, GST (5/12/18/28%), round-off.
- **Amount in words** — paise ke saath ("One Hundred Rupees and Fifty Paise").
- Bill save karte hi stock ghat jaata hai (setting se band kar sakte ho).
- **Battery/tyre** ka serial daalna zaroori hai — usse warranty record apne aap ban jaata hai.
- Bill print (A4 ya 58mm thermal), WhatsApp/system share, edit, delete (trash me 30 din).

### 3. Serial & Warranty tracker
- Battery/tyre ke serial, customer, sale date, warranty months.
- Expiry date apne aap: sale date + months − 1 din (month-end clamp ke saath: 31 Jan + 1m = 27 Feb expiry).
- Status: Active / Expiring ≤ 30 days / Expired; search, CSV export.
- Claim/Replace — replacement serial original warranty se juda rehta hai.
- Har record apne **bill se link** hai (bill delete hone par warranty record bhi trash me jaata hai, restore se wapas).
- **Expiry reminder** — home par banner, aur chaho to browser notification (din me ek baar).

### 4. Sales & stock report
- Mahine/type/sort filter, search, bill open/edit/share/delete.
- Aaj ki sale, is mahine ki sale, total.
- Low stock list + reorder print, threshold setting.

### 5. Settings
- Firm details, bill prefix/next number, GST default, print layout (A4 ke 6 template, 58mm ke 3 thermal template, live preview), stock deduct on/off, strict stock, round-off, low stock threshold.
- App lock (PIN), backup/restore, users & roles.

---

## Backup aur restore

- **Settings → Backup & Restore → Full backup**: ek `.json` file — firm, settings, bills, warranties, teeno stock DB, trash. Sab kuch.
- **Restore**: wahi file chuno — data wapas aa jaata hai.
- Home par 7 din se purani backup ka reminder aata hai.
- **CSV export**: bills aur warranty records alag-alag.

> Data sirf isi browser me hai. Browser data clear karne se sab chala jaayega — backup zaroor lo.

---

## Cloud sync (optional)

Settings → **Cloud sync** me Supabase project URL, publishable key, email/password se login.
- Login ke baad data `shop_data` table me sync hota hai (bills, warranties, stock, settings, firm, trash).
- `shop_roles` table me har email ka role: `admin`, `staffstock`, `staff`, `view`.
- **Roles sirf UI par asar dalte hain.** Asli suraksha ke liye Supabase me `shop_roles` aur `shop_data` par **Row Level Security (RLS)** on honi chahiye — warna publishable key se koi bhi data padh/ likh sakta hai. Ye Supabase dashboard me check kar lena.

---

## Version history

| Build | Kya badla |
|---|---|
| v5.4.61 | Warranty month-end fix; bill `day` = bill date; stock deduct edit/delete/restore me sahi; duplicate bill no block; thermal `@page` fix; bill date picker + invalid date block; amount in words me paise; warranty↔bill ID link; warranty expiry reminder + browser notification; trash cloud sync me; dead code aur purane migration hataye; footer text update; sw cache v2 |

---

## Developer notes

- Sab kuch `index.html` me hai — koi build step nahi. `node --check` se script syntax verify kar sakte hain.
- Data keys (localStorage): `pm.firm`, `pm.bills`, `pm.warranties`, `pm.settings`, `pm.trash`, `pm.cloud`, `pm.dirty`, `pm.syncMeta`, `pm.role`, `pm.lock`, plus `tyreRates.v1`, `fibreParts.v1`, `batteries.v1`.
- Koi migration nahi hai — naya code seedha sahi format me data likhta hai.
- Naya version publish karte waqt `sw.js` me `CACHE` ka naam badhā dena (abhi `parts-manager-v2`), taaki purana cache clear ho.
