# Chaudhary Car Rental

Premium car rental website for Ajmer — 4 cars only.

## Fleet (starting prices, final quote on confirmation call)

- Mahindra Thar — ₹2,499/day
- Hyundai Verna — ₹1,799/day
- Hyundai i20 — ₹1,299/day
- Maruti Swift — ₹1,099/day

## Booking

- Pickup city: Ajmer only
- Pickup Date + Time + Duration: 6 Hours / 12 Hours / 1–5 Days (max)
- Return date/time is auto-calculated and shown as "Return · Auto"
- 6h / 12h billed as 1 day
- Discount: 3 days 5% OFF, 5 days 10% OFF (auto in fare)
- Check Fare shows an inline fare breakdown in the hero bar

## Run it

Open `index.html` in any browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Files

- `index.html` — page structure
- `styles.css` — all styling (sage green + off-white palette)
- `app.js` — carousel, fare calculator, booking, reviews, FAQ

Note: this is the static public copy. Enquiries made here are shown only on the page and are not saved to a server; live availability comes from the main booking site.
