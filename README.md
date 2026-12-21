# Jeopardy-spelplan – julquiz för årskurs 1

En frågesportsplan i Jeopardy-stil i en enda fil: öppna `index.html` i webbläsaren.

- **Fyra klassflikar** (Gul, Blå, Röd och Grön, går att byta namn på). Varje klass har egna lag, poäng och spelade rutor.
- **Gemensamma kategorier:** Jul, Djur, Sport och Blandat – samma frågor i alla klasser. Ändrar man en av dem ändras den för alla.
- **Klassens egen kategori:** ”Klassen” – en egen uppsättning frågor per klass. Fylls i under ”Redigera frågor” med rätt flik vald. Alla frågor i den kategorin ger 200 poäng.
- **Spela:** klicka på en ruta för att visa frågan, tryck mellanslag (eller ”Visa svar”) för svaret och dela ut rätt/fel-poäng till lagen.
- **Nytt spel** nollställer bara den klass som är vald.
- **Spara/läs in:** kopiera alla frågor (alla klasser) som text (JSON) och läs in dem igen senare.

Rutor där svaret är ”(fyll i)” behöver fyllas i av er själva.

Allt sparas automatiskt i webbläsaren (localStorage). Med Firebase (se nedan) sparas dessutom frågorna i molnet, så att de är samma på alla datorer.

## Spara frågorna i molnet med Firebase (gratis)

Frågorna, poängnivåerna, kategorierna och klassnamnen sparas i Firebase-projektet `julquiz-904f9`. Lag, poäng och spelade rutor sparas fortfarande bara på datorn där ni spelar.

**Det behövs ingen inloggning.** Alla som har sidan öppen kan ändra frågorna, och ändringarna sparas automatiskt för alla datorer ungefär en sekund efter att man har skrivit. Andra datorer som har sidan öppen uppdateras direkt. Den som sparar sist vinner, så det är bäst att turas om eller att var och en bara ändrar sin egen klass. Spara gärna en kopia under ”Spara eller läs in frågor” innan ni kör.

Uppsättning i Firebase-konsolen:

1. **Databases & Storage → Firestore → Create database.** Välj edition *Standard*, en plats i Europa och *production mode*.
2. Under fliken **Rules** i Firestore: ersätt allt med reglerna nedan och tryck på **Publish**. De tillåter alla att läsa och ändra frågorna men inte att radera dem eller spara något annat.
3. Öppna spelet först på datorn där frågorna ser ut som ni vill. Om molnet är tomt sparas den datorns frågor där.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /quiz/main {
      allow read: if true;
      allow create, update: if request.resource.data.data is string
        && request.resource.data.data.size() < 500000;
    }
  }
}
```
