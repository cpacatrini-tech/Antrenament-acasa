# Antrenament acasă: cățărare și ski

Aplicație web pentru antrenamentul făcut acasă, pentru două sporturi: cățărare (bouldering și escaladă) și ski. Se instalează pe telefon ca o aplicație și merge fără internet.

## Ce conține

- **Sesiuni generate** după nivel, echipament și durată. Fiecare exercițiu are o animație, pașii de execuție și varianta potrivită nivelului tău.
- **Planuri pe săptămâni:**
  - Cățărare, 4 săptămâni: sală vinerea, cardio sau sală la alegere, sesiune lungă sâmbăta.
  - Ski, 6 săptămâni înainte de sezon.
  - Zilele de odihnă pot deveni mobilitate sau cardio ușor.
  - După o zi de sală, sesiunea de acasă se face automat fără exerciții de degete.
- **Test de nivel** cu nivel recomandat, puncte slabe și forte și comparație cu testul anterior.
- **Cardio acasă** pe intervale, fără sărituri (potrivit pentru bloc) sau cu sărituri.
- **Rutine scurte** pentru înainte și după sală sau pârtie, plus o sesiune de mobilitate.
- **Sfaturi de antrenor**, cu greșeli frecvente, exerciții de încercat și clipuri YouTube.
- **Cronometru** cu semnale sonore și vibrații. Ecranul rămâne aprins cât merge.
- **Progres:** istoric, rezultate notate și recorduri, plus copie de siguranță (export și import).

## Fișiere

Toate stau în rădăcina repository-ului, fără foldere:

| Fișier | Rol |
|---|---|
| `index.html` | Aplicația (stilurile, datele și animațiile sunt incluse în fișier) |
| `manifest.webmanifest` | Nume, culori și iconițe pentru instalarea pe telefon |
| `sw.js` | Service worker: salvează aplicația pentru folosire offline |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | Iconițe |
| `.nojekyll` | Spune GitHub Pages să servească fișierele exact așa cum sunt |
| `README.md` | Acest fișier |

## Publicare pe GitHub Pages

1. Pe github.com apasă **New repository**. Dă-i un nume, de exemplu `antrenament-acasa`, și alege vizibilitatea **Public**.
2. Dezarhivează fișierul zip pe telefon sau pe calculator.
3. În repository apasă **Add file → Upload files** și selectează toate fișierele, inclusiv `.nojekyll`. Apasă **Commit changes**.
4. Mergi la **Settings → Pages**:
   - La *Source* alege **Deploy from a branch**.
   - La *Branch* alege **main** și folderul **/ (root)**.
   - Apasă **Save**.
5. După 1–2 minute aplicația e la `https://NUME-UTILIZATOR.github.io/antrenament-acasa/`.

Numele `.nojekyll` începe cu punct, așa că pe unele dispozitive fișierul e ascuns. Dacă nu reușești să-l încarci, aplicația merge și fără el. Îl poți crea direct pe GitHub: **Add file → Create new file**, numele `.nojekyll`, conținut gol.

## Instalare pe telefon

- **Android (Chrome):** deschide link-ul, apoi butonul **Instalează** din aplicație sau meniul ⋮ → **Instalează aplicația**.
- **iPhone (Safari):** deschide link-ul, apoi **Partajează → Adaugă pe ecranul principal**.

Aplicația trebuie deschisă o dată cu internet. După aceea pornește și offline. Clipurile YouTube din Sfaturi au nevoie de internet.

## Actualizări

Când înlocuiești fișierele pe GitHub, telefonul primește versiunea nouă la următoarea deschidere cu internet. Dacă vezi încă varianta veche, închide aplicația complet și deschide-o din nou.

## Note

- Datele (istoric, plan, teste, rezultate) se păstrează doar pe telefonul pe care le-ai creat. Pentru mutarea pe alt telefon folosește **Istoric → Copie de siguranță → Exportă**, apoi **Importă** pe telefonul nou.
- Semnale sonore:
  - două note urcătoare la începutul seriei;
  - două note coborâtoare la pauză;
  - tic-uri în ultimele 3 secunde;
  - o melodie scurtă la final.

  Telefonul vibrează la fiecare schimbare, așa că știi unde ești și cu sunetul oprit.
- Aplicația nu înlocuiește sfatul unui medic sau kinetoterapeut. Oprește un exercițiu dacă simți durere ascuțită.

Versiunea 2.0
