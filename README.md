# BuckShot-OOP

Progetto per programmazione ad oggetti: replica di Buckshot roulette tramite Java

> **Stato del progetto:** In sviluppo — la logica core e il flusso di partita sono completi e giocabili; sono in corso l'estensione dell'AI, l'interfaccia del menu e l'integrazione audio.

## Anteprima
![Screenshot del gameplay](docs/Screenshot.png)

## Funzionalità e Roadmap
- [x] Architettura core progettata tramite UML e logica di gioco completa
- [x] Interfaccia grafica di partita (JavaFX)
- [x] Suite iniziale di test unitari (JUnit) e analisi statica del codice
- [ ] Strategie AI avanzate
- [ ] Menu principale e gestione audio
- [ ] Estensione della copertura dei test

## Architettura e Strategia AI
* **Architettura:** Il progetto segue il pattern [MVC] per separare logica di dominio, interfaccia grafica e controllo. I diagrammi UML sono disponibili in [`docs/UML/`](docs/UML/).

## Tecnologie utilizzate
* **Linguaggio:** Java [25]
* **UI:** JavaFX
* **Build & Dipendenze:** Gradle
* **Testing & Qualità:** JUnit 5, [Checkstyle / PMD / SpotBugs]

## Requisiti e Avvio
Assicurati di avere installato **JDK [25 o superiore]**.

```bash
# Clona il repository
git clone [https://github.com/Farios0/BuckShot-OOP.git](https://github.com/Farios0/BuckShot-OOP.git)
cd BuckShot-OOP

# Avvia l'applicazione
./gradlew run

# Esegui i test unitari
./gradlew test

# Esegui test e analisi statica
./gradlew check
