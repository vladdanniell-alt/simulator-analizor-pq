# Simulator de analizor pentru calitatea energiei (PQA-3 Trainer)

Simulator interactiv, în limba română, al unui analizor portabil trifazat de calitate a energiei electrice, cu funcțiile unui aparat clasa A (IEC 61000-4-30). Este gândit pentru învățare: poți exersa montajul, navigarea prin meniuri și interpretarea măsurătorilor fără un aparat real.

**Deschide simulatorul:** https://vladdanniell-alt.github.io/simulator-analizor-pq/

## Ce poți face

- **Montajul pe tablou.** Pe bancul de lucru prinzi clemele de tensiune (U1, U2, U3, N, împământare) pe bornele L1, L2, L3, N, PE și cleștii de curent (A1–A3, AN) pe cabluri. Cleștii se pot întoarce sau monta pe altă fază, iar greșelile se văd în toate măsurătorile.
- **Analizorul portabil.** Ecran color cu antetul tensiunilor pe faze, taste F1–F5 cu funcții dependente de ecran, săgeți și OK, taste OSCILOSCOP, MENIU, MONITOR, CONFIG, MEMORIE, SALVEAZĂ ECRAN, ÎNAPOI, HOLD, pornire și lumină ecran. Funcționează și din tastatură (săgeți, Enter, Esc, 1–5, M, H).
- **15 ecrane:** osciloscop cu cursor, tensiune / curent / frecvență, fazori, armonici (cu limitele EN 50160 și factorul K), putere (P, Q, S, D, PF, cos φ, putere armonică, paralelipipedul puterilor), energie, dezechilibru (componente simetrice), goluri și supratensiuni (cu tabelul EN 50160), flicker (Pst, Plt), înregistrare în timp, monitor de calitate, raport EN 50160 pe o săptămână simulată, verificarea conexiunii, memorie și configurare.
- **8 scenarii:** sarcină liniară de referință, convertizoare de frecvență în 6 pulsuri, rezonanță cu bateria de condensatoare, pornire de motor asincron, sarcini monofazate dezechilibrate, factor de putere scăzut, flicker de la sudură și un analizor montat greșit.
- **10 lecții ghidate,** cu întrebări verificate automat: montajul, depanarea unei conexiuni greșite, armonicile VFD, puterile P/Q/S/D, compensarea puterii reactive, rezonanța, golurile de tensiune, dezechilibrul și curentul din neutru, flickerul și raportul EN 50160.

## Cum funcționează modelul

Formele de undă sunt sintetizate din armonici (fazori pe fiecare ordin și fază). Puterile se calculează armonică cu armonică: P = Σ Uh·Ih·cos φh, Q = Σ Uh·Ih·sin φh (Budeanu), S = U·I cu valori RMS adevărate și D = √(S² − P² − Q²). Dezechilibrul folosește componentele simetrice ale fundamentalei. Evenimentele, flickerul și săptămâna de înregistrare pentru EN 50160 sunt modelate. Valorile sunt realiste, dar nu provin din măsurători reale.

## Rulare locală

Este un singur fișier, `index.html`, fără dependențe de instalat. Îl deschizi direct în browser. Fonturile se încarcă de la Google Fonts dacă există conexiune la internet.

## Notă

Proiect original, inspirat de funcțiile analizoarelor portabile clasa A (de exemplu seria Fluke 43x), creat în scop didactic. Nu este afiliat niciunui producător și nu folosește numele, sigla sau designul acestora.
