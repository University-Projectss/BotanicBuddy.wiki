**Welcome to Botanic Buddy wiki!**

In aceasta sectiune sunt prezentate cerintele proiectului, atat pentru MOPS (Managementul si Organizarea Sistemelor Software), cat si pentru AMSS (Arhitectura si Modelarea Sistemelor Software). 

## MOPS

Proiectul trebuie să fie complex și inovativ. Unul dintre membrii echipei își va asuma rolul de Product Owner, ceilalți fiind Dezvoltatori. Dintre Dezvoltatori, unul iși va asuma simultan și rolul de Scrum Master. În echipă nu vor exista Testeri dedicați, testarea unitară fiind inclusă în procesul de implementare, iar testarea de acceptanță va fi făcută încrucișat (de către un alt Dezvoltator decât cel care a realizat implementarea). 

1. Se pornește de la un scenariu propriu care descrie cerințele sistemului ce urmează a fi dezvoltat - [**Requirements Document**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Requirements-document), acesta fiind însoțit de o Diagramă de Cazuri de Utilizare - [**Use Case Diagram**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Use-Case-Diagram) (Product Owner) 

2. Din Requirements Document vor fi derivate [**User Stories**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-User-stories) inițiale. Cerințele sistemului vor fi alese astfel încât să rezulte cel puţin 15 User Stories (Product Owner) 

3. User Stories de la punctul anterior vor fi rafinate astfel încât să satisfacă cele 6 criterii **INVEST** - Independent, Negotiable, Valuable to users or customers, Estimable, Small, Testable. Să se justifice modificările făcute. Fiecărei User Story i se va atribui o **prioritate**, care va fi justificată. User Stories rezultate vor alcătui [**Project Backlog**](https://github.com/orgs/University-Projectss/projects/1) (Product Owner, Dezvoltatori) 

4. Să se **estimeze** efortul (în story points) pentru fiecare User Story folosind Planning Poker și să se justifice estimarea (Dezvoltatori) 

5. Se completeaza **Sprint Backlog** in [**Planning Meeting**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Meetings) (care are loc in prima zi a Sprint-ului). În mod normal, Sprint Backlog nu va cuprinde toate User Stories din Project Backlog, din contră, având în vedere durata redusă a sprint-ului și dimensiunea echipei, este de așteptat ca doar o parte din ele să poată fi incluse în Sprint Backlog, selecția fiind făcută în funcție de estimarea efortului și priorități (Dezvoltatori, Scrum Master, Product Owner) 

6. Se va folosi un **tool** pentru **project management** și **issue tracking** (Dezvoltatori, Scrum Master, Product Owner) 

7. Se vor realiza urmatoarele diagrame (Scrum Master, Dezvoltatori) incluse în Project Backlog: 
- [**diagrama de workflow**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Workflow-Diagram) a proiectului
- [**diagrama bazei de date**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Database-diagram) (Scrum Master, Dezvoltatori)

8. Se vor realiza urmatoarele diagrame (Scrum Master, Dezvoltatori, Product Owner) incluse în Project Backlog:
- [**diagrama UML de cazuri de utilizare**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Use-Case-Diagram)
- [**diagrama Gantt**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Gantt-Diagram)

9. Să se implementeze User Stories:  
- aproximativ jumătate dintre acestea folosind metoda **Test-Driven Development**, iar restul in mod traditional, însă folosind tehnica **Pair Programming** 
- să se descrie procesul şi evoluţia testelor
- să se scrie **cazurile de testare** rezultate folosind un utilitar adecvat (de exemplu JUnit pentru limbajul Java)  
- să se stabileasca **nivelul de acoperire** realizat de fiecare dintre seturile de teste folosind un utilitar de **code coverage**
- să se comenteze **avantajele si dezavantajele Test-Driven Development** față de dezvoltarea tradiționala 
- să se comenteze **avantajele si dezavantajele Pair Programming** față de programarea individuală

10. Să se utilizeze un **sistem de control al versiunilor**, de exemplu SVN (Subversion), CVS (Concurrent Version System), **GIT**. Să se folosească o platformă (cu găzduire free) pentru repository-ul proiectului dezvoltat, să se instaleze şi utilizeze diferiți clienți pentru sistemul de control al versiunilor ales (de exemplu SmartSVN, TurtoiseSVN, Subclipse pentru Subversion) (Dezvoltatori, Scrum Master) 

11. In fiecare zi din Sprint va avea loc **Sprint Daily Standup Meetings**, iar raportul proiectului va consemna principalele impedimente apărute (Scrum Master, Dezvoltatori, Product Owner) 

12. Implementarea fiecărui User Story va fi prezentată și validată sau invalidată de către Product Owner în [**Review Meeting**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Meetings), care va avea loc in ultima zi a Sprint-ului. Tot în ultima zi va avea loc și o foarte scurtă (maxim 20 minute) [**Retrospective Meeting**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Meetings) (Scrum Master, Dezvoltatori, Product Owner) 

13. Pentru comunicare intre membrii echipei se va folosi Slack sau Discord (Scrum Master, Dezvoltatori, Product Owner) 

14. Să se precizeze ca procentaj, la sfârșitul raportului, **contribuția** fiecărui membru al echipei la realizarea proiectului (Scrum Master, Dezvoltatori, Product Owner) 

## AMSS 

Accentul proiectului de echipa va cădea pe modelarea, designul și implementarea unui proiect software. 

**Prezentarea textuală a cerințelor** funcționale si non-funcționale ale proiectului BotanicBuddy poate fi accesată in [**Requirements Document**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Requirements-document). Vizualizarea de ansamblu a dezvoltării proiectului se rezumă la vizualizarea User Story-urilor definite pe baza Requirements Document. Acestea se pot accesa din [**Project Backlog**](https://github.com/orgs/University-Projectss/projects/1). 

[**Diagrama generală a proiectului**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Workflow-Diagram) -> Enescu Irina Stefania

**Diagramele structurale** ale proiectului cuprind:
- [**diagrama de pachete**](https://github.com/University-Projectss/BotanicBuddy/wiki/AMSS-%E2%80%90-Package-Diagram) -> Udrea Robert George
- [**diagrama de componente**](https://github.com/University-Projectss/BotanicBuddy/wiki/AMSS-%E2%80%90-Component-Diagram) -> Enescu Irina Stefania 
- [**diagrama de clase**](https://github.com/University-Projectss/BotanicBuddy/wiki/AMSS-%E2%80%90-Class-Diagram) -> Panait Ana-Maria
- [**diagrama bazei de date**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Database-Diagram) -> Enescu Irina Stefania 

**Diagramele comportamentale** ale proiectului cuprind:
- [**diagrama de activitate**](https://github.com/University-Projectss/BotanicBuddy/wiki/AMSS-%E2%80%90-Activity-Diagram) -> Panait Ana-Maria  
- [**diagrama cazurilor de utilizare**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Use-Case-Diagram) -> Udrea Robert George
- [**diagrama de secventă**](https://github.com/University-Projectss/BotanicBuddy/wiki/AMSS-%E2%80%90-Sequence-Diagram) -> Ghita Darius Filip 

In plus, pentru o buna gestionare a dezvoltarii proiectului am definit si [**diagrama Gantt**](https://github.com/University-Projectss/BotanicBuddy/wiki/MOPS-%E2%80%90-Gantt-Diagram) -> Enescu Irina Stefania 
