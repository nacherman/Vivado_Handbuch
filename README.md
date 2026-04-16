# AMD Vivado Design Suite — Werkzeugvorstellung

Schulischer Auftrag an der **TBZ** im Fach **Informatik**:
Vorstellung eines Werkzeugs, das für Elektronikerinnen und Elektroniker
relevant ist. Vorgestellt wird die **AMD Vivado Design Suite**, die
professionelle Entwicklungsumgebung für FPGAs und adaptive SoCs
(ehemals Xilinx).

Praxis-Beispiel: ein **PS+PL-Heartbeat** auf dem Zynq-7010-SoM
(`xc7z010clg400-1`). Ein 32-Bit-Zähler in der PL wird vom ARM
Cortex-A9 in der PS einmal pro Sekunde ausgelesen und über UART
am Terminal ausgegeben.

## Downloads

| Dokument | Datei |
|----------|-------|
| Vollständige Dokumentation + Anwenderhandbuch (53 Seiten) | [main.pdf](main.pdf) |
| Begleitfolien (20 Folien, 16:9)                           | [praesentation_vivado.pptx](praesentation_vivado.pptx) |

## Inhalt der Dokumentation

- Was Vivado ist und wozu man es braucht
- Plattform, Editionen, Preise (ML Standard ist kostenlos)
- Vergleich mit Quartus, Radiant und Libero
- Vivado Design Flow: vom VHDL bis zum Bitstream
- Praktisches Beispiel auf dem Zynq-7010, inkl. VHDL- und C-Code
- Routing, Timing-Closure und Optimierungs-Strategien

## Rahmen

- **Schule:** TBZ
- **Fach:** Informatik
- **Autor:** Nils A.
