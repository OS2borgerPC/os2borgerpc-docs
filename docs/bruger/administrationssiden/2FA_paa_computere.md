---
title: 2FA på computere
parent: "Administrationssiden"
nav_exclude: false
---

Under **2FA på computere** kan man aktivere totrinsbekræftelse (2FA) for superuser-login på OS2borgerPC og OS2borgerPC Kiosk. Når det er aktiveret, skal man bruge en kode fra en authenticator-app på sin telefon, når man logger ind som superuser på en computer.

Siden findes i venstremenuen under **Organisering**, og den fører dig gennem opsætningen i tre trin.

![skærmbillede](/assets/images/2fa-0.png)

## Aktivér totrinsbekræftelse for superuser

### 1. Opret sikkerhedsnøgle og QR
Klik på knappen **Generér sikkerhedsnøgle og QR**. Der oprettes en sikkerhedsnøgle og en tilhørende QR-kode, som bruges i de næste trin.

### 2. Scan QR-koden med din authenticator-app
Scan QR-koden fra trin 1 med en authenticator-app på din telefon. Appen vil herefter generere koder, som skiftes løbende.

Som authenticator-app kan fx bruges:

| App | Platform | Open Source |
|-----|----------|-------------|
| FreeOTP Authenticator | Android, iOS | Ja |
| Aegis Authenticator | Android | Ja |
| Authy | Android, iOS | Nej |
| Microsoft Authenticator | Android, iOS | Nej |
| Google Authenticator | Android, iOS | Nej |

> Vi holder øje om værktøjer er open-source ud af OS2's principper, om at uafhængigøre det digitale samfund, fra private firmaer. Det er stadig jeres valg, hvilke apps/værktøjer i bruger.

### 3. Kør totrinsscriptet med sikkerhedsnøglen
Kopiér sikkerhedsnøglen fra trin 1, og kør scriptet **Totrinsbekræftelse for superuser** med nøglen som inputparameter. Siden indeholder et link til scriptet. Scriptet køres på de computere eller grupper, hvor 2FA skal være aktiveret. Læs mere om [scripts](https://os2borgerpc.github.io/os2borgerpc-docs/docs/bruger/administrationssiden/scripts.html).

Herefter skal man ved superuser-login på computeren indtaste den kode, som authenticator-appen viser.
