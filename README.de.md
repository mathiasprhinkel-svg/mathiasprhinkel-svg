> **Artikel:** [Can AI model weights be compressed without losing information?](https://buildforpeople.dev/articles/compress-ai-model-weights-without-losing-information)  
> Gastbeitrag auf BuildForPeople (englisch, 24.12.2026) von Mathias P.R. Hinkel, Entwickler von UDiSCo: was verlustfreie Kompression von
> Modellgewichten wirklich spart und wie man eine Kopie Byte für Byte prüft. Die Messwerte sind eigene Messungen von ThreadCore.

# Mathias P.R. Hinkel · ThreadCore

<img src="https://threadcore.de/images/icon.png" alt="ThreadCore logo" width="96" align="right">

Ich bin Geschäftsführer (CEO) von **ThreadCore** in Deutschland. ThreadCore baut lokale, nachprüfbare
Software: verlustfreie, erklärbare Ablage von Daten und Modellen, eine Programmiersprache für Maschinen und **ZENITH**,
das System, in dem unsere digitale Entität **Kai ZENITH** heranwächst. Wir behaupten nur, was gemessen ist, und jede
Zahl nennt ihr Messdatum.

*English version: [README.md](README.md)*

<!-- werte:kopf -->
[![UDiSCo 1.46.6: UDS7 gegen die bekanntesten Packer, Plätze der inoffiziellen Weltrangliste](assets/udisco-de.jpg)](https://threadcore.de/udisco/)

[![UDS7 Model Loader 0.4.0: mehr Leistung aus vorhandener Hardware](assets/uds7-model-loader.jpg)](https://github.com/mathiasprhinkel-svg/uds7-model-loader)
<!-- /werte:kopf -->

## Projekte

| Projekt | Was es ist | Stand |
|---|---|---|
| **UDiSCo** | Universeller Daten- und Informations-Strukturkompressor, verlustfrei, mit dem Dateiformat UDS7 (Universelle Datenstruktur mit 7 Strukturlayern) | **veröffentlicht**, Werkzeug für Windows und Linux |
| **KAIZEN** | Programmiersprache für Maschinen: Programme als KIZ-Bitcode, geprüft auf der Referenz-VM, ins Ziel übersetzt | **veröffentlicht**, SDK unter Apache-2.0 |
| **uds7-model-loader** | Sprachmodelle verlustfrei als UDS7 ablegen und direkt aus den Archiven rechnen | **veröffentlicht** unter Apache-2.0 |
| **ZENITH / Kai ZENITH** | Lokales, vom Owner kontrolliertes System mit prüfbarem Fähigkeiten-Ledger; Heimat der digitalen Entität Kai ZENITH | in Entwicklung, noch nicht veröffentlicht |
| **H2I** | Forschungsprogramm: wie sich eine laufende Inferenz bei unveränderten Gewichten beeinflussen lässt | [Forschungsprogramm](https://github.com/mathiasprhinkel-svg/h2i), noch keine Messergebnisse |
| **Arcade** | Browserspiele mit eigener Werkzeugkette (InfernoRally, Terp Reactor Defense Protocol, BudCatcher BudStorm Drop Control) | **spielbar** unter threadcore.de/arcade/ |

**UDiSCo:** 19 von 22 realen Testkorpora kleiner als ein lzma-Bündel, 21 von 22 kleiner als bz2, 22 von 22 Rundreisen
bitgleich mit unabhängigem Zweit-Decoder, bester Gewinn +49,1 % gegen lzma (alle 05.11.2026); BF16-Gewichte im Profil
lesezeit 66,9 % der Rohgröße bei 1.020 MB/s mit 8 Fäden (25.11.2026).

<!-- werte:udisco -->
Auf gemischten Alltagsdaten **34 %** kleiner als ZIP und **20 %** kleiner als xz / 7-Zip (UDS7 1.46.5 (23.12.2026)); **5× Platz 1 von 32** und **2× Platz 1–2** in unserer inoffiziellen Rangliste gegen veröffentlichte Korpusergebnisse (UDiSCo 1.46.6; [alle Plätze, auch die schwächeren](https://threadcore.de/udisco/#korpusvergleich)). Calgary als Ganzes gepackt: **14,2 %** kleiner als 7-Zip PPMd, Silesia vorläufig Platz 2 hinter 7-Zip ([Messwerte vom 26.12.2026](https://threadcore.de/udisco/#packervergleich)). Werkzeug 1.46.6 vom 24.12.2026.
<!-- /werte:udisco -->

<!-- werte:sdk -->
**KAIZEN:** SDK 0.7.0 vom 23.12.2026, Apache-2.0, ohne Abhängigkeiten außer der Python-Standardbibliothek; Ziele Python, C99 und JavaScript mit 113 von 113 Befehlen gleich der VM, Arduino 113 von 113 (Emulation; Lauf auf einer Platine noch nicht belegt), CUDA 107 von 113 (Lauf auf einer Karte noch nicht belegt).
<!-- /werte:sdk -->

**uds7-model-loader:** ein MoE-Sprachmodell mit 35.951.822.704 Parametern (BF16) in 49 Archiven (47,73 GB), Rundreise
bitgleich (09.12.2026).

<!-- werte:lader -->
**Qwen3.8-27B** Q4_K_M aus UDS7 gegen Ollama, beide mit MTP-Spekulation: **81,1 % / 80,6 %** schneller (beide Reihenfolgen). **Qwen4-35B-A3B** Q4_K_M mit Ringpuffer: **87,75 Token/s** (Median beider Reihenfolgen) bei rund 2.425 MiB RAM und 15.908 MiB VRAM. Fassung 0.4.0, gemessen am 24.12.2026 auf einer RTX 5060 Ti 16 GB; Einzelmessungen, keine Zusage für andere Systeme. [Repository](https://github.com/mathiasprhinkel-svg/uds7-model-loader).
<!-- /werte:lader -->

Dabei an llama.cpp gemeldet: [Issue #34332](https://github.com/ggml-org/llama.cpp/issues/34332).

<!-- werte:zenith -->
**ZENITH (in Entwicklung):** 2.055 freigegebene Fähigkeits-IDs im hash-verketteten Ledger, Kettenprüfung PASS; 0 Importe von Telemetrie-, Analytics- oder Cloud-Modell-SDKs im Kern (Quelltextsuche, beides Kern 0.13.3).
<!-- /werte:zenith -->

## Unterstützen oder investieren

Wer die Arbeit unterstützen, Entwicklung sponsern, die Technik prüfen oder über eine Beteiligung sprechen möchte,
erreicht mich über den Kontakt auf der **[UDiSCo-Seite](https://threadcore.de/udisco/)**.

## Links

[threadcore.de](https://threadcore.de) · [UDiSCo](https://threadcore.de/udisco/) · [KAIZEN](https://threadcore.de/kaizen/) ·
[Arcade](https://threadcore.de/arcade/) · [H2I](https://github.com/mathiasprhinkel-svg/h2i) · [llama.cpp #34332](https://github.com/ggml-org/llama.cpp/issues/34332)
