## Test-Driven Development 

❓ Metoda `Test-Driven Development` (TDD) este o tehnică de dezvoltare software care implică scrierea testelor automate înainte de a scrie codul funcțional. Este o practică esențială ce promovează crearea unui cod de calitate mai bună.

În cadrul proiectului, au fost implementate teste folosind aceasta tehnica pentru [pagina de autentificare](https://github.com/University-Projectss/BotanicBuddy/blob/main/bb-frontend/src/test-helpers/TestProviders.tsx). 

## Teste unitare

❓ `Testele unitare` verifică funcționarea corectă a celei mai mici unități de cod, de obicei o funcție sau o metodă, în izolare. Cele mai multe teste unitare au fost scrise pentru componentele de tip `Service` ale proiectului, acestea cuprinzand intreaga logica a aplicatiei. 

În cadrul proiectului, au fost implementate teste unitare pentru servicii. Cateva exemple sunt:
- [PlantsService](https://github.com/University-Projectss/BotanicBuddy/blob/main/bb-backend/src/test/java/com/mops/bb_backend/service/PlantServiceTest.java)
- [PostsService](https://github.com/University-Projectss/BotanicBuddy/blob/main/bb-backend/src/test/java/com/mops/bb_backend/service/PostServiceTest.java)
- [UsersService](https://github.com/University-Projectss/BotanicBuddy/blob/main/bb-backend/src/test/java/com/mops/bb_backend/service/UserServiceTest.java)
- [RewardsService](https://github.com/University-Projectss/BotanicBuddy/blob/main/bb-backend/src/test/java/com/mops/bb_backend/service/RewardServiceTest.java)

Aceste teste verifică funcționalitatea metodelor critice din servicii, cum ar fi validările, operațiile CRUD și logica specifică business-ului.

## Teste de integrare

❓ `Testele de integrare` verifică modul în care mai multe module sau componente funcționează împreună. Ele asigură că interacțiunile dintre componente sunt corecte. Spre deosebire de testele unitare, testele de integrare folosesc adesea componente reale precum baze de date sau API-uri.

În proiect, au fost implementate teste de integrare pentru controllere. Cateva exemple sunt:
- [PlantsController](https://github.com/University-Projectss/BotanicBuddy/blob/main/bb-backend/src/test/java/com/mops/bb_backend/controller/PlantControllerTest.java)
- [PostsController](https://github.com/University-Projectss/BotanicBuddy/blob/main/bb-backend/src/test/java/com/mops/bb_backend/controller/PostControllerTest.java)
- [UsersController](https://github.com/University-Projectss/BotanicBuddy/blob/main/bb-backend/src/test/java/com/mops/bb_backend/controller/UserControllerTest.java)
- [RewardsController](https://github.com/University-Projectss/BotanicBuddy/blob/main/bb-backend/src/test/java/com/mops/bb_backend/controller/RewardControllerTest.java)

Testele de integrare asigură faptul că datele sunt corect procesate între straturile aplicației (Controller, Service, Repository) și că fluxurile funcționează conform cerințelor.

## Nivelul de acoperire

❓ `Nivelul de acoperire` (**Code Coverage**) reprezinta o măsură care indică procentul din codul sursă al aplicației care este acoperit de teste unitare sau de integrare. Este un indicator al gradului în care codul a fost testat și ajută la identificarea secțiunilor neacoperite, care pot conține bug-uri nedetectate.

Pentru testele implementate, acoperirea codului este următoarea:

#### Controller
- Acoperire clase: 83% (5/6)
- Acoperire metode: 93% (15/16)
- Acoperire linii: 84% (43/51)
- Acoperire branch-uri: 100%

#### Service

- Acoperire clase: 41% (5/12)
- Acoperire metode: 44% (32/72)
- Acoperire linii: 43% (179/413)
- Acoperire branch-uri: 20% (15/75)

Rezultatele acoperirii sunt obținute folosind un utilitar de code coverage (cel din IntelliJ) care analizează execuția testelor asupra codului sursă.

## Procesul și Evoluția Testelor
Proiectul a fost dezvoltat folosind două metodologii de testare:

a. metoda Test-Driven Development (TDD). Acest proces a implicat următorii pași:
- Scrierea unui test pentru o funcționalitate specifică.
- Implementarea funcționalității astfel încât să treacă testul.
- Refactorizarea codului pentru optimizare, menținând testul verde.

b. Restul testelor au fost scrise în mod tradițional, utilizând însă tehnica Pair Programming. Acest proces a implicat colaborarea între doi dezvoltatori pentru a identifica și implementa testele necesare.

## Cazuri de Testare
Cazurile de testare au fost implementate utilizând framework-ul `JUnit`, un utilitar adecvat pentru testarea în Java. Exemple de cazuri de testare implementate:
### PlantsService
- Testarea validării datelor pentru crearea unei plante.
- Verificarea funcționalității de actualizare a unei plante inexistente (expectare excepție).

### PostsService
- Testarea creării unui post cu date valide.
- Verificarea funcționalității de ștergere a unui post și efectele asupra bazelor de date.

### UsersService
- Verificarea înregistrării unui utilizator cu un email duplicat (expectare eroare).
- Testarea funcționalității de autentificare cu credențiale valide.

### RewardsService
- Testarea acordării unui reward unui utilizator specific.
- Verificarea funcționalității de expirare a reward-urilor vechi.

## Avantaje și Dezavantaje 
### Test-Driven Development vs. Dezvoltarea Tradițională
| **Avantaje**| **Dezavantaje**|
|:-------------------|:--------|
|Cod mai bine testat și proiectat | Necesită o curbă de învățare mare|
|Detectarea rapidă a bug-urilor | Poate fi mai lent pentru dezvoltarea inițială|
|Documentare implicită prin teste | Uneori testele devin redundante sau complexe|

### Pair Programming vs. Programarea Individuală
| **Avantaje**| **Dezavantaje**|
|:-------------------|:--------|
|Îmbunătățirea calității codului | Cost suplimentar de timp și resurse|
|Schimb de cunoștințe între membri | Poate fi obositor pentru programatori|
|Reducerea numărului de bug-uri | Necesită compatibilitate între parteneri|


