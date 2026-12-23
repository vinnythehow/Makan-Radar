<p align="center">
  <img src="icons/icon-192.png" width="96" alt="Makan Radar icon">
</p>

<h1 align="center">Makan Radar</h1>

<p align="center">
  <b>Can't decide what to makan? Spin lah!</b><br>
  A free food picker app for your phone that chooses from your own list of favourite dishes and places.
</p>

<p align="center">
  <a href="https://vinnythehow.github.io/Makan-Radar/"><b>📲 Install the app</b></a> ·
  <a href="https://buymeacoffee.com/vinnythehow">☕ Belanja me a kopi</a>
</p>

---

## What it does

Stop the endless *"eat what ah?" … "anything lor"* loop. Add the food spots you love, tell the radar what you're craving, and spin. It picks one for you.

- 🎯 **Spin the radar** for a random pick from your own list
- 🌶️ **Filter by craving**: keyword, cuisine (Chinese, Malay, Indian, Western…), area, budget from $ to $$$$$ Big Spender!!, and favourites
- 👫 **Group vote**: pass the phone around, everyone ticks what they're OK with, and the radar spins only on what the group agrees on
- 🔗 **Share your list as a link**: friends tap it to add your spots, tagged like `from-jason`
- ❓ **Help page built in**, plus a one-time *What's new* pop-up after each update
- 🔁 **Skips places you ate at recently**, from 1 to 30 days
- ⭐ **Favourites** get a better chance of being picked
- 🍜 **Die die must try**: note the one dish you must order at each place
- 📍 **Address, postal code and Google Maps directions**
- 🕒 **Opening hours** for each spot
- 📥 **Import and export** your list as CSV or JSON, or share it on WhatsApp or Telegram
- 📴 **Works offline** once installed
- 🔒 **Private**: your list is saved only on your phone. No login, no ads

## Screenshots

<p align="center">
  <img src="screens/1-pick.jpg" width="200" alt="Spin result with the die die must try dish">
  <img src="screens/3-group-vote.jpg" width="200" alt="Group vote">
  <img src="screens/5-share-link.jpg" width="200" alt="Share as link">
</p>
<p align="center">
  <img src="screens/2-craving.jpg" width="200" alt="Craving filters">
  <img src="screens/4-vote-results.jpg" width="200" alt="Group vote results">
  <img src="screens/6-help.jpg" width="200" alt="Help page in the app">
</p>

<p align="center"><i>Screenshots use sample spots.</i></p>

## Install it

Open **[vinnythehow.github.io/Makan-Radar](https://vinnythehow.github.io/Makan-Radar/)** on your phone, or scan this:

<p align="center">
  <img src="icons/qr.png" width="200" alt="QR code to install Makan Radar">
</p>

| Phone | Steps |
|---|---|
| **Android** (Chrome) | Tap the yellow **Install** button, or ⋮ menu → **Install app** |
| **iPhone** (Safari) | Tap **Share** → **Add to Home Screen** |

> Opened the link inside WhatsApp, Instagram or Telegram? Open it in Chrome or Safari first. In-app browsers can't install apps.

The website is a guide and install page. The app itself opens from your home screen once it's installed.

## Import format

CSV columns, in this order if there's no header row:

```
dish, place, area, cuisine, price, tags, notes, favourite, address1, address2, postal, hours, musttry
```

Only `dish` and `place` are required. Importing only adds spots: duplicates (same dish at the same place) are skipped, your existing spots are never changed, someone else's "last eaten" dates are not copied, and an import can be undone in one tap. Price can be `$` to `$$$$$` (S$100+, Big Spender!!) or a typical spend in SGD. Separate tags with semicolons.

```csv
dish,place,area,cuisine,price,tags,notes,favourite,address1,address2,postal,hours,musttry
Laksa,328 Katong Laksa,Katong,Peranakan,$,spicy,,yes,51 East Coast Road,,428770,Daily 9:30am-9:30pm,Laksa with cockles
```

## Your data

Everything is stored in your phone's browser storage. Your list is never uploaded and there is no account. The app sends anonymous usage counts (visits, installs, first opens) to [GoatCounter](https://www.goatcounter.com), with no cookies and no personal info. **Share links** carry the spots after the `#` in the link, which browsers never send to any server. Uninstalling the app or clearing browser data deletes your list, so use **Export** now and then to keep a backup. To move to a new phone, export on the old one and import on the new one.

## How it's built

A Progressive Web App (PWA): plain HTML, CSS and JavaScript, with no frameworks and no build step. It's hosted for free on GitHub Pages.

| File | What it is |
|---|---|
| `index.html` | Guide and install page (the website) |
| `app.html` | The actual app, which opens only when installed |
| `manifest.webmanifest` | App name, icons and colours used when installing |
| `sw.js` | Service worker that makes the app work offline |
| `xmas.js` | Christmas look. Turns itself on from 15 December and off from 2 January |
| `icons/` | App icons and the QR code |
| `screens/` | Screenshots used on the guide page and in this README |

**Releasing an update:** upload the changed files, then bump `VERSION` in `sw.js` (for example `mr-v9` to `mr-v10`) so installed phones pick up the new version. To show a *What's new* pop-up, raise `APP_V` in `app.html` and add the new items to `NEWS`. To test the app in a normal browser, open `app.html#preview`.

## Support

Makan Radar is free. If it settled your makan dilemma, you can [belanja me a kopi ☕](https://buymeacoffee.com/vinnythehow). No pressure one!

More of my 3D designs and projects: [vwx.sg](https://vwx.sg) · MakerWorld [@VinnytheHow](https://makerworld.com/en/@VinnytheHow)

## Disclaimer

Makan Radar is a free hobby project made by VinnytheHow in Singapore. It is provided **"as is" and "as available"**, without any warranty of any kind, express or implied. That includes no warranty that it will work without errors, interruptions or bugs, or that it fits any particular purpose.

**Use at your own risk.** By installing or using Makan Radar, you agree that you do so at your own risk. To the fullest extent allowed by law, VinnytheHow is not responsible for any loss or damage of any kind that comes from using, or not being able to use, the app. This includes damage to your phone or other devices, loss of data, or any other direct or indirect loss.

**Your data.** Your food list is saved only in your phone's browser storage. It is not backed up anywhere. Uninstalling the app, clearing your browser data, or a phone or browser update could delete your list permanently. You are responsible for keeping your own backups using the Export feature.

**Food spot information.** Everything in your list, such as addresses, opening hours, prices and dishes, is entered by you or imported from others. It may be wrong or out of date. Always check with the food outlet before you go. The 8 sample spots are examples only and may not be current. Makan Radar is not linked to, sponsored by or endorsed by any restaurant, hawker stall or food centre.

**Food and health.** Makan Radar only suggests where to eat. It does not give any information about allergens, ingredients, halal status, hygiene or food safety. Please check these with the food outlet yourself.

**Third-party services.** The app links to services run by other companies, including Google Maps for directions, Buy Me a Coffee for tips, and GoatCounter for anonymous usage counts. VinnytheHow does not control these services and is not responsible for them. Their own terms and privacy policies apply.

**Changes.** The app, and this disclaimer, may be updated, changed or taken offline at any time without notice.

© 2026 VinnytheHow. All rights reserved.

---

<p align="center">© 2026 VinnytheHow · Made in Singapore 🇸🇬</p>
