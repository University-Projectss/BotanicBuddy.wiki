❓ Diagrama de implementare surprinde cum sunt implementate și distribuite componentele software în infrastructura fizică

💡 Diagramă de implementare ilustrată mai jos prezinta distribuția componentelor sistemului:

#### 1. Dispozitivul utilizatorului:

- Nod: `User Device` cu artefactul `Web Browser`
- Comunică prin HTTP/HTTPS (port 3000) cu frontend-ul

#### 2. Frontend (UI):

- Nod: `Application UI (FE)` pe localhost:3000.
- Artefact: `PlantDetails.tsx`.
- Trimite cereri către backend prin HTTP/HTTPS (port 8080).

#### 3. Backend (Server de aplicații):

- Nod: `Application Server (BE)` pe localhost:8080.
- Artefacte: Clase Java pentru datele plantelor și istoric (`Plant.java`, `PlantDetailsDTO.java`).
- Comunică cu baza de date PostgreSQL pe portul 5432/5433.

#### 4. Baza de date (Docker):

- Nod: `Docker Container` conținând baza de date PostgreSQL.
- Artefacte: Tabelele `Plant table` și `PlantHistory Table`.

`Fluxul de date`: Browser → Frontend → Backend → Bază de date (și invers).

![Blank diagram](https://github.com/user-attachments/assets/f79e3be3-89d8-4820-ae49-d89493da5828)
