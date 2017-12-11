# Bugs
I bug di cui siamo a conoscenza sono:
- Google login button non va su safari (solo su iphone)
- Nella pagina Aule libere, l'aula A07 non mostra alcun orario

# Testing
Abbiamo fatto le seguenti funzioni di test:
- GetDate
- **HandleDirections**: Controlla che sia possibile estrarre i dati relativi alle fermate dei trasporti che portano da una posizione ad un altra.
- **CreateBotResponse**: Controlla che la risposta generata dal bot sia formattata correttamente e contenga i dati necessari

Queste funzioni si possono trovare nella cartella "is2-progetto/tests". Avremmo voluto creare test per altre funzioni, ma per motivi di tempo abbiamo preferito concentrarci su queste.