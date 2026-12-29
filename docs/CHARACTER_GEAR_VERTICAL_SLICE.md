# Vertical Slice: Charakter- und Ausrüstungspipeline

## Ziel dieses Entwicklungsschritts

Die bisherige Platzhalterdarstellung wird durch eine belastbare Pipeline für einen humanoiden Charakter und echte, austauschbare Ausrüstung ersetzt. Das Ergebnis ist noch kein vollständiges Spiel, sondern ein visueller und technischer Qualitätsnachweis.

## Umfang

### Charakter
- Ein neutraler, menschlich proportionierter Fantasy-Krieger als Basismodell.
- Ein Rig mit klar benannten Bones und stabiler Root-/Forward-Ausrichtung.
- Animationen: Idle, Walk, Run, Backward Walk, Dodge, Basic Attack, Heavy Attack, Hit React.
- Keine fest eingebaute Rüstung am Basismodell; Startzustand in Unterkleidung.

### Erstes Ausrüstungsset
- Helm
- Schultern (links/rechts als ein Slot)
- Brustplatte
- Handschuhe
- Hose/Beinschutz
- Stiefel
- Einhändiges Schwert

Jedes Teil ist ein eigenständiges GLB-Mesh bzw. eine klar getrennte Mesh-Komponente und wird am passenden Skelett/Bone befestigt. Rüstungsteile dürfen nicht bloß als Primitive über den Körper gelegt werden.

### Datenstruktur (Zielschema)

```ts
type EquipmentSlot =
  | "head" | "shoulders" | "chest" | "hands" | "legs" | "feet"
  | "neck" | "ring-left" | "ring-right" | "jewel" | "artifact"
  | "main-hand" | "off-hand";

interface ItemDefinition {
  id: string;
  name: string;
  slot: EquipmentSlot;
  rarity: "common" | "uncommon" | "rare" | "epic" | "legendary" | "mythic";
  asset: {
    mesh: string;
    materialVariant?: string;
    attachment?: string;
  };
  stats: Record<string, number>;
  setId?: string;
}
```

Die Datenstruktur ist ein Zielvertrag; sie wird beim Umstieg auf TypeScript in typisierte Module überführt.

## Technische Umsetzung

1. Ein einziges Charaktermodell als Referenzrig importieren.
2. Beim Import Skelett, AnimationGroups, Mesh-Namen und Attachment-Bones prüfen und protokollieren.
3. Rüstungsteile laden und an das identische Rig binden (bevorzugt Skinned Mesh mit kompatiblen Bone-Indizes; alternativ definierte Attachment-Bones für starre Teile).
4. Ausrüstungszustand als Datenobjekt verwalten; UI-Buttons ändern nur den Slotzustand.
5. Beim Equip/Unequip nur das betroffene Mesh/Material wechseln, nicht den Charakter neu erzeugen.
6. Kamera- und Combat-Tests mit dem vollständigen Set durchführen.

## Abnahme / Definition of Done

- Basismodell ohne Rüstung ist sichtbar und wirkt menschlich, nicht wie eine Ansammlung geometrischer Platzhalter.
- Jedes der sechs Rüstungsteile lässt sich einzeln an- und ablegen.
- Alle Teile bleiben während Idle, Walk, Run und Wuchtschlag korrekt am Körper.
- Schwert ist an der Waffenhand befestigt und folgt der Attack-Animation.
- Keine Mesh-Lücken, schwebenden Teile oder groben Durchdringungen in den Testanimationen.
- Bei fehlendem Asset erscheint ein klarer Ladefehler/Placeholder-Hinweis, kein stiller falscher Equip-Zustand.

## Bewusste Nicht-Ziele

- Noch keine hunderten Items.
- Noch keine vollständige Klassen-/Talentlogik.
- Noch kein Multiplayer, Backend oder Auktionshaus.
- Noch keine endgültige Entscheidung für Unity vs. Babylon.js; diese folgt nach dem Asset-/Animations-Prototyp.
