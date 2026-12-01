# Ringworks 1.0.1 verification

Minecraft Java Edition 1.21.1 with Java 21. The production JAR declares NeoForge 21.1.252 through the 21.1.x series. This report covers the Ringworks-only test installation.

## Playtest notes

| Note | Change and evidence |
| --- | --- |
| 1. Cowbell pitch | Used the Bell Tuner in survival on an equipped cow. Applied 85% pitch and disabled movement ringing. The server reported both settings on the cow. |
| 2. Handbell jumps into camera | Replaced the horn use pose. A recorded first-person ring stayed in the lower-right part of the screen. |
| 3. Handbell does not shake | The first-person recording shows the shake. The second client showed the arm movement and the Handbell subtitle on the same use. |
| 4. Horse bell pitch | Used the Bell Tuner in survival on an equipped horse. Applied 123% pitch and checked the saved server value. |
| 5. Mounted horse is silent | Rode the equipped horse on a dedicated server. The observer saw the rider and received the jingle sound event while the horse moved. The idle baseline had no jingle event. |
| 6. Cowbell floats | Added a neck strap, buckle and hanger. Reviewed the equipped cow and mooshroom in-game. |
| 7. Jingle Bells model and placement | Rebuilt the model around a leather strap with five individually shaped brass bells. Viewed the equipped horse, donkey and mule in-game. |
| 8. Jingle Bells neck wrap | Built a closed collar with separate front, side and rear strap sections, fitted to the vanilla mount neck. Reviewed the collar on the vanilla mount models. |
| 9. Pixel-built models | Added stepped casting tiers, layered rims, end grain, seams and hardware. Reviewed the revised item silhouettes in the running game. |
| 10. Wind Chimes and Alarm Bell as references | Carried their readable silhouettes, distinct mounts and material separation across the lineup. Reviewed both in their placed state. |
| 11. Whole-set polish | Updated the nine bells and Bell Tuner. Viewed all ten in the creative tab, hotbar, held states, dropped item display and item frames. Reviewed all five placeable bells at their mounts. |
| 12. Doorbell cord | Split the cord and grip into moving parts. Footage of a redstone activation shows the cord stretch from its fixed top anchor as the grip lowers and the shell reacts. |
| 13. Bell Tuner orientation | Turned the fork forward in both hands and updated the display angles. Viewed it held in first and third person, in the creative tab, dropped and framed. |
| 14. Doorbell, Alarm Bell and Jingle Bells item faces | Updated item display transforms. Viewed the front-facing creative and hotbar icons, both held perspectives and the item frames. Checked the recipe-book search results and dropped items through normal rotation. |
| 15. Large and Small Livestock Bells | Added separate items, recipes, sound profiles and fits. Tuned a sheep to 137% pitch and 68% volume in survival. The Large item keeps the previous registry ID, and legacy equipment resolves to the corresponding size by species. Checked the final Small Bell fit on both sheep and goats. |
| 16. More Jingle Bells mounts | Supported and visually checked domestic horses, donkeys and mules. Pigs and llamas are outside the fitted collar roster. |
| 17. Full ring before retrigger | Applies the last strike's duration at the selected pitch across placed-bell trigger paths. The GameTest rejected early redstone and manual requests during a 75% pitch multi-strike sequence and accepted a new redstone edge after the tail. |

## Verification

- Ran the Gradle build and all 12 NeoForge GameTests, including ring lockout, redstone output, link cycles, support and drops, alarm detection, schedules, wearable equipment and settings serialization, and the settlement load fixture.
- Ran the production JAR on a dedicated NeoForge 21.1.252 server with two clients. Ringworks was the only installed mod. Verified survival tuning for the sheep, cow and horse, mounted jingling on the observer, and the shared Handbell animation and sound event.
- Stopped and restarted the NeoForge 21.1.252 dedicated server, then reloaded the animal chunks. The sheep retained 137% pitch and 68% volume, the cow retained 85% pitch and movement ringing off, and the horse retained 123% pitch and movement ringing on. The production JAR also reached ready state in a NeoForge 21.1.268 dedicated server. The two-client gameplay checks used 21.1.252.
- Loaded a copied test world in single-player on 21.1.252. Reopened the sheep's tuner menu and rang the Handbell. The menu showed the saved settings and the client showed the Handbell subtitle.
- Validated 10 item models, 10 recipes, 5 block loot tables, 9 sound events and 18 mono Ogg Vorbis clips. The JAR excludes the development test fixture.
- Sound verification used in-game subtitles and sound assets. Final listening approval for tone, loudness and herd balance remains open.
- Visual sign-off remains open for the final art style, every moving pose of each age and species, left-handed poses throughout the lineup, and mob models replaced by resource packs. The screenshots show vanilla models and a selection of normal gameplay views.

## Multiplayer installation

Install the same Ringworks version on the server and each client and select the NeoForge build required by that server. Ringworks has no additional mod dependencies. A modded server can still require its full pack, including any separate networked mods it uses.
