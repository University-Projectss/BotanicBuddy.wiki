❓ Diagrama de pachete reprezintă arhitectura sistemului la nivel înalt, grupând componentele acestuia în mod logic.

💡 Diagrama de pachete de prezentată mai jos ilustrează structura modulară a aplicației:

- **User**: Gestionează utilizatorii, conturile și rolurile lor.
- **Plant Management**: Administrează plantele utilizatorilor, istoricul îngrijirii și postările legate de plante.
- **External APIs**: Integrează API-uri externe pentru identificarea plantelor (PlantAPI), prognoza meteo (WeatherAPI) și răspunsuri automate (ChatGPT).
- **Notifications**: Trimite memento-uri personalizate utilizatorilor, ajustate pe baza datelor meteo.

Relațiile indică **fluxul principal**: 
- utilizatorii gestionează plante prin Plant Management, care folosește API-uri externe, iar notificările completează experiența utilizatorilor.

![PackageDiagram drawio](https://github.com/user-attachments/assets/cca35e91-6d5f-4c6d-ba1d-cac7796910c0)
