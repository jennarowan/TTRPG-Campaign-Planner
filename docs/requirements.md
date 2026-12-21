## Vision
This web app is for game masters (GMs) running any flavor of table top roleplaying game (TTRPG).  It allows intelligent, expansive campaign planning with TTRPG focused features not found in general use applications.

## Users
MVP: GMs, as a single user application with no login requirements
Stretch goal: GMs and players both, via individual accounts

## Brainstorm
I want places to track and keep notes on at least these items, per campaign:

- Players
- Locations
- NPCs
- Enemies
- Combat Encounters
- Quests
- Plots
- Factions
- Loot
- Session notes

Most, if not all, pages should have a tag system available.  For instance when you fill in an NPC note you should be able to tag it with the location(s) the NPC can be found, so that when the note page for that location is pulled up it automatically includes the NPCs tagged as being there.  You should also be able to tag the NPC as belonging to a faction, being relevant to a quest, etc.  Tagging a loot item with the player who grabbed it should make the item included in the notes for that player, and so on.

Inclusions on other pages should include a link back to the root page.

Each page could also be able to link to files.  For instance the GM should be able to upload a map file and link it to a location so that the map shows on the page for that location.

If player access accounts are implemented, each page should have a feature that allows it to be shared with players (individually or all).  For instance when a player loots an item you could toggle the item's page to be shared so the player can access the full information for the item they just received.

The combat encounters section should allow the GM to plan out fights by adding each enemy and having their relevant information pulled in from the Enemies section.  It would be fantastic if the GM could dynamically alter enemy stats (like health) to fully run combat from the note page for each encounter.

There should be at least a basic keyword search feature.

## Musts
- [ ] Sections and pages for each basic note type listed in the above bullet point list
- [ ] Tags to connect them
- [ ] Links back to the root page when a tag pulls one entity into the page for another
- [ ] Keyword Search
- [ ] Combat encounter pages allow a DM to build combat by copying in core enemy info from the Enemies' pages (to include creating multiple instances of a single creature type)

## Should
- [ ] Allow DMs to run combat dynamically from an encounter's note page by modifying each creature's stats in realtime until all enemies are defeated
- [ ] Contain basic templates when creating new pages based on what type of note is being created (pulled from the entity diagrams)

## Could
- Allow upload of files
- Allow pasting of files from clipboard

## Won't (for now, at least)
- Implement accounts and player views
- Connect to any external resources

## User Stories
