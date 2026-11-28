# God's Eye View

A browser globe that shows live public data (aircraft, ships, satellites, earthquakes, traffic, public cameras) with voice control. Each term below is defined once, from the documents named in its entry.

## Language

**Director**:
The scene playback system: ordered shot execution, authored timing and playback clocks, separate from the scene editor and application rendering (`docs/DIRECTOR.md`).
_Avoid_: player, timeline

**Scene document**:
The UTF-8 JSON project that Scenes exports and imports; version 5 is the write format (`docs/SCENE-DOCUMENT.md`).
_Avoid_: project file, save file

**Data pack**:
A version-1 manifest a scene declares and a shot selects by ID; it names a source and a placement, and carries no script, header or key (`docs/DIRECTOR-DATA-PACKS.md`).
_Avoid_: plugin, add-on

**Share link**:
A link that restores a view: camera, followed object, visual style, data layers and panel layout. It has a long form and a short form (`docs/SHARE-LINK-FORMAT.md`).
_Avoid_: permalink, bookmark

**Infrastructure layer**:
A map layer made by `createInfrastructureLayers` (datacenters, dams) from bundled public datasets (`docs/INFRASTRUCTURE-LAYERS.md`).
_Avoid_: overlay

**Panel surface**:
The opt-in visual surface that new rail panels use, from shared CSS tokens (`docs/panel-surfaces.md`).
_Avoid_: card, widget
