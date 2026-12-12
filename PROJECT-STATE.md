# Lagerapp — Project State

> Single source of truth för projektets aktuella riktning.
> Alla agenter läser denna fil FÖRST innan de kör.
> Uppdateras via `/update-state` efter stora beslut.

## Vision
Jespers personliga lagerhanteringsapp (PWA) för reservdelar, felkodsuppslag och serviceplanering för torkskåp, tvättmaskiner och manglar. Den byggdes ursprungligen för Bravida HNA Storkök, men den delade användningen avslutades 2026-09-22. Jesper bygger, driver och underhåller appen själv.

## Aktuell riktning
**Pausat (2026-09-22).** Bravida ville inte fortsätta med appen. All delad åtkomst är stängd och appen är nu Jespers eget verktyg (v3.91). Det är oklart om och när arbetet fortsätter.

Möjliga spår om arbetet återupptas. Inget av dem är påbörjat eller beslutat:
- **Support-app / Whisper.** Mappen `H:\Ai_Projekt\Projekt Whisper` finns, men kopplingen till Lagerapp är inte utredd. Läs den innan något antas.
- **Lagersaldo för Jespers egen servicebil.** Delregister per modell ur Electrolux-portalen är påbörjat utanför appen. Se `../SESSION.md`, avsnittet om Electrolux-katalogen.
- **Automatisk reservdelsbeställning.** Den krockar med den hårda regeln "rör aldrig order, kassa eller snabborder i Electrolux-portalen". Regeln gäller tills Jesper uttryckligen definierar om den. Fråga innan något byggs som lägger order.

## Tech Stack
| Lager | Val | Status |
|---|---|---|
| Frontend | Vanilla JS, allt i en fil `index.html` (~3200 rader HTML/CSS/JS, ingen bundler eller npm-build) | live |
| Backend | Firebase Realtime Database (`lager-f0045`, europe-west1) | live |
| Auth | Firebase Auth med Google-inloggning och e-post/lösenord. Medlemskap styrs av `allowedUsers` i reglerna. | live, **3 medlemmar, alla Jespers** |
| Hosting (produktion) | GitHub Pages: `https://jespertrafik.github.io/Lagerapp/` | live, bara Jesper använder den |
| Hosting (staging) | Firebase Hosting: `https://lager-f0045.web.app` | internt |
| PWA/offline | Manifest finns, men service workern (`sw.js`) avregistrerar sig och rensar cachen vid varje laddning | **medvetet avstängt**, appen fungerar inte offline |
| Röst | Förgenererade `.mp3`-klipp för artikelnamn, felkoder och siffror, plus en extern röstassistent på Raspberry Pi i en iframe (bara admin) | live |

## Konton (2026-09-22)
| Konto | Roll | Varför |
|---|---|---|
| jespertrafik@gmail.com | **enda admin**, både i reglerna och i `ADMIN_EMAILS` | huvudkonto |
| jesper.franzen@bravida.se | user | behålls för att 🛒 Beställ-knappen styrs av den adressen |
| svenskfinsk@hotmail.com | user | Jespers privata konto |

Backup av alla 8 poster som fanns innan borttagningen: `../output/allowedUsers_backup_2026-09-22.json`.

## Viktiga beslut (senaste först)
- **2026-09-22:** `jesper.franzen@bravida.se` är inte längre admin (v3.91, commit `c577571`).
  - Kontot är borttaget ur de tre hårdkodade admin-kontrollerna i `database.rules.json`, deployat och verifierat live: kontot kan läsa och skriva data men nekas skrivning i `allowedUsers` och `config`.
  - Kontot är också borttaget ur `ADMIN_EMAILS`.
  - 🛒 Beställ krävde tidigare både `isAdmin` och bravida-adressen. Nu krävs bara adressen.
  - Varför: Jesper vill ha en enda admin. Beställningen skickas ändå från bravida-kontot.
- **2026-09-22:** Delad åtkomst stängd, eftersom Bravida inte ville fortsätta med appen.
  - Fem kollegor borttagna ur `allowedUsers`: Patrik Edqvist, Lars Borg, Florian Grunow, Dan Svegemo och Ulf Ekman.
  - Verifierat med `databaseAuthVariableOverride` per uid: de nekas både läsning och skrivning.
  - Enligt Jespers uttryckliga instruktion raderades ingen data. Auth-kontona ligger kvar och ger ingen åtkomst.
- **2026-09-14:** Delregister per modell ur Electrolux-portalen, där bilarna refererar till registret med antal (datamodell a).
  - Sprängskisserna läggs aldrig i databasen.
  - Resultatet skrivs till lokala filer och ingenting går till Firebase förrän Jesper har granskat det.
- **2026-08-20:** En footer lades till längst ned på alla huvudvyer: "LagerApp vX.XX — utvecklad av Jesper Franzen".
  - Nya konstanten `APP_VERSION` skrivs medvetet med v-prefix (`"v3.90"`). Då synkar `deploy.mjs` den automatiskt med `replaceAll` när versionen bumpas, utan att deployskriptet behöver ändras. Se CLAUDE.md, avsnitten Versionshantering och Footer.
