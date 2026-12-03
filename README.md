# Kodlix GD70 Hackintosh · macOS Tahoe

EFI OpenCore 1.0.8 per provare l’installer di **macOS Tahoe 26.7.2 (25G332)** sul mini PC Kodlix GD70. Il risultato verificato sul GD70 è l’accesso alle Utility dell’installer con tastiera e mouse USB funzionanti. L’installazione completa, l’Ethernet e l’accelerazione grafica restano da verificare.

## Hardware di riferimento

| Componente | Riferimento |
| --- | --- |
| Mini PC e firmware | Kodlix GD70, scheda Shenzhen Meigao AHBTB, AMI 1.03 |
| CPU | Intel Core i7-12650H, 6 P-core e 4 E-core |
| Grafica integrata | Intel UHD Alder Lake-P GT1, `8086:46A3` rev. 0C |
| USB | Intel XHCI, `8086:51ED` |
| Ethernet | Intel I226‑V, `8086:125C` rev. 04 |
| Disco di destinazione del progetto | Kingston NVMe interno da 1 TB |

## Contenuto della EFI

- [EFI](EFI/) è la cartella da copiare nella partizione EFI di una chiavetta con l’installer completo di Tahoe.
- [config.plist](EFI/OC/config.plist) contiene la mappa USB del GD70 e abilita AppleIGC 1.8.1 con il parametro documentato `e1000=0`. L’iniezione del driver è limitata a Tahoe e versioni successive del kernel.
- [config-senza-ethernet.plist](EFI/OC/config-senza-ethernet.plist) è il profilo che ha raggiunto le Utility con USB funzionante. Per riprodurre quel test, usalo al posto di `config.plist` sulla chiavetta. La mappa USB è la stessa per entrambi i profili.
- [SHA256SUMS](SHA256SUMS) permette di controllare la copia dei file EFI con `shasum -a 256 -c SHA256SUMS` dalla radice del repository.

## Prova dalla chiavetta

1. Crea la chiavetta con l’installer completo di Tahoe 26.7.2. Copia la cartella `EFI` nella partizione EFI della chiavetta.
2. Avvia il GD70 in modalità UEFI con Secure Boot disabilitato. Nel menu di avvio seleziona la chiavetta, quindi **Install macOS Tahoe** nel menu OpenCore.
3. Prova tastiera e mouse USB. Per la versione con AppleIGC, collega il cavo prima dell’avvio e usa `route -n get default` nel Terminale delle Utility per verificare la rotta di rete.
4. In Utility Disco identifica l’NVMe interno da 1 TB per modello e capacità. Se contiene ancora Ubuntu, conserva i dati prima di qualsiasi inizializzazione. Il SATA è escluso da questo progetto.

## Come siamo arrivati qui

Le EFI costruite per il GD70 si fermavano inizialmente a `EXITBS:START`. Dopo alcune modifiche il kernel è arrivato fino alla riga `CoreAnalyticsHub start completed`. Anche il tentativo con Clover ha mostrato la stessa ultima riga, senza un log che confermasse il bootloader utilizzato.

Il primo avvio fino alle Utility è arrivato con **l’intera EFI di installazione del Victus**. La mappa del portatile lasciava fuori diverse porte USB 2.0 del GD70. Abbiamo quindi modificato solo `UTBMap.kext`, abilitando `HS01–HS12` e mantenendo `SS01–SS02` del profilo precedente. Dopo questa modifica, tastiera e mouse hanno funzionato. È una mappa provvisoria da verificare porta per porta.

## Provenienza e crediti

La base è il [profilo di installazione dell’HP Victus 15-fa0xxx al commit d8dd5d59](https://github.com/TrDiTu/Hackintosh-victus-15-fa0xxx-i7-12650H/tree/d8dd5d59f6eefdc461e4fce7b63cfe5737ae2d86/EFI), scelto per CPU, iGPU e controller USB condivisi. Il repository include i componenti usati dal suo profilo di installazione e [WhateverGreen 1.7.1](https://github.com/acidanthera/WhateverGreen/releases/tag/1.7.1), necessario per quel profilo. Le versioni e le fonti originali sono nelle [note dell’autore](https://github.com/TrDiTu/Hackintosh-victus-15-fa0xxx-i7-12650H/blob/d8dd5d59f6eefdc461e4fce7b63cfe5737ae2d86/docs/SOURCES.md). La variante Ethernet usa [AppleIGC 1.8.1 di dr0pmead](https://github.com/dr0pmead/AppleIGC/releases/tag/v1.8.1). I componenti di terzi mantengono le rispettive licenze.

I valori SMBIOS sono segnaposto. Usa identificativi tuoi prima di accedere ai servizi Apple e tienili fuori da Git. Prima di rendere pubblico il repository, verifica le condizioni di ridistribuzione dei singoli componenti inclusi.
