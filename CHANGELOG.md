# Ändringslogg

Alla viktiga ändringar i Laddkollen dokumenteras här.
Formatet följer [Keep a Changelog](https://keepachangelog.com/sv/1.1.0/)
och versionerna följer [Semantisk versionering](https://semver.org/lang/sv/).

## [1.8.0] – 2026-12-02
### Tillagt
- Ny inställning "Publikt pris (kr/kWh)" under Bilens inställningar, förval 4,00 (kommunens laddare vid Torget).
- Fet röd vågrät linje i diagrammet "Laddpris – 48 timmar" vid det publika priset, med etikett.
  Staplar över linjen visar när det är billigare att ladda publikt.
- "Publikt pris" i diagrammets förklaring. Lämnas fältet tomt visas ingen linje.

## [1.7.0] – 2026-12-01
### Tillagt
- Ny inställning "Förbrukning" under Bilens inställningar: 1,6 / 1,8 / 2,0 / 2,2 kWh/mil (förval 2,0).
- Kostnad per mil (kr/mil, 1 decimal) visas vid billigaste start, vid start nu och vid vald starttid.
  Beräknas som laddningens kostnad delat med antal mil den räcker, så laddförlusten (9 %) ingår.

## [1.6.0] – 2026-11-28
### Ändrat
- Prisrutan i diagrammet ligger nu fast i en egen rad ovanför diagrammet, till höger, och täcker aldrig staplarna.
- En mörk lodrät linje följer fingret och visar vilken stapel som är vald.
- Kort tips ovanför diagrammet när ingen stapel är vald.

## [1.5.0] – 2026-11-27
### Tillagt
- Dagval "Idag / I morgon" med veckodag och datum ovanför klockslaget.
- Orange markering av klockslaget och texten när starten är i morgon.
- Minuter i 5-minuterssteg i stället för kvartar.

### Rättat
- "Välj billigaste starttid" satte bara klockslaget. Om billigaste start var i morgon kväll
  tolkades tiden som idag, med fel kostnad som följd. Nu sätts även rätt dag.
- Billigaste start avrundas till närmaste 5 minuter (tidigare kvart), så kostnaden ligger närmare den beräknade.

## [1.4.0] – 2026-11-21
### Tillagt
- Stöd för flera laddplatser med egen prisformel: Herrgårdsbacken (BRF) och Carintorpet (Mälarenergi).
- Platsen kan skickas med i länken: `&plats=carintorpet` eller `&plats=herrgardsbacken`.
- Platsväljare högst upp. Privata platser visas bara i en mobil där de låsts upp via länken, aldrig för grannarna.

### Ändrat
- Prisbeskrivningen längst ner och underrubriken följer vald plats.

## [1.3.0] – 2026-11-21
### Tillagt
- Laddkollen kan ta emot värden i länken: `?soc=80&target=100&battery=74&power=11`.
  Home Assistant kan då öppna Laddkollen med bilens aktuella laddnivå redan ifylld.
- Kort rad som visar att laddnivån kommer från bilen via Home Assistant.
- Önskad laddnivå och laddeffekt som saknas i listorna läggs till automatiskt när de kommer via länken.

## [1.2.2] – 2026-11-20
### Rättat
- Ikonen: bilen pekar nu åt höger så att det verkligen är höger sida som syns, med laddsladden på höger bakskärm.

## [1.2.1] – 2026-11-20
### Ändrat
- Ikonen: bilen visas från höger sida och laddsladden sitter på höger bakskärm, som på en Ioniq 5.

## [1.2.0] – 2026-11-20
### Tillagt
- Egen app-ikon på temat "Jag gör det med sladd": en elbil som sladdar med laddsladden som sladdmärke.
- Webbappsmanifest, så att Laddkollen kan installeras på hemskärmen och öppnas som en egen app utan adressfält.
- Färska priser hämtas automatiskt när appen öppnas igen.

## [1.1.0] – 2026-11-19
### Tillagt
- Informationsruta med klockslag och kr/kWh vid tryck på staplarna i diagrammet (fungerar i mobil och på dator).
- Versionsnummer längst ner på sidan, med länk till denna ändringslogg.

## [1.0.0] – 2026-11-19
### Tillagt
- Första publicerade versionen på GitHub Pages.
- Billigaste laddstart, kostnad vid vald start, kostnad vid start nu, besparing genom att vänta och möjlig besparing totalt.
- 48-timmarsdiagram över laddpriset med billigaste laddperioden markerad.
- Spotpriser för SE3 från Elpriset just nu.se, med val mellan tim- och kvartspriser.
- Inställningar sparas lokalt i användarens egen mobil.

### Ändrat
- Batteristorlek och laddeffekt flyttade sist på sidan.
- Kostnad vid billigaste start visas i fetstil.
