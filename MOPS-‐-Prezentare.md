📝 **Prezentarea textuală a cerințelor funcționale si non-funcționale** ale proiectului poate fi accesată in [**Requirements Document**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Requirements-document). Vizualizarea de ansamblu a dezvoltării proiectului se rezumă la vizualizarea **User Story**-urilor definite pe baza Requirements Document. Acestea se pot accesa din [**Project Backlog**](https://github.com/orgs/University-Projectss/projects/1). 

![image](https://github.com/user-attachments/assets/4dab3c5f-6f0a-491a-82c3-c5b046548cae)

User Story-urile sunt derivate din Requirements Document si ilustreaza cerintele sistemului. Acestea sunt rafinate astfel încât să satisfacă cele 6 criterii INVEST - Independent, Negotiable, Valuable to users or customers, Estimable, Small, Testable.

- **Independent** - user story-ul poate fi dezvoltat separat, fara sa fie dependent de altele 
- **Negotiable** - user story-ul este deschis modificarilor si discutiilor
- **Valuable** - user story-ul aduce valoare utilizatorului 
- **Estimable** - user story-ul este suficient de clar si detaliat pentru a fi estimat in termeni de efort 
- **Small** - user story-ul este suficient de mic pentru a fi realizat intr-un sprint, doua 
- **Testable** - user story-ul este formulat concret astfel incat sa poata fi testat 

User Story-urile proiectului sunt rafinate si estimate, putand fi vizualizate [**aici**](https://github.com/orgs/University-Projectss/projects/1) alaturi de diverse detalii precum:
- statusul in care acestea se regasesc (to do, in progress sau done)
- descrierea concreta, detaliata
- justificarea rafinarii pentru a satisface criteriile INVEST
- estimarea si justificarea estimarii
- prioritatea atribuita si justificarea acesteia (P0, P1 sau P2)
- dimensiunea in functie de implementare (XS, S, M, L, XL)
- numarul sprintului in care a fost implementat (Sprint1, Sprint2, Sprint3 etc.)
- data de inceput si sfarsit a implementarii  

## **Diagramele proiectului**

🔸 [**Diagrama cazurilor de utilizare**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Use-Case-Diagram) ilustreaza interactiunea dintre actori si functionalitatile aplicatiei, punand in evidență toate operațiunile pe care un utilizator le poate face în cadrul aplicației. 

🔸 [**Diagrama bazei de date**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Database-Diagram) proiecteaza relațiile dintre tabele și modul în care datele sunt organizate în programul software. 

🔸 Fluxul de funcționare a aplicației BotanicBuddy poate fi urmărit în cadrul [**diagramelor de workflow**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Workflow-Diagram), acestea pezentând în ansamblu întreaga soluție dezvoltată. 

🔸 Pentru o buna gestionare a dezvoltarii proiectului am definit si [**diagrama Gantt**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Gantt-Diagram) a proiectului, diagramă ce ilustrează programarea activităților și progresul acestora în timpul dezvoltării software.

## **Echipa de dezvoltare a proiectului**

* 👩‍💻 Enescu Irina Stefania - Product Owner & Backend Developer 
* 👨‍💻 Ghita Darius Filip - Frontend Developer 
* 👩‍💻 Panait Ana-Maria - Scrum Master & Backend Developer 
* 👨‍💻 Udrea Robert George - Frontend Developer 

Contribuțiile membrilor echipei sunt prezentate [aici](https://github.com/University-Projectss/BotanicBuddy/wiki/AMSS-%E2%80%90-Contributii). 

📞 In ceea ce priveste organizarea echipei, in prima zi a sprint-ului am tinut sedinta de **Sprint Planning**. Raportul zilnic al proiectului a fost comunicat pe grupurile echipei, grupul de WhatsApp si grupul de Discord, principalele impedimente aparute discutandu-se imediat. Implementarea fiecărui User Story a fost prezentată și validată sau invalidată de către Product Owner la finalul sprint-ului in **Review Meeting**. Tot în ultima zi am tinut și o foarte scurtă **Retrospective Meeting**. 

👉 Subiectele abordate in fiecare meeting sunt detaliate [aici](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Meetings). 

👥 In ceea ce consta modul de lucru, am utilizat tehnica **Pair Programming** pentru a ne acomoda cu tehnologiile proiectului. Intrucat nu toti colegii erau familiarizati cu Java, SpringBoot sau React, am organizat sedinte de knowledge sharing pe frontend, respectiv backend, codand impreuna. 

| **Avantaje**| **Dezavantaje**|
|:-------------------|:--------|
|Invatare accelerata - prin schimbul de experiente am reusit sa invatam mai rapid noile tehnologii| Sincronizarea - fiind ocupati cu munca si facultatea, a fost greu sa gasim intervale disponibile pentru sedintele de programare |
|Eficienta - am rezolvat mult mai rapid problemele aparute, intalnirile fiind mai eficiente decat explicatiile scrise | Ritm - ritmul de lucru difera in cadrul echipei, fapt ce a dus la senzatia de incetinire a productivitatii |
|Eliminarea blocajelor - am deblocat mult mai rapid impedimentele aparute in timpul dezvoltarii task-urilor | Oboseala - explicatiile suplimentare au devenit utin obositoare in contextul in care dezvoltarea individuala a task-ului presupunea mai putin efort |

## **Testarea proiectului**

📌 Testarea proiectului a reprezentat un pas esential in dezvoltarea acestuia. [Aici](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Testare) se pot gasi informatii referitoare la:
- implementarea codului cu metoda **Test-Driven Development**
- **procesul şi evoluţia** testelor
- **cazurile de testare** rezultate folosind un utilitar adecvat (Unit pentru limbajul Java)  
- **nivelul de acoperire** realizat de fiecare dintre seturile de teste folosind un utilitar de **code coverage**
- **avantajele si dezavantajele Test-Driven Development** față de dezvoltarea tradiționala 
