# Mathias P.R. Hinkel · ThreadCore

<img src="https://threadcore.de/images/icon.png" alt="ThreadCore logo" width="96" align="right">

Ich bin Geschäftsführer (CEO) von **ThreadCore** in Deutschland. ThreadCore baut lokale, nachprüfbare
Software: verlustfreie, erklärbare Ablage von Daten und Modellen, eine Programmiersprache für Maschinen und **ZENITH**,
das System, in dem unsere digitale Entität **Kai ZENITH** heranwächst. Wir behaupten nur, was gemessen ist, und jede
Zahl nennt ihr Messdatum.

*English version: [README.md](README.md)*

## Projekte

| Projekt | Was es ist | Stand |
|---|---|---|
| **UDiSCo** | Universeller Daten- und Informations-Strukturkompressor, verlustfrei, mit dem Dateiformat UDS7 (Universelle Datenstruktur mit 7 Strukturlayern) | **veröffentlicht**, Werkzeug für Windows und Linux |
| **KAIZEN** | Programmiersprache für Maschinen: Programme als KIZ-Bitcode, geprüft auf der Referenz-VM, ins Ziel übersetzt | **veröffentlicht**, SDK unter Apache-2.0 |
| **uds7-model-loader** | Sprachmodelle verlustfrei als UDS7 ablegen und direkt aus den Archiven rechnen | in Entwicklung, noch nicht veröffentlicht |
| **ZENITH / Kai ZENITH** | Lokales, vom Owner kontrolliertes System mit prüfbarem Fähigkeiten-Ledger; Heimat der digitalen Entität Kai ZENITH | in Entwicklung, noch nicht veröffentlicht |
| **Arcade** | Browserspiele mit eigener Werkzeugkette (InfernoRally, Terp Reactor Defense Protocol, BudCatcher BudStorm Drop Control) | **spielbar** unter threadcore.de/arcade/ |

**UDiSCo:** 19 von 22 realen Testkorpora kleiner als ein lzma-Bündel, 21 von 22 kleiner als bz2, 22 von 22 Rundreisen
bitgleich mit unabhängigem Zweit-Decoder, bester Gewinn +49,1 % gegen lzma (alle 05.11.2026); BF16-Gewichte im Profil
lesezeit 66,9 % der Rohgröße bei 1.020 MB/s mit 8 Fäden (25.11.2026). Werkzeug 1.43.13 vom 19.12.2026.

**KAIZEN:** SDK 0.4.0 vom 07.12.2026, Apache-2.0, ohne Abhängigkeiten außer der Python-Standardbibliothek; Ziele Python,
C99 und JavaScript mit 98 von 98 Befehlen gleich der VM (Stand 07.12.2026).

**uds7-model-loader (in Entwicklung):** ein MoE-Sprachmodell mit 35.951.822.704 Parametern (BF16) in 49 Archiven (47,73 GB), Rundreise
bitgleich (09.12.2026); über den eigenen nativen ggml-Host aus UDS7 97,34 gegen 87,82 und 98,20 gegen 88,35 Token/s
gegenüber Ollama mit derselben Quantisierung, also 110,8 % / 111,1 % (warm, beide Reihenfolgen, RTX 5060 Ti, 10.12.2026).
Dabei an llama.cpp gemeldet: [Issue #34332](https://github.com/ggml-org/llama.cpp/issues/34332).

**ZENITH (in Entwicklung):** 2.029 freigegebene Fähigkeits-IDs im hash-verketteten Ledger, Kettenprüfung PASS
(gezählt 11.12.2026); 0 Importe von Telemetrie-, Analytics- oder Cloud-Modell-SDKs im Kern (Quelltextsuche 11.12.2026).

## Unterstützen oder investieren

Wer die Arbeit unterstützen, Entwicklung sponsern, die Technik prüfen oder über eine Beteiligung sprechen möchte,
erreicht mich über den Kontakt auf der **[UDiSCo-Seite](https://threadcore.de/udisco/)**.

## Links

[threadcore.de](https://threadcore.de) · [UDiSCo](https://threadcore.de/udisco/) · [KAIZEN](https://threadcore.de/kaizen/) ·
[Arcade](https://threadcore.de/arcade/) · [llama.cpp #34332](https://github.com/ggml-org/llama.cpp/issues/34332)