- **2026-08-20:** Prisformatet är konsekvent. Styckepriset (`item.price`) körs nu genom `toLocaleString("sv-SE")`, precis som totalsumman redan gjorde. Tidigare stod det "1317.5 kr/st" bredvid "1 318 kr".
- **v3.89:** Användarhanteringen samlades i admin-modalen 👥. Onboarding sker via `accessRequests` med en räknarbricka på knappen, och borttagning via "Ta bort". Den gamla funktionen för att lägga till via e-post togs bort, eftersom den inte fungerade med de nya reglerna.
- **v3.87:** `database.rules.json` kräver nu medlemskap i allowlistan på serversidan. Det stängde ett hål där det räckte att vara inloggad, utan medlemskap, för att läsa och skriva hela databasen.
- **v3.86:** Typskylt-skanningen togs bort. Den anropade Anthropic Vision direkt från webbläsaren och krävde därför en API-nyckel som klienten kunde läsa, vilket var för stor risk för värdet. Manuell inmatning ersatte den.

## Det som är byggt
- **Lager:** tre avdelningar (Tvättstugor, Vitvaror, Storkök), sökning, märkesfilter, varning vid lågt saldo, backup och återställning
- **Felkoder:** 345 koder (Electrolux och Miele), sökning och anteckningar per kod
- **Service:** områden och adresser, servicebokning med säsongsgenvägar (sommarlogik)
- **Bilar:** fordonslager per tekniker och registreringsnummer
- **Datorlån:** tre namngivna lånedatorer
- **Beställning:** varukorg som blir ett förifyllt `mailto:`-mejl till Electrolux reservdelar. **Bara jesper.franzen@bravida.se ser knappen.** Mejlet skickas från det konto som telefonens mejlapp använder, inte från Firebase-inloggningen.
- **Administration:** roller (admin, servicechef, user), åtkomstförfrågningar och aktivitetslogg
- **Röstassistent:** knappen 🤖 (bara admin) öppnar en egen Raspberry Pi. Adressen hämtas dynamiskt från Firebase.
- **Footer:** version och upphovsman, syns för alla
- **Utanför appen:** Electrolux-delregister med 8 verifierade modellfiler i `../output/electrolux-katalog/`. Inget av det är importerat till Firebase.

## Det som saknas / kända begränsningar
- Offline-stöd är avstängt med avsikt (se Tech Stack).
- Beställningsfunktionen är bara ett förifyllt mejl. Det finns ingen riktig orderintegration, ingen bekräftelse och ingen statusuppföljning.
- Det finns ingen synlig funktion i gränssnittet för att skapa en ny bil (registreringsnummer). Det är oklart exakt hur nya bilar läggs till idag.
- Delregistret är inte importerat till appen, och Firebase-schemat för register och bilreferenser är inte designat.
- E-postlistorna i `index.html` (`SERVICE_EMAILS`, `BILAR_VIEW_EMAILS`, `BILAR_NO_EDIT_EMAILS`) innehåller fortfarande f.d. kollegor. Det är ofarligt eftersom de inte kan läsa databasen, men det är död kod.

## Undvik
- Lägga tillbaka kollegor eller andra användare i `allowedUsers` utan Jespers uttryckliga ja.
- Ge bravida-kontot admin igen. Beställningen kräver det inte.
- Bygga något som lägger order i Electrolux-portalen (order, kassa, snabborder) innan Jesper uttryckligen har sagt ja.
- `git add -A`. Repot har många ospårade `.mp3`-röstklipp, och den överliggande mappen har nycklar till Firebase Admin SDK som INTE får hamna i git. Stagea alltid namngivna filer.
- Tro att `node deploy.mjs` räcker för produktion. Det deployar BARA till Firebase staging. Produktion kräver `git push origin main` (GitHub Pages).
- Skriva `APP_VERSION` utan v-prefix (`"3.90"` i stället för `"v3.90"`). Då slutar den synkas automatiskt när versionen bumpas.
- Försöka igen när `git push` från Claude Code-sessionen blockeras. Klassificeraren i auto-läget kan neka hårt även efter godkännande i chatten, så be i stället användaren köra `! git push origin main` själv.
- Deploya regler (`npx firebase deploy --only database`) utan att först jämföra med de regler som ligger live (REST `/.settings/rules.json` med servicekontot).

## Referensdokument
- `CLAUDE.md`: arkitektur, deployflöde, versionshantering, footer, nyckelvariabler
- `../SESSION.md`: senaste sessionen plus det pausade arbetet med Electrolux-katalogen (öppna frågor och nästa steg)
- `../output/allowedUsers_backup_2026-09-22.json`: backup av allowlistan före nedstängningen
- `.planning/codebase/*.md`: äldre automatisk kodbasanalys (ARCHITECTURE, CONCERNS, CONVENTIONS, INTEGRATIONS, STACK, STRUCTURE, TESTING). Inte verifierad i denna session och kan vara inaktuell, så verifiera mot koden innan den citeras som sanning.
