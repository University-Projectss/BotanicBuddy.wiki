Diagrama de activitate 

![image](https://github.com/user-attachments/assets/4cd753e9-64d4-4f8c-a7ce-8b78c903e0a9)

![ClassDiagram (2)](https://github.com/user-attachments/assets/83a7cd12-a60f-4f4c-9b92-2e3da3a19b42)

Această **diagramă de activitate** surprinde secvența de evenimente și interacțiuni din cadrul unei sesiuni de conversatie cu **ChatBot-ul**. Aceasta cuprinde urmatorii pasi:
1. Începerea sesiunii de chat:
Procesul începe cu stabilirea conexiunii WebSocket de către frontend. După ce conexiunea este realizată cu succes, backend-ul deschide și el conexiunea WebSocket.
2. Trimiterea mesajului:
- Utilizatorul scrie un mesaj și apasă butonul Trimite.
- Mesajul este trimis de la frontend la backend prin intermediul WebSocket.
3. Backend primește mesajul:
- Backend-ul primește mesajul.
- Apoi, backend-ul construiește o cerere pentru API-ul OpenAI și o trimite.
4. Realizarea cererii către OpenAI API:

- Backend-ul face cererea către OpenAI API și procesează răspunsul primit.
5. Trimiterea răspunsului către frontend:

- După ce backend-ul primește răspunsul de la OpenAI, acesta trimite răspunsul procesat și formatat înapoi către frontend.
6. Vizualizarea răspunsului:

- Frontend-ul primește mesajul și actualizează UI-ul pentru a afișa răspunsul utilizatorului.
7. Trimiterea unui alt mesaj:

- Procesul se repetă, permițând utilizatorului să continue să pună întrebări.
8. Închiderea sesiunii:

- Utilizatorul poate încheia sesiunea, iar conexiunea WebSocket este închisă.

