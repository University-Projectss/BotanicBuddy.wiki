### Diagrama de activitate 

❓️Diagrama de activitate este utilizată în cadrul modelării proceselor și fluxurilor de activități într-un sistem software. 

💡 Diagrama ilustrata in imaginea de mai jos pune in evidenta fluxul de oferire de recompense in funcție de acțiunile de îngrijire a plantelor. 

 1. Sistemul 'Update Plant': cuprinde acțiunile de înregistrare și gestionare a activității efectuate în scopul îngrijirii plantei (udarea plantei sau schimbarea solului); in plus, acesta tratează si cazul în care utilizatorul dorește arhivarea plantei 
 
2. Sistemul 'Update Care History': înregistrează în sistem noua acțiune de îngrijire a plantei pentru a tine evidenta activității utilizatorului 

3. Sistemul 'Manage User Rewards': implementează întreaga logica de oferire de recompense, menținând evidenta tuturor interacțiunilor utilizatorului cu plantele sale; in momentul în care este găsită o noua recompensa disponibila pe baza activităților specifice înregistrate, aceasta este alocata imediat utilizatorului

In cadrul compunerii diagramei se observa: 
- activități: Create and saved new care historia registration with specific action tape 
- elemente de decizie: <<decisionInput>> Plant is found 
- preconditii: <<localPrecondition>> ActionType is valid

![image](https://github.com/user-attachments/assets/4cd753e9-64d4-4f8c-a7ce-8b78c903e0a9)


💡 Această **diagramă de activitate** surprinde secvența de evenimente și interacțiuni din cadrul unei sesiuni de conversatie cu **ChatBot-ul**. Aceasta cuprinde urmatorii pasi:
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

![ClassDiagram (2)](https://github.com/user-attachments/assets/83a7cd12-a60f-4f4c-9b92-2e3da3a19b42)


