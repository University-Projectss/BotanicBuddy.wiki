❓ `Diagrama de clase` ilustrează relațiile și interacțiunile dintre clasele unui sistem

💡 `Diagrama de clase` ilustrată mai jos descrie soluția generală a proiectului de ingrijirea plantelor. Aceasta are următoarele relații importante între clase:
- `User` este clasa centrală, conectată la alte clase precum `Plant`, `Post` și `WeatherAlert`
- `Plant` are relații cu `CareHistory` și `WaterReminder` pentru a urmări îngrijirea
- `WeatherForecast` folosește locația pentru a oferi prognoze și ajustează recomandările pentru plantele din exterior
- `ChatBot` este folosit pentru întrebări legate de îngrijirea plantelor
- Recompensele și insignele sunt gestionate prin clasa `UserReward`

#### Fluxul principal al aplicației
1. Utilizatorul își creează un cont (`Account`).
2. Adaugă plante noi în profilul său (`Plant`) folosind poze încărcate în Firebase.
3. Aplicația detectează automat detalii despre plante (folosind `Pl@ntAPI` și `GPT`).
4. Utilizatorii pot vedea istoricul îngrijirii plantei (`CareHistory`) și pot primi notificari (`WaterReminder`).
5. Recomandările sunt ajustate pe baza datelor meteo locale (`WeatherForecast`).
6. Utilizatorii pot crea postări (`Post`) și interacționa cu alți utilizatori.
7. Utilizatorii primesc insigne pentru activități realizate (`UserReward`).


![ClassDiagram](https://github.com/user-attachments/assets/d1622698-4e0e-47af-9c4b-acee3cb911a0)
