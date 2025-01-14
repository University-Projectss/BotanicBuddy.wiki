📝 Prezentarea textuală a cerințelor funcționale si non-funcționale ale proiectului poate fi accesată in [**Requirements Document**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Requirements-document). Vizualizarea de ansamblu a dezvoltării proiectului se rezumă la vizualizarea User Story-urilor definite pe baza Requirements Document. Acestea se pot accesa din [**Project Backlog**](https://github.com/orgs/University-Projectss/projects/1). 

![image](https://github.com/user-attachments/assets/4dab3c5f-6f0a-491a-82c3-c5b046548cae)

🗂️ [**Diagrama generală a proiectului**](https://github.com/University-Projectss/BotanicBuddy/wiki/AMSS-%E2%80%90-Class-Diagram) cuprinde diagrama de clase a proiectului. Aceasta surprinde relațiile statice din sistemul software dezvoltat. Prin intermediul ei se pot observa clasele definite, relațiile dintre clase, interfețele sau vizibilitatea membrilor. 

Contribuțiile membrilor echipei sunt prezentate [aici](https://github.com/University-Projectss/BotanicBuddy/wiki/AMSS-%E2%80%90-Contributii).

## Diagramele structurale 

🔹 [**Diagrama de pachete**](https://github.com/University-Projectss/BotanicBuddy/wiki/AMSS-%E2%80%90-Package-Diagram) -> Udrea Robert George
*  reprezintă arhitectura sistemului la nivel înalt, grupând componentele acestuia în mod logic
*  ilustrează conexiunile dintre pachetele User, Plant Management și External APIs

🔹 [**Diagrama de componente**](https://github.com/University-Projectss/BotanicBuddy/wiki/AMSS-%E2%80%90-Component-Diagram) -> Enescu Irina Stefania
* oferă o viziune de ansamblu asupra structurii sistemului implementat
* ilustrează modul de funcționare al sistemului automat de trimitere de notificări pentru îngrijirea plantelor

🔹 [**Diagrama bazei de date**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Database-Diagram) -> Enescu Irina Stefania
* proiecteaza relațiile dintre tabele și modul în care datele sunt organizate în programul software

🔹 [**Diagrama de obiect**](https://github.com/University-Projectss/BotanicBuddy/wiki/AMSS-%E2%80%90-Object-Diagram) -> Panait Ana-Maria
* reprezenta instanțele specifice ale claselor, împreună cu stările și relațiile lor la un moment dat
* diagrama configurata reprezinta sistemul de transmitere al alertelor meteo 

🔹 [**Diagrama de implementare**](https://github.com/University-Projectss/BotanicBuddy/wiki/AMSS-%E2%80%90-Deployment-Diagram) -> Ghita Darius Filip
* reprezenta instanțele specifice ale claselor, împreună cu stările și relațiile lor la un moment dat
* diagrama configurata reprezinta sistemul de transmitere al alertelor meteo 

## Diagramele comportamentale

🔸 [**Diagrama cazurilor de utilizare**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Use-Case-Diagram) -> Udrea Robert George
*  ilustreaza interactiunea dintre actori si functionalitatile aplicatiei, punand in evidență toate operațiunile pe care un utilizator le poate face în cadrul aplicației
* pintre actori se numara utilizatorii si serviciile externe integrate: OpenAI API, Sendgrid API, Weather API, Plant API

🔸 [**Diagrama de secventă**](https://github.com/University-Projectss/BotanicBuddy/wiki/AMSS-%E2%80%90-Sequence-Diagram) -> Ghita Darius Filip
* arată cum interacționează componentele între ele într-o anumită ordine de-a lungul timpului
* ilustrează fluxul logic al scenariului de adăugare a unei plante în colecția digitală, punând în evidentă interacțiunea dintre Backend, Frontend, Firebase, Pl@ntAPI, OpenAI API și Database

🔸 [**Diagrama de activitate**](https://github.com/University-Projectss/BotanicBuddy/wiki/AMSS-%E2%80%90-Activity-Diagram) -> Enescu Irina Stefania & Panait Ana-Maria
* diagramele de activitate modelează fluxul de activități din sistemul software 
* prima diagrama ilustreaza în mod detaliat sistemul de oferire de recompense digitale
* a doua diagrama aduce în prim plan secventa de evenimente și interacțiuni din cadrul unei sesiuni de conversație cu ChatBot-ul integrat

## Design Patterns
✨ În cadrul dezvoltării software a proiectului BotanicBuddy am utilizat diverse [**design patterns**](https://github.com/University-Projectss/BotanicBuddy/wiki/AMSS-%E2%80%90-Design-Patterns) prezentate în detaliu în documentul atașat. Printre acestea se numără următoarele:  
* **Singleton Pattern** - garantează că o clasă va avea o singură instanță   
* **Builder Pattern** - permite crearea de obiecte complexe pas cu pas
* **Factory Pattern** - permite instanțierea unui obiect fără a specifica exact clasa ce trebuie creată
* **Strategy Pattern** - permite alegerea dinamică a algoritmilor pentru sarcini precum recomandări sau recompense
* **Template Method Pattern** - o clasă definește o metodă schelet cu pași generali ai unui algoritm, anumite detalii de implementare fiind lăsate în baza subclaselor
* **Observer Pattern** - notifică automat utilizatorii despre evenimente importante, precum alertele meteo
* **Dependency Injection** - obiectele nu sunt create direct în cadrul clasei, ci sunt injectate de către o sursă externă

## Alte tipuri de diagrame

📌 Fluxul de funcționare a aplicației BotanicBuddy poate fi urmărit în cadrul [**diagramelor de workflow**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Workflow-Diagram), acestea pezentând în ansamblu întreaga soluție dezvoltată -> Enescu Irina Stefania

📌 In plus, pentru o buna gestionare a dezvoltarii proiectului am definit si [**diagrama Gantt**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Gantt-Diagram) a proiectului, diagramă ce ilustrează programarea activităților și progresul acestora în timpul dezvoltării software -> Enescu Irina Stefania