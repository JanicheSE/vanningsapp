# 📌 Slik oppdaterer jeg vanningsappen

**Hva den er:** Sjekkliste for pappa som vanner hagen mens vi er bort (10.–18. juli).
Live vær for Slependen, bilde av hver plante, avkryssing som huskes, poeng/konfetti.

---

## ✅ Dette skjer av seg selv
- **Været** – oppdaterer seg automatisk (Slependen, Bærum)
- **Avkryssing + poeng** – lagres på pappas egen mobil

## 🛠️ Alt annet – bare be Claude Code
Åpne **Claude Code** og skriv på vanlig norsk. Ingen koding.

**Eksempler:**
- «Legg til en ny plante i vanningsappen: [navn + hvor den står]»
- «Endre teksten på [plante]»
- «Flytt vannedagene» / «Endre datoene»
- «Bytt bildet på [plante]»

## 🔁 Flyten
```
Jeg sier hva jeg vil endre
        ↓
Claude redigerer + pusher til GitHub
        ↓
Netlify publiserer automatisk (~30 sek)
        ↓
Live for pappa – samme lenke, samme ikon
```

---

## 🧰 Fakta (til Claude om nødvendig)
- **Kode:** `C:\Users\aeg81\Documents\GitHub\vanningsapp\index.html` (én fil, bilder ligger innbakt)
- **Byggeskript (bilder → app):** kjøres av Claude ved behov
- **Originalbilder:** `C:\Ny PC Div på c\Cowork\Privat\Vanningsapp\`
- **GitHub:** `JanicheSE/vanningsapp` (gren `main`)
- **Netlify:** auto-deploy ved push
- **Værsted:** Slependen 59.88704°N, 10.49289°Ø (Bærum)
- **Vannerytme:** annenhver dag fra fre 10. juli; inne-planter én gang (14. juli); justeres etter vær
