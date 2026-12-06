# Cățărat acasă

Aplicație web pentru antrenamentul de cățărat făcut acasă: generator de sesiuni pe nivel, echipament și durată, cronometru cu semnale sonore și vibrații, bibliotecă de exerciții, sfaturi de tehnică și istoric. Se instalează pe telefon ca aplicație și merge fără internet.

## Fișiere

Toate stau în rădăcina repository-ului, fără foldere:

| Fișier | Rol |
|---|---|
| `index.html` | Aplicația (stilurile sunt incluse în fișier) |
| `manifest.webmanifest` | Nume, culori și iconițe pentru instalarea pe telefon |
| `sw.js` | Service worker: salvează aplicația pentru folosire offline |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | Iconițe |
| `.nojekyll` | Spune GitHub Pages să servească fișierele exact așa cum sunt |

## Publicare pe GitHub Pages

1. Pe github.com: **New repository**, de exemplu `catarat-acasa`, vizibilitate **Public**.
2. **Add file → Upload files** și selectează toate fișierele de mai sus (inclusiv `.nojekyll`). Apasă **Commit changes**.
3. **Settings → Pages**. La *Source* alege **Deploy from a branch**, la *Branch* alege **main** și folderul **/ (root)**, apoi **Save**.
4. După 1–2 minute aplicația e la `https://NUME-UTILIZATOR.github.io/catarat-acasa/`.

`.nojekyll` începe cu punct, deci pe unele calculatoare e ascuns. Dacă nu reușești să-l încarci, aplicația merge și fără el. Îl poți crea direct pe GitHub: **Add file → Create new file**, numele `.nojekyll`, conținut gol.

## Instalare pe telefon

- **Android (Chrome):** deschide link-ul, apoi butonul **Instalează** din aplicație sau meniul ⋮ → **Instalează aplicația**.
- **iPhone (Safari):** deschide link-ul, apoi **Partajează → Adaugă pe ecranul principal**.

Aplicația trebuie deschisă o dată cu internet. După aceea pornește și offline.

## Actualizări

Când înlocuiești `index.html` pe GitHub, telefonul primește versiunea nouă la următoarea deschidere cu internet. Dacă vezi încă varianta veche, închide aplicația complet și deschide-o din nou.

## Note

- Istoricul și setările se păstrează doar pe dispozitivul pe care le-ai creat (localStorage).
- Semnale sonore: două note urcătoare la începutul seriei, două coborâtoare la pauză, tic-uri în ultimele 3 secunde și o melodie scurtă la finalul exercițiului. Telefonul vibrează la fiecare schimbare, ca să știi unde ești și cu sunetul oprit.
- Cât rulează cronometrul, ecranul rămâne aprins (pe browserele care permit asta).
