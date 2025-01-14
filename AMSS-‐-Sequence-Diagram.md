❓ Diagrama de secventa surprinde modul în care obiectele sau componentele unui sistem interacționează între ele într-o anumită ordine temporală

💡 Diagrama de secventa ilustrată mai jos prezinta in mod detaliat procesul de adăugare a unei plante noi în aplicație:

#### 1. Utilizatorul:
- Selectează opțiunea de a adăuga o plantă și încarcă o poză
- Dacă poza nu este în formatul corect, apare un mesaj de eroare

#### 2. Frontend:
- Trimite poza către Backend pentru procesare

#### 3. Backend:
- Stochează poza în Firebase
- Dacă salvarea în Firebase eșuează, returnează un mesaj de eroare
- Trimite poza stocată către API Plant pentru identificare

#### 4. API Plant:
- Identifică planta din poză
- Returnează un mesaj de eroare dacă identificarea eșuează
- Solicită informații despre îngrijirea plantei și returnează detaliile către backend

#### 5. Backend:
- Salvează detaliile plantei și informațiile de îngrijire în baza de date
- Dacă salvarea eșuează, returnează un mesaj de eroare

#### 6. Frontend:
- Afișează utilizatorului detaliile despre plantă și informațiile de îngrijire.

Diagrama include și scenarii alternative (erori la stocare, identificare sau salvare), oferind o imagine completă a procesului și gestionării posibilelor eșecuri.

![Sequence diagram](https://github.com/user-attachments/assets/999a5caf-37a7-46f7-914b-3ba25367d21b)
