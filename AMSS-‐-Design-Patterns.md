✨ In aceasta sectiune vom descrie design pattern-urile folosite in proiect:

## 1. Singleton Pattern

❓️ Singleton este un pattern creational utilizat pentru a ne asigura că o clasă are o singură instanță și oferă un punct global de acces la aceasta.

### 💡 Utilizare în Proiect

Clasele de configurare din proiect folosesc pattern-ul Singleton. De exemplu:

- `AuthConfig`

- `WebSocketConfig`

### 🚀 Implementare

Clasele marcate cu `@Configuration` sunt instanțiate în mod unic de containerul Spring. Acestea includ metode marcate cu `@Bean`, care definesc obiecte singleton utilizate în alte părți ale aplicației.

Exemplu:
```
@Configuration
public class AuthConfig {
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```
Avantajele includ eficiența și reducerea costurilor asociate creării multiplelor instanțe ale configurărilor.

## 2. Builder Pattern

❓️ Builder este un pattern creational care facilitează crearea de obiecte complexe în mod incremental, oferind flexibilitate și claritate codului.

### 💡 Utilizare în Proiect

DTO-urile și entitățile utilizează `Builder` pentru a crea instanțe. Exemple includ:

- `UserDetailsDto`

- `PlantDetailsDto`

- `Reward`

### 🚀 Implementare

Clasele folosesc adnotarea `@Builder` de la `Lombok` pentru a simplifica implementarea pattern-ului.

Exemplu:
```
@Builder
public record UserDetailsDto(UUID id, String username, String email, String photoUrl) {
}
```

Avantaje:

- Cod mai curat și lizibil

- Evitarea constructorilor complexi cu mulți parametri

## 3. Strategy Pattern

❓️ Strategy este un pattern comportamental care permite definirea unei familii de algoritmi, incapsularea fiecăruia și utilizarea lor interschimbabilă.

### 💡 Utilizare în Proiect

Implementarea strategiilor pentru recomandări de îngrijire a plantelor și procesele de recompensare.

Clase implicate: 
- CareRecommendationService
- RewardService

### 🚀 Implementare

Clasele sunt decuplate, iar comportamentul este injectat folosind dependențe.

Exemplu pentru recomandări de îngrijire:
```
public void setCareRecommendation(Plant plant) {
    var response = careRecommendationService.detectCareRecommendations(plant.getScientificName())
                  .orElseThrow(() -> new CustomException(HttpStatus.INTERNAL_SERVER_ERROR, "Failed to generate care recommendations!"));
    plant.setCareRecommendation(response);
}
```

Avantaje:

- Flexibilitate în alegerea algoritmilor

- Reducerea dependențelor rigide

## 4. Observer Pattern

❓️ Observer este un pattern comportamental utilizat pentru a notifica mai multe obiecte despre modificările de stare ale unui subiect.

### 💡 Utilizare în Proiect

Notificarea utilizatorilor despre evenimente importante, cum ar fi:

- Alertele meteo (via EmailService)


### 🚀 Implementare

`@Scheduled` este folosit pentru a programa notificările:
```
@Scheduled(cron = "${sendgrid.weather.alert.scheduler}")
@Transactional
public void sendWeatherAlert() {
    var users = userService.getAllUsers();
    // Notifică utilizatorii
}
```

Avantaje:

- Decuplare între emitent și observatori

- Extensibilitate

## 5. Factory Pattern

❓️ Factory este un pattern creational utilizat pentru a crea obiecte într-o manieră centralizată.

### 💡 Utilizare în Proiect

Crearea entităților și DTO-urilor din alte clase.

Exemple: Metodele din PlantService și PostService pentru maparea DTO-urilor.

### 🚀 Implementare

Exemplu din PlantService:
```
private static Plant mapPlantRegistrationDtoToPlant(String commonName, String scientificName, String family, String photoUrl, User user) {
    return Plant.builder()
                .commonName(commonName)
                .scientificName(scientificName)
                .family(family)
                .photoUrl(photoUrl)
                .user(user)
                .build();
}
```
Avantaje:

- Cod mai curat și reutilizabil

- Centralizarea procesului de creare

## 6. Template Method Pattern

❓️ Template Method este un pattern comportamental care definește scheletul unui algoritm într-o metodă și permite subclaselor să redefinească anumite etape ale algoritmului.

### 💡 Utilizare în Proiect

Gestionarea fluxurilor de notificări și de îngrijire a plantelor.

Exemple: Metodele din EmailService.

### 🚀 Implementare

Exemplu:
```
public void sendEmail(String to, String subject, String htmlContent) {
    var sendGrid = new SendGrid(apiKey);
    var mail = new Mail(fromEmail, subject, toEmail, content);
    sendGrid.api(request);
}
```

Avantaje:

- Reutilizare a logicii comune

- Separarea responsabilităților


## ✨ Concluzie

Proiectul utilizat evidențiază o implementare robustă a mai multor design patterns bine-cunoscute, fiecare contribuind la modularitate, reutilizare și scalabilitate. Aceste patternuri demonstrează bune practici în arhitectura software și facilitează mentenanța pe termen lung.