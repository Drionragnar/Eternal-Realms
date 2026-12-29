# ETERNAL REALMS – Produktionsbaseline

**Status:** verbindliche technische Leitplanke für den nächsten Vertical Slice  
**Art Direction:** High-quality stylized 3D  
**Kamera:** rotierbare isometrische Kamera (Rechtsmaustaste + Ziehen)  
**Ausrüstung:** vollständig modular, slotbasiert

## 1. Produktionsziel

Der nächste Vertical Slice beweist einen einzigen vollständigen Kern-Loop: Ein humanoider Charakter bewegt sich und kämpft in einer kleinen Waldszene; ein Waldwolf reagiert darauf; ein Ausrüstungsteil kann im Inventar angelegt und abgelegt werden und verändert sichtbar das Aussehen des Charakters.

Die aktuelle Szene bleibt ein technischer Prototyp. Primitive Rüstungsteile und das generische Test-Soldatenmodell sind keine Produktionsassets.

## 2. Laufzeit und Engine

- **Kurzfristig:** Babylon.js + WebGL/WebGPU-fähiger Browser-Renderer, TypeScript als nächster Strukturierungsschritt, glTF 2.0/GLB für Modelle und Animationen.
- **Deployment:** GitHub Pages für spielbare Browser-Builds und frühe Tests.
- **Daten:** getrennte JSON/TypeScript-Definitionen für Klassen, Fähigkeiten, Gegenstände, Gegner und Zonen; keine Itemwerte fest im UI-Code.
- **Backend später:** Authentifizierung, Charakterpersistenz, Inventar/Ökonomie und Multiplayer als getrennte Dienste. Nicht Teil des aktuellen Vertical Slice.
- **Engine-Gate:** Nach dem Charakter-/Rüstungs-Prototyp wird anhand von Modellqualität, Animation, Beleuchtung, Performance und Asset-Workflow entschieden, ob Babylon.js bleibt oder ein Unity-Client nötig wird. Ein Engine-Wechsel wird nicht allein aufgrund einer Stilreferenz beschlossen.

## 3. Asset- und Modellstandard

- Modelle als **GLB/glTF 2.0**, PBR-Materialien, saubere UVs, sinnvolle Polygonbudgets und LODs für spätere größere Szenen.
- Charakter als humanoides, animierbares Basismodell mit konsistentem Skelett, eindeutiger Vorwärtsachse und dokumentierter Einheiten-/Skalierungskonvention.
- Animationen: Idle, Walk, Run, Backward Walk, Dodge, Basic Attack, Heavy Attack, Hit React, Death; später Klassen-/Waffenvarianten.
- Rüstungsteile verwenden dasselbe kompatible Rig/Skelett oder definierte Attachment-Bones. Keine lose über dem Körper schwebenden Boxen.
- Ausrüstung muss an Schultern, Ellenbogen, Handgelenken, Hüfte, Knien und Füßen bei den Kernanimationen sauber sitzen. Clipping ist ein Abnahmekriterium.
- Materialien: Metall, Leder, Stoff und Haut klar unterscheidbar; kontrollierte Roughness/Metallic-Werte; Silhouette und Lesbarkeit haben Vorrang vor unnötigen Details.
- Eigene oder korrekt lizenzierte Assets. Keine extrahierten LoL-/WoW-Modelle, Texturen, Animationen oder proprietären Engine-Bestandteile.

## 4. Charakter- und Ausrüstungssystem

Gameplay-Slots: Kopf, Schultern, Brust, Hände, Hose/Beine, Schuhe, Hals, Ring links, Ring rechts, Schmuck/Juwel, Artefakt sowie Waffe und optional Schild als Hand-Slots. Die genaue Zuordnung von Schuhen/Beinschutz und Schmuck-Untertypen wird in den Itemdaten festgelegt.

Jeder Gegenstand besitzt mindestens:
- stabile ID und Anzeigename
- Slot und erlaubte Klassen/Waffentypen
- Seltenheit
- Werte/Affixe
- Asset-Referenz (Mesh/Material/Variante)
- optional Set-ID und Set-Bonusdefinition

Ausrüsten ist eine Datenoperation: Slotbelegung aktualisieren, passendes Mesh/Material aktivieren, Werte neu berechnen und UI aktualisieren. Inventar und Charakterdarstellung dürfen keine getrennten Wahrheiten führen.

## 5. Kamera und Eingabe

- Isometrische Grundneigung mit begrenzter Zoomdistanz und begrenztem Vertikalwinkel.
- Rechtsmaustaste halten und Maus bewegen: Kamera um den Spieler drehen.
- Linksklick: Ziel auswählen bzw. Interaktion/Angriff, niemals gleichzeitig Kamera drehen.
- WASD: Bewegung relativ zur Kamerarichtung; S: rückwärts gehen.
- Kamera folgt weich dem Spieler, ohne das Ziel aus dem Bild zu verlieren.
- Kamera- und Eingabeparameter zentral konfigurierbar, nicht über verstreute Magic Numbers.

## 6. Qualitäts- und Abnahmekriterien für den nächsten Slice

1. Ein menschlich proportionierter, rigged Charakter ist aus der isometrischen Spielkamera eindeutig als Mensch erkennbar.
2. Idle, Walk, Run, Backward Walk und Heavy Attack laufen ohne sichtbare Sprünge oder starke Verzerrungen.
3. Ein vollständiges Rüstungsset kann slotweise an- und abgelegt werden; jedes Teil sitzt am Körper und folgt dem Rig.
4. Eine Waffe wird am Hand-Bone befestigt und bewegt sich mit einer echten Attack-Animation.
5. Die rechte Maustaste dreht die Kamera; Linksklick bleibt für Ziel/Angriff reserviert.
6. Ein Waldwolf besitzt eine lesbare Lauf-, Angriffs- und Trefferreaktion.
7. Keine Platzhalter-Boxen oder Kugeln werden als finale Rüstung ausgegeben.

## 7. Produktionsreihenfolge

1. Charakter-Rig und Animationen validieren.
2. Attachment-/Skinningsystem für Rüstung und Waffen validieren.
3. Ein vollständiges Starterset mit sechs sichtbaren Rüstungsteilen erstellen/importieren.
4. Inventar mit echtem Equip/Unequip und Datenbindung verbinden.
5. Wuchtschlag mit Animations-Event/Hit-Timing umsetzen.
6. Erst danach weitere Sets, Klassen und Gegnerfamilien skalieren.
