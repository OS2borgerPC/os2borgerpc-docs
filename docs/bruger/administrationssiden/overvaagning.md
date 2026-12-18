---
title: Overvågning
parent: "Administrationssiden"
nav_exclude: false
---

Overvågning kan bruges til at opdage:
- computere der er offline
- sikkerhedshændelser på computere
- låst brugerkonto som følge af sikkerhedshændelse

Overvågning kan sende email-notifikationer, når der indtræffer en hændelse. 

## Under Overvågning i venstremenuen er tre menupunkter:

### Hændelser

Venstremenuens **Hændelser** åbner en kronologisk oversigt over registerede hændelser. I oversigten kan man se, hvad det er for en regel, der har udløst hændelsen og hvilken computer det drejer sig om. Som standard vises alle ikke-løste hændelser med en alvorlighedsgrad over normal. 

Fra oversigten kan man håndtere hændelser. En hændelse har enten status **Ny**, **Tildelt** eller **Løst**. 

Når du markerer en hændelser dukker knappen **Håndter 1 ud af 20 hændelser** op. Ved håndterering ændrer du hændelsens status, tildeler opgaven til en bruger på sitet og tilføjer evt. en note. Flere hændelser kan håndteres på en gang. 


### Overvågningsregler
Under **Overvågningsregler** i venstremenuen kan man se, hvilke sikkerhedsregler og off-line regler, der er aktive på sitet. 
Når man opretter nye regler, vælger man hvilke computere/grupper, der skal overvåges, og hvilke email-adresser der skal notificeres ved en hændelse.

