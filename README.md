# Jeopardy-spelplan – julquiz för årskurs 1

En frågesportsplan i Jeopardy-stil i en enda fil: öppna `index.html` i webbläsaren.

- **Fyra klassflikar** (Gul, Blå, Röd och Grön, går att byta namn på). Varje klass har egna lag, poäng och spelade rutor.
- **Gemensamma kategorier:** Jul, Djur, Sport och Blandat – samma frågor i alla klasser. Ändrar man en av dem ändras den för alla.
- **Klassens egen kategori:** ”Klassen” – en egen uppsättning frågor per klass. Fylls i under ”Redigera frågor” med rätt flik vald.
- **Spela:** klicka på en ruta för att visa frågan, tryck mellanslag (eller ”Visa svar”) för svaret och dela ut rätt/fel-poäng till lagen.
- **Nytt spel** nollställer bara den klass som är vald.
- **Spara/läs in:** kopiera alla frågor (alla klasser) som text (JSON) och läs in dem igen senare.

Rutor där svaret är ”(fyll i)” behöver fyllas i av er själva.

Allt sparas automatiskt i webbläsaren (localStorage). Med Firebase (se nedan) sparas dessutom frågorna i molnet, så att de är samma på alla datorer.

## Spara frågorna i molnet med Firebase (gratis)

Frågorna, poängnivåerna, kategorierna och klassnamnen sparas i Firebase. Lag, poäng och spelade rutor sparas fortfarande bara på datorn där ni spelar. Alla som öppnar sidan ser frågorna, men bara ditt Google-konto kan ändra dem.

1. Gå till [console.firebase.google.com](https://console.firebase.google.com) och skapa ett projekt. Google Analytics behövs inte. Gratisnivån (Spark) räcker, och inget kort behövs.
2. På projektets startsida: lägg till en **webbapp** (ikonen `</>`). Ingen Hosting behövs. Du får en kodsnutt med `firebaseConfig`.
3. Kopiera `apiKey`, `authDomain`, `projectId` och `appId` därifrån och klistra in dem i `FIREBASE` högst upp i skriptet i `index.html`. De här värdena är gjorda för att ligga öppet på en webbsida.
4. **Build → Firestore Database → Create database.** Välj en plats i Europa och *production mode*.
5. Under fliken **Rules** i Firestore: ersätt allt med reglerna nedan, byt ut e-postadressen mot din egen och tryck på **Publish**.
6. **Build → Authentication → Get started → Sign-in method:** slå på **Google**.
7. **Authentication → Settings → Authorized domains:** lägg till domänen som sidan ligger på, till exempel `ditt-namn.github.io`.
8. Öppna sidan, gå till **Redigera frågor** och tryck på **Logga in med Google**. Gör det först på datorn där frågorna ser ut som du vill. Om molnet är tomt sparas den datorns frågor där.

Därefter sparas varje ändring automatiskt i molnet en sekund efter att du har skrivit. Andra datorer hämtar frågorna när sidan öppnas och uppdateras direkt om de redan är öppna. Om du ändrar något utan att vara inloggad sparas det bara på den datorn, och du kan välja **Använd frågorna från molnet** för att gå tillbaka.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /quiz/main {
      allow read: if true;
      allow write: if request.auth != null
        && request.auth.token.email_verified == true
        && request.auth.token.email == 'din.adress@gmail.com';
    }
  }
}
```

