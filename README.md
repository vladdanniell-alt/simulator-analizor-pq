# Simulator de analizor pentru calitatea energiei (PQA-3 Trainer)

Simulator interactiv, în limba română, al unui analizor portabil trifazat de calitate a energiei electrice, cu funcțiile unui aparat clasa A (IEC 61000-4-30). Este gândit pentru învățare: poți exersa montajul, navigarea prin meniuri și interpretarea măsurătorilor fără un aparat real.

**Deschide simulatorul:** https://vladdanniell-alt.github.io/simulator-analizor-pq/

## Ce poți face

Versiunea 3 urmează pas cu pas fluxul de lucru dintr-un manual de analizor portabil clasa A: aceleași ecrane, aceleași taste, aceleași secvențe.

- **Aparatul ca în realitate.** Mufe sus (4 intrări de curent BNC și 5 de tensiune, care se aprind când sunt conectate), ecran alb cu antet, casetele fazelor, bara de stare (dată, Vnom, frecvență, configurație, limite) și bara albastră cu funcțiile tastelor F1–F5. Taste: SCOPE, MENU, LOGGER, MONITOR, SETUP, MEMORY, SAVE SCREEN, săgeți, ENTER, pornire și luminozitate. Etichetele de pe ecran sunt în engleză, ca pe aparat.
- **Navigarea din manual.** Ecran de pornire cu setările active și F1 WIRING (schema de conectare), MENU pe două coloane, Meter / Trend / Events în fiecare mod, HOLD/RUN, START cu NOW sau TIMED, „U” cât timp se stabilizează măsurarea, cursor și zoom doar în HOLD, ENTER din tabelul de evenimente deschide tendința cu cursorul pe eveniment.
- **Moduri:** Scope (formă de undă și fazori), Volts/Amps/Hertz, Dips & Swells, Harmonics (VOLT/AMP/WATT, limite EN 50160, factor K), Power & Energy (metoda Unified cu kVA Harm și kVA Unb, energii), Energy Loss Calculator (AUTO sau cablu introdus manual), Unbalance, Inrush, Flicker, Monitor (barele EN 50160 pe o săptămână simulată), Logger și Memory (salvare, reafișare, capturi de ecran).
- **SETUP:** asistent de configurare (configurație, frecvență, Vnom, limite, clești, scara tensiunii), setări utilizator, preferințe pe funcții, limite, ora, culorile fazelor (EU/US/UK) și versiune.
- **Bancul de montaj:** tablou trifazat 3F+N+PE sau circuit monofazat, verificările de siguranță dinainte de montaj, ordinea de montaj din manual (cleștii A, B, C, N, apoi împământare, N, A, B, C), clești întorși sau neînchiși complet și acțiuni în instalație (pornire motor, întrerupere scurtă, supratensiune, bobine de linie, baterie de compensare, reechilibrare, oprirea sudurii).
- **8 scenarii:** referință, convertizoare de frecvență în 6 pulsuri, rezonanță cu bateria de condensatoare, pornire de motor, dezechilibru, factor de putere scăzut, flicker de la sudură și un montaj greșit de depanat.
- **13 lecții ghidate:** montajul în ordinea din manual, SETUP WIZARD, depanarea unui montaj greșit, V/A/Hz cu HOLD și cursor, armonicile convertizoarelor, puterile P/Q/S/D, compensarea, rezonanța, goluri și curent de pornire (Inrush), dezechilibru, Monitor și SAVE SCREEN, Energy Loss și Logger cu Memory. Progresul se păstrează în browser.

Tastatura calculatorului: săgeți, Enter = ENTER, Esc = MENU, 1–5 = F1–F5, S = SCOPE, P = SETUP.

## Cum funcționează modelul

Formele de undă sunt sintetizate din armonici (fazori pe fiecare ordin și fază). Puterile se calculează armonică cu armonică: P = Σ Uh·Ih·cos φh, Q = Σ Uh·Ih·sin φh (Budeanu), S = U·I cu valori RMS adevărate și D = √(S² − P² − Q²). Dezechilibrul folosește componentele simetrice ale fundamentalei. Evenimentele, flickerul și săptămâna de înregistrare pentru EN 50160 sunt modelate. Valorile sunt realiste, dar nu provin din măsurători reale.

## Rulare locală

Este un singur fișier, `index.html`, fără dependențe de instalat. Îl deschizi direct în browser. Fonturile se încarcă de la Google Fonts dacă există conexiune la internet.

## Notă

Proiect original, inspirat de funcțiile analizoarelor portabile clasa A (de exemplu seria Fluke 43x), creat în scop didactic. Nu este afiliat niciunui producător și nu folosește numele, sigla sau designul acestora.