**Off-line regler** bruges til at opdage computere, der er off-line. Det kan skyldes netværksudfald, at der er blevet trykket på tænd/sluk-knappen på computeren eller hardwarefejl. 
På lokationer uden personale opdager man ikke nødvendigvis fejl på skærme og computere, og her er overvågning særlig smart. Der kan sendes email-notifikationer ved off-line hændelser, så man ikke behøver at logge ind i admin-sitet for at opdage hændelsen. Læs om [oprettelse af off-line regler](#opret-og-rediger-off-line-regler).

**Sikkerhedsregler** er baseret på sikkerhedsscripts, som kører på computerne og overvåger deres tilstand. 
Hvert sikkerhedsscript tjekker for noget helt bestemt, f. eks. om der tilsluttes et nyt keyboard til computeren. 
Ud fra kriterierne i den opsatte sikkerhedsregel udløses en sikkerhedshændelse, hvis det som scriptet tjekker for sker. 
Der kan sendes email-notifikationer ved sikkerhedshændelser, så man ikke behøver at logge ind i admin-sitet for at opdage hændelsen.

### Sikkerhedsscripts
Der er pt. tre sikkerhedsscripts indbygget i OS2BorgerPC Admin. Man kan også lokalt tilføje sine egne sikkerhedsscripts, og sikkerhedsscripts afvikles hver gang en computer tjekker ind på admin-sitet.

---

### Detekter nytilsluttet keybord
Nogle kommuner har oplevet at svindlere har tilsluttet keyboards med indbyggede "keyloggers", der opsamler information om tastetryk. 
Det er derfor værd at holde øje med om nye keybords tilsluttes. [Læs mere om sikkerhedsscriptet Detekter nytilsluttet keybord](https://os2borgerpc.os2.eu/docs/scripts/core-scripts/detect_keyboard_event.html)

### Detekter sudo-kørsel
Når man på et Linux-system eksekverer et program med administratorrettigheder, kaldes det en sudo-kørsel. 
Scriptet "Detekter sudo-kørsel" overvåger om nogen *forsøger* at eksekvere et program med administratorrettigheder. Bemærk at sikkerhedshændelsen udløses selvom det ikke lykkedes. 
Dvs. det er selve forsøget, der udløser hændelsen. 

Programmer kan kun eksekveres med administratorrettigheder, hvis man kender password på administratorbrugeren (superuser), og det gør borgerne jo ikke.
Derfor vil hændelsen ofte kunne opstå uden at der rent faktisk er sket et sikkerhedsbrud.
[Læs om sikkerhedsscriptet Detekter sudo-kørsel](https://os2borgerpc.os2.eu/docs/scripts/core-scripts/detect_sudo_event.html)

### Detekter låst Borgerkonto
Overvåger om  Borger-kontoen er blevet låst for login/sat til udløbet.
Scriptet bruges i kombination med fire andre scripts i en samlet arbejdsgang for sikkerhedsstyring.

Bruges sammen med en eller begge af følgende: 
1. "Bloker for login ved USB-event" + "Sæt bruger aktiv efter blokeret login"
2. "OS2borgerPC - Bloker for login ved hård nedlukning" + "Sæt bruger aktiv efter blokeret login"

## Sikkerhedsworkflow omkring USB-events
Nogle kommuner har sikret deres computere fysisk ved at låse dem inde i metal-kabinetter, der gør det fysisk umuligt at isætte USB-sticks eller keybords.
I OS2BorgerPC regi er lavet en produktionstegning til et metalkabinet, som nogle kommuner har valgt at få produceret hos en smed. [Se tegninger til metalkabinet her](https://github.com/OS2borgerPC/Hardware_cabinet "github repository med billeder")

Kan man ikke sikre sine computere fysisk, kan man i stedet implementere en arbejdsgang for at opnå samme sikkerhedsniveau.
1. Når en usb-enhed isættes eller fjernes, blokeres borgerlogin på computeren øjeblikkeligt. Dvs. computeren kan ikke længere bruges og af samme årsag bliver ingen eksponeret for en evt. keylogger der er blevet isat.
2. Nedlåsningen af computeren registreres af sikkerhedsscriptet "Detekter låst brugerkonto" og der oprettes en sikkerhedshændelse, som personalet notificeres om via email.
3. Personale bevæger sig ud til computeren, og sikrer sig at der ikke er tilsluttet uautoriserede USB-enheder til computeren.
4. Personale behandler sikkerhedshændelsen på OS2BorgerPC administrationssiden.
5. Personale kører fra OS2BorgerPC administrationssiden et script på computeren der fjerner låsen, så borgere igen kan benytte den pågældende computer.

Det høje sikkerhedsniveau kan kun opretholdes hvis borgerne ikke har adgang til computerne, når de er slukkede. Er en computer slukket, mens der isættes en USB-enhed, bliver det ikke opdaget.
Af samme grund har off-line reglerne også et sikkerhedsaspekt. Slukker man en PC, ved at tage strømmen, kan der isættes en USB-logger uden at det opdages.





## Opret og rediger off-line regler
I oversigten **Overvågningsregler** vises alle definerede sikkerhedsregler og off-line regler, som der holdes øje med. Du kan redigere en eksisterende off-line regel ved at vælge den i listen. Du kan oprette en ny off-line regel ved at klikke på **Tilføj ny offline-regel** oven over listen. Interfacet for begge operationer har samme form.

En off-line regel har følgende parametre:

- **Navn** (påkrævet): Navnet på den pågældende off-line regel.
- **Overvågningsperiode** (påkrævet): Den periode hvor reglen er aktiv. Det anbefales at vælge denne periode således, at du undgår at modtage notifikationer, når computerne bliver slukket om natten.
- **Maksimal tilladt offline-periode, i minutter** (påkrævet): Den maksimale tidsperiode som en computer kan være offline under overvågningsperioden, før der sendes email-notifikationer. Kan ikke være under 15 minutter.
- **Alvorlighedsgrad** (påkrævet): Vælg mellem Kritisk, Høj og Normal.
- **Beskrivelse** (valgfri): En beskrivelse af den pågældende off-line regel.
- **Overvågede grupper** (valgfri): Grupperne definerer hvilke computere, den aktuelle off-line regel er aktiv for.
- **Modtager(e) af email-advarsel** (valgfri): Hvilke brugere der skal modtage email-notifikationer relateret til denne off-line regel. Bemærk at hvis en overvåget PC tilhører en eller flere grupper med ansvarspersoner, så vil disse ansvarspersoner modtage eventuelle email-notifikationer relateret til den PC i stedet for de modtagere, som er valgt her.

Ændringer i en off-line regel træder ikke i kraft, før du har klikket på **Gem ændringer** i bunden af skærmbilledet. På lignende vis skal du klikke på **Gem ændringer** for at færdiggøre oprettelsen af en ny off-line regel, når du har udfyldt de påkrævede parametre. Du kan verificere, at reglen er blevet oprettet ved at tjekke om den står på listen over overvågede regler.

Når en off-line regel opdager, at en PC har været offline for længe, oprettes der også en hændelse for den PC. Off-line reglerne tjekkes kun hvert tiende minut, så der kan gå op til ti minutter fra en PC overskrider den tilladte offline-periode, til notifikationen sendes. Hvis ingen off-line regler er oprettet, sendes der ingen notifikationer.

## Opret og rediger sikkerhedsregler
Under **Overvågningsregler** kan du oprette en ny sikkerhedsregel ved at klikke på **Tilføj ny sikkerhedsregel** oven over listen. Du kan redigere en eksisterende regel ved at vælge den i listen. Interfacet for begge operationer har samme form.

En sikkerhedsregel har følgende parametre:

- **Navn** (påkrævet): Navnet på den pågældende sikkerhedsregel.
- **Sikkerhedsscript** (påkrævet): Sikkerhedsscriptet afvikles hver gang computeren tjekker ind på admin-sitet.
- **Alvorlighedsgrad** (påkrævet): Vælg mellem Kritisk, Høj og Normal.
- **Beskrivelse** (valgfri): En beskrivende tekst, der indgår i de email-advarsler, der sendes.
- **Overvågede grupper** (valgfri): Grupperne definerer hvilke computere, sikkerhedsreglen er aktiv for.
- **Modtager(e) af email-advarsel** (valgfri): Hvilke brugere der skal modtage en email om hændelser relateret til sikkerhedsreglen. Bemærk at hvis en overvåget PC tilhører en eller flere grupper med ansvarspersoner, så vil disse ansvarspersoner modtage eventuelle email-advarsler relateret til den PC i stedet for de modtagere, som er valgt her.

## Administration af sikkerhedsscripts
Når man klikker på **Sikkerhedsscripts** i venstremenuen, får man vist en liste af sikkerhedsscripts, og til højre for listen vises redigeringsinterfacet. Sikkerhedsscripts holder øje med specielle hændelser, hvorimod almindelige scripts er til enkeltstående handlinger.

Listen er delt op i to dele, som kan skiftes imellem ved at klikke på fanebladene **Lokale scripts** og **Globale scripts** oven over listen. Lokale scripts kan kun bruges på det site, man er under, mens globale scripts kan bruges på alle sites. Globale sikkerhedsscripts kan ikke redigeres.

Man kan søge i listen via søgefeltet og ændre et lokalt scripts navn og beskrivelse samt uploade en ny version af koden under fanen **Kode**. Ændringer træder først i kraft, når du har klikket på **Gem ændringer**.

For at oprette et nyt sikkerhedsscript klikker du på **Tilføj nyt Sikkerhedsscript** oven over listen. Der åbner en dialog, hvor du udfylder navn og beskrivelse og uploader script-koden. Når du klikker på **Opret Sikkerhedsscript**, oprettes scriptet, og du sendes videre til redigeringssiden for det nye script.

### Krav til et sikkerhedsscript
Et sikkerhedsscript har ingen inputparametre og skal følge et bestemt format. Typisk læser scriptet en mængde data fra en logfil, søger efter en hændelse ud fra et eller flere nøgleord og gemmer informationen i formatet:

`hændelsestidspunkt, sikkerhedsregel-id, hændelsesopsummering`

- Hændelsestidspunktet er tidspunktet, hvor hændelsen fandt sted. Det hentes typisk fra logfilen.
- Sikkerhedsregel-id'et er et tal, der kan ses i url'en til redigering af den pågældende sikkerhedsregel. Dit sikkerhedsscript bruges af en sikkerhedsregel, og det er id'et for denne regel, der skal bruges.
- Hændelsesopsummeringen kan være noget, du selv definerer, eller en del af de indsamlede data.

Formatet leveres som et array til modulet `csv_writer` ved at kalde metoden `write`. Et sikkerhedsscript kan være et shell-script eller et python-script.