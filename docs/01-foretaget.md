# 01 – Företaget

## Om Mölnlycke Health Care
Mölnlycke Health Care är ett medicintekniskt företag som tillverkar produkter för sårvård och säkra operationer. Företaget har omkring 8 500 anställda, och sedan maj 2025 ligger det globala huvudkontoret i GoCo Health Innovation City i Mölndal, mitt i regionens life science-kluster. I och med flytten från Gamlestaden fick Mölnlycke ungefär tre gånger så mycket labbyta, och fler forskarteam delar nu på samma labb och instrument. Bokningen sköts fortfarande i ett delat kalkylblad, vilket leder till att forskare bokar instrument de inte är utbildade på, att trasig utrustning inte upptäcks och att labbcheferna inte kan se hur mycket instrumenten faktiskt används.

## Källor
- [Mölnlycke invigde huvudkontoret på GoCo](https://news.cision.com/molnlycke/r/molnlycke-health-care-inaugurates-new-global-headquarters-at-goco-health-innovation-city,c4332835)
- [Invest in Gothenburg: Mölnlycke flyttar till GoCo](https://www.investingothenburg.com/news/all-news/molnlycke-move-hq-joining-growing-life-science-cluster)

## Intressenter
| Intressent | Loggar in? | Vad vill de få ut av systemet? |
|---|---|---|
| Forskare | Ja | Se när ett instrument är ledigt och boka det utan krockar, och kunna felanmäla trasig utrustning. |
| Labbchef | Ja | Registrera och återkalla utbildningar, godkänna bokningar som kräver det, ta lagade instrument i drift igen och se hur mycket varje instrument används. |
| Admin | Ja | Lägga upp och hantera labb, instrument och användarkonton så att systemet speglar verkligheten. |
| Mölnlyckes FoU-ledning | Nej | Att dyra instrument och den nya labbytan används effektivt, och att forskningen inte stoppas av trasig eller dubbelbokad utrustning. |

## Personas
### Persona 1: Amira, forskare
- **Roll:** Forskare inom sårvårdsmaterial, 31 år
- **Vardag:** Planerar sina experiment veckan i förväg och använder 3–4 olika instrument i veckan.
- **Mål:** Hitta en ledig tid på rätt instrument snabbt och veta att bokningen håller.
- **Frustration:** Kommer till labbet och instrumentet är trasigt eller upptaget av någon som "glömde skriva in sig" i kalkylbladet.
- **Citat:** "Jag vill bara veta att maskinen fungerar och är min när jag kommer."

### Persona 2: Jonas, labbchef
- **Roll:** Labbchef för två av labben på GoCo, 45 år
- **Vardag:** Ansvarar för ett tjugotal instrument och utbildar nya forskare. Får frågor hela dagen om vem som får använda vad.
- **Mål:** Att bara utbildade forskare använder instrumenten, att trasig utrustning lagas snabbt och att kunna visa ledningen vilka instrument som behövs.
- **Frustration:** Kalkylbladet visar inte vem som är utbildad, och han får veta att ett instrument är trasigt först när någon klagar.
- **Citat:** "Jag kan inte motivera ett nytt instrument om jag inte kan visa hur mycket det gamla används."

### Persona 3: Sofia, admin
- **Roll:** Systemadministratör på IT-avdelningen, 38 år
- **Vardag:** Hanterar användarkonton och system för flera avdelningar. Labbsystemet är en av många saker hon sköter.
- **Mål:** Att snabbt kunna lägga upp nya labb, instrument och användare, och ta bort dem som slutar, utan att något går sönder.
- **Frustration:** Att få ändringar via mejl och sedan inte veta om de faktiskt har gjorts rätt.
- **Citat:** "När någon slutar ska kontot stängas samma dag, inte när någon kommer ihåg det."
## Problemet i en mening
Forskare och labbchefer på Mölnlycke kan inte se vem som är utbildad på ett instrument, vad som är trasigt eller hur mycket instrumenten används, eftersom bokningen sköts i ett delat kalkylblad utan regler, vilket leder till att outbildade bokar instrument, att folk bokar trasig utrustning och att ingen kan prioritera vilka instrument som behövs.

##Scope
### Med
- Inloggning med tre roller: forskare, labbchef och admin
- Boka instrument i hela timmar (max 4 h, max 2 veckor framåt), utan överlapp
- Bokning kräver registrerad utbildning på just det instrumentet
- Labbchefens godkännande för instrument som kräver det
- Avbokning fram till starttid, med historik
- Felanmälan som sätter instrumentet "ur drift" direkt; labbchefen tar det i drift igen
- Markering och notis i appen för bokningar på instrument som blivit ur drift
- Labbchefens översikt: bokad tid per instrument och vecka jämfört med tillgänglig tid
- Admin hanterar labb, instrument och användare

### Inte med
- Patienter, sår eller hälsodata
- Bokning av labbänkar eller hela labb
- Automatisk ombokning
- Mätning av faktisk användning (bara bokad tid)
- Koppling till forskningsprojekt
- Planerat underhåll som egen funktion
- Utskrifter och sparade sökningar
