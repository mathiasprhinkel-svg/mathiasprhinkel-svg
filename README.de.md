> **Neuer Artikel:** [Running Qwen4 from UDS7 on a 16 GB GPU](https://threadcore.de/udisco/publicity/running-qwen4-from-uds7-16-gb-gpu.html)
> 26.12.2026, englisch, von Mathias Hinkel, CIER: Ein zuschaltbarer Ringpuffer senkt den höchsten Arbeitssatz des Laders um 89,5 % und behält
> 93,1 % der Erzeugungsgeschwindigkeit. Was das spart und was nicht. Eigene Messungen von ThreadCore auf einem Rechner.

<!-- -->

> **Artikel:** [Can AI model weights be compressed without losing information?](https://buildforpeople.dev/articles/compress-ai-model-weights-without-losing-information)  
> Gastbeitrag auf BuildForPeople (englisch, 24.12.2026) von Mathias Hinkel, CIER, Entwickler von UDiSCo: was verlustfreie Kompression von
> Modellgewichten wirklich spart und wie man eine Kopie Byte für Byte prüft. Die Messwerte sind eigene Messungen von ThreadCore.

# Mathias Hinkel, CIER

**Founder & Head of Research, ThreadCore**<br>
Principal Researcher in Computational Information Efficiency Science (CIES)<br>
Computational Information Efficiency Researcher (CIER)

*Lossless Compression · Artificial Intelligence · Computational Efficiency*

<img src="https://threadcore.de/images/icon.png" alt="ThreadCore logo" width="96" align="right">

Ich bin Geschäftsführer (CEO) von **ThreadCore** in Deutschland. ThreadCore baut lokale, nachprüfbare
Software: verlustfreie, erklärbare Ablage von Daten und Modellen, eine Programmiersprache für Maschinen und **ZENITH**,
das System, in dem unsere digitale Entität **Kai ZENITH** heranwächst. Wir behaupten nur, was gemessen ist, und jede
Zahl nennt ihr Messdatum.

*English version: [README.md](README.md)*

<!-- werte:kopf -->
[![UDiSCo 1.47.3: UDS7 gegen die bekanntesten Packer, Plätze der inoffiziellen Weltrangliste](assets/udisco-de.jpg)](https://threadcore.de/udisco/)

[![UDS7 Model Loader 0.6.0: mehr Leistung aus vorhandener Hardware](assets/uds7-model-loader.jpg)](https://github.com/mathiasprhinkel-svg/uds7-model-loader)
<!-- /werte:kopf -->

## Projekte

| Projekt | Was es ist | Stand |
|---|---|---|
| **UDiSCo** | Universeller Daten- und Informations-Strukturkompressor, verlustfrei, mit dem Dateiformat UDS7 (Universelle Datenstruktur mit 7 Strukturlayern) | **veröffentlicht**, Werkzeug für Windows und Linux |
| **KAIZEN** | Programmiersprache für Maschinen: Programme als KIZ-Bitcode, geprüft auf der Referenz-VM, ins Ziel übersetzt | **veröffentlicht**, SDK unter Apache-2.0 |
| **uds7-model-loader** | Sprachmodelle verlustfrei als UDS7 ablegen und direkt aus den Archiven rechnen | **veröffentlicht** unter Apache-2.0 |
| **ZENITH / Kai ZENITH** | Lokales, vom Owner kontrolliertes System mit prüfbarem Fähigkeiten-Ledger; Heimat der digitalen Entität Kai ZENITH | in Entwicklung, noch nicht veröffentlicht |
| **H2I** | Forschungsprogramm: wie sich eine laufende Inferenz bei unveränderten Gewichten beeinflussen lässt | [Forschungsprogramm](https://github.com/mathiasprhinkel-svg/h2i), erste Pilotversuche gemessen (25./26.12.2026) |
| **L2I** | Language to Intelligence: wie die Struktur einer Sprache Denken, Softwareentwicklung und KI beeinflusst | [Fachartikel und geplanter Versuch](https://github.com/mathiasprhinkel-svg/l2i) |
| **Arcade** | Browserspiele mit eigener Werkzeugkette (InfernoRally, Terp Reactor Defense Protocol, BudCatcher BudStorm Drop Control) | **spielbar** unter threadcore.de/arcade/ |

**UDiSCo:** 19 von 22 realen Testkorpora kleiner als ein lzma-Bündel, 21 von 22 kleiner als bz2, 22 von 22 Rundreisen
bitgleich mit unabhängigem Zweit-Decoder, bester Gewinn +49,1 % gegen lzma (alle 05.11.2026); BF16-Gewichte im Profil
lesezeit 66,9 % der Rohgröße bei 1.020 MB/s mit 8 Fäden (25.11.2026).

<!-- werte:udisco -->
Auf gemischten Alltagsdaten **34 %** kleiner als ZIP und **20 %** kleiner als xz / 7-Zip (UDS7 1.47.1 (27.12.2026)); **6× Platz 1 von 31–32** und **1× Platz 1–2** in unserer inoffiziellen Rangliste gegen veröffentlichte Korpusergebnisse (UDiSCo 1.47.1; [alle Plätze, auch die schwächeren](https://threadcore.de/udisco/#korpusvergleich)). Calgary als Ganzes gepackt: **14,2 %** kleiner als 7-Zip PPMd, Silesia vorläufig Platz 2 hinter 7-Zip ([Messwerte vom 27.12.2026](https://threadcore.de/udisco/#packervergleich)). Werkzeug 1.47.3 vom 01.01.2027.
<!-- /werte:udisco -->

<!-- werte:sdk -->
**KAIZEN:** SDK 0.7.0 vom 23.12.2026, Apache-2.0, ohne Abhängigkeiten außer der Python-Standardbibliothek; Ziele Python, C99 und JavaScript mit 113 von 113 Befehlen gleich der VM, Arduino 113 von 113 (Emulation; Lauf auf einer Platine noch nicht belegt), CUDA 107 von 113 (Lauf auf einer Karte noch nicht belegt).
<!-- /werte:sdk -->

**uds7-model-loader:** ein MoE-Sprachmodell mit 35.951.822.704 Parametern (BF16) in 49 Archiven (47,73 GB), Rundreise
bitgleich (09.12.2026).

<!-- werte:lader -->
**Qwen3.8-27B** Q4_K_M aus UDS7 gegen Ollama, beide mit MTP-Spekulation: **79,6 % / 77,8 %** schneller (beide Reihenfolgen). **Qwen4-35B-A3B** Q4_K_M mit Ringpuffer: **82,72 Token/s** (Median aus 2 Läufen) bei rund 2.462 MiB RAM und 15.464 MiB VRAM. Fassung 0.6.0, gemessen am 29.12.2026 auf einer RTX 5060 Ti 16 GB; Einzelmessungen, keine Zusage für andere Systeme. [Repository](https://github.com/mathiasprhinkel-svg/uds7-model-loader).
<!-- /werte:lader -->

**Neu in 0.5.0:** ein Modell auf mehreren Grafikkarten. Auf zwei RTX 5060 Ti 16 GB war jedes gemessene Modell im Schnitt schneller als mit Ollama
(Token/s, beide Reihenfolgen): Qwen4-35B-A3B Q4_K_M **115,74 / 116,70** gegen 73,45 / 73,29, Qwen3.6-35B-A3B UD-Q3_K_S 106,32 / 107,00 gegen
98,89 / 99,71, BF16 29,26 / 29,49 gegen 24,95 / 24,94. Qwen3.8-27B liegt nur knapp vorn (51,11 / 52,23 gegen 50,56 / 51,48) und nicht bei jeder
Frage. Auf einer Karte ist 0.5.0 so schnell wie 0.4.0. Gemessen am 26.12.2026; [alle Werte](https://github.com/mathiasprhinkel-svg/uds7-model-loader#readme).

Dabei an llama.cpp gemeldet: [Issue #34332](https://github.com/ggml-org/llama.cpp/issues/34332).

## Forschung: H2I und L2I

<p align="center">
  <a href="https://github.com/mathiasprhinkel-svg/h2i"><img src="assets/h2i-shape-ai.jpg" width="38%" alt="H2I Research: How do your words shape AI?"></a>
  <a href="https://github.com/mathiasprhinkel-svg/l2i"><img src="assets/h2i-research.jpg" width="38%" alt="H2I Research: Wenn Sprache unser Denken formt und unser Denken künstliche Intelligenz erschafft, dann ist die Wahl der Sprache bereits eine Entscheidung über die Architektur der Intelligenz."></a>
</p>

**[H2I – How to Influence Inference](https://github.com/mathiasprhinkel-svg/h2i)** untersucht, wie sich eine laufende Inferenz bei unveränderten Gewichten beeinflussen lässt.
Erster Pilotversuch C-01 (25.12.2026, kleiner Transformer mit rund 260.000 Parametern auf einer CPU): Gemeinsam verarbeitete Anfragen änderten die
internen Bewertungen an allen **6.912** verglichenen Positionen um höchstens 0,0000172, das gewählte Token an **keiner**. Verschiedene Begleittexte
gleicher Form ergaben bitgleiche Bewertungen, es gibt also keinen Hinweis auf eine Informationsübertragung zwischen Anfragen.
[Forschungsnotiz (PDF, englisch)](https://github.com/mathiasprhinkel-svg/l2i/blob/main/docs/H2I-Research-Note.pdf) · [Daten und Skripte (ZIP)](https://github.com/mathiasprhinkel-svg/l2i/blob/main/docs/H2I-Versuch-C-01.zip)

Pilotreihen vom 26.12.2026 mit einem kleinen lokalen Testmodell (Qwen2.5-Coder 0.5B, nicht Kai ZENITH): Die Priorisierung gespeicherten Wissens
wählte öfter die passende Quelle (114 statt 94 von 192), die Zahl richtiger Antworten blieb aber gleich, **54 von 192** mit und ohne sie, und zwei
einfachere Kontrollen waren besser. Ein Nutzen ist nicht belegt. [Aufbau, Rohdaten und Grenzen](https://github.com/mathiasprhinkel-svg/h2i/blob/main/docs/08-pilotreihen.md)

**[L2I – Language to Intelligence](https://github.com/mathiasprhinkel-svg/l2i)** fragt, welche Rolle die Sprache selbst beim Denken, Programmieren und Trainieren von Modellen spielt.
Den Anfang macht der Fachartikel [Warum wir auf Deutsch programmieren sollten](https://github.com/mathiasprhinkel-svg/l2i/blob/main/docs/warum-wir-auf-deutsch-programmieren-sollten.md) mit fünf Hypothesen und einem geplanten,
noch nicht durchgeführten Versuch.

## ZENITH und Kai ZENITH

<!-- werte:zenith -->
**ZENITH (in Entwicklung):** 2.055 freigegebene Fähigkeits-IDs im hash-verketteten Ledger, Kettenprüfung PASS; 0 Importe von Telemetrie-, Analytics- oder Cloud-Modell-SDKs im Kern (Quelltextsuche, beides Kern 0.13.8).
<!-- /werte:zenith -->

## Unterstützen oder investieren

Wer die Arbeit unterstützen, Entwicklung sponsern, die Technik prüfen oder über eine Beteiligung sprechen möchte,
erreicht mich über den Kontakt auf der **[UDiSCo-Seite](https://threadcore.de/udisco/)**.

## Links

[threadcore.de](https://threadcore.de) · [UDiSCo](https://threadcore.de/udisco/) · [KAIZEN](https://threadcore.de/kaizen/) ·
[Arcade](https://threadcore.de/arcade/) · [H2I](https://github.com/mathiasprhinkel-svg/h2i) · [L2I](https://github.com/mathiasprhinkel-svg/l2i) · [llama.cpp #34332](https://github.com/ggml-org/llama.cpp/issues/34332)
