❓ `Diagrama de componente` descrie structura si interactiunea componentelor software ale unui sistem, aratand modul in care acestea comunica intre ele; diagrama este folosita pentru a expune modul de organizare a modulelor, claselor etc.

💡 **Diagrama de componente **ilustrată mai jos descrie sistemul automat de trimitere de notificari pentru udarea plantelor. In fiecare zi la ora 12:00 porneste automat rularea unui job care verifică ce plante trebuie udate in ziua respectiva conform istoricului de ingirjire. Prin intermediul unui API extern, SendGridAPI sunt trimise mail-urile către utilizatori, mail-uri ce resectă un template predefinit. 
 
* Partea de **Business Layer** cuprinde backend-ul sistemului, clasele de tip Service implicate (`PlantService`, `CareHistoryService`, `EmailService`, `Scheduler`). Se remarcă modul în care componentele interacționează prin acțiunile specifice (de exemplu, componenta `PlantService` si `CareHistoryService` interactionează prin actiunea 'check care history for each user's plant').

* In **Integration Layer** se remarcă componenta externa a sistemului, mai exact API-ul extern SendGrid. Acesta comunică direct cu **Presentation Layer**, expunând mail-ul direct in interfata utilizatorului. 

* In ceea ce constă **Persistance Layer**, acesta cuprinde modul de gestionare a bazei de date, extragerea si interpretarea datelor realizându-se prin intermediul claselor de tip Repository (`CareHistoryRepository` si `PlantRepository`). 

![image](https://github.com/user-attachments/assets/6b960901-6ac3-4f81-a15b-e54144925a96)
