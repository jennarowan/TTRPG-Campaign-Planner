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
- [ ] Separate sections for each campaign, with subsections and pages for each basic note type listed in the above bullet point list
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
- Allow GM to create custom fields on any database entity

## Won't (for now, at least)
- Implement accounts and player views
- Connect to any external resources

## User Stories

### Basic Campaign Creation
I need to be able to create unique campaigns full of sections and subpages across all categories relevant to a TTRPG.

Given I am on the root page

When I enter the name and description of a new campaign

Then it should appear in my list
  And it should have subheadings for various note types (characters, locations, quests, etc...)
  And all data should be persistent in a database

### Tag System
I need to be able to apply tags to any given entity that pull them into the pages they're tagged for.

Given I am on the page for a specific entity

When I apply a tag representing a different entity

Then the first entity should be pulled into the page for the tagged entity

### Links Between Tagged Items
I need to be able to click on a tagged entity and be taken to the page for that entity.

Given I am on the page for a specific entity

When I click on a separate entity that has been tagged to appear on the page of the entity I am on

Then I should be taken to the page for the entity I clicked on

### Keyword Search
I need to be able to search for something and have all pages containing that keyword appear.

Given I am on a page containing a search interface

When I enter a term to be searched

Then I should be given a list of all pages that contain that term

### Combat encounters
I need to be able to create combat encounters with critical information on all relevant creatures and items.

Given I am on the page for creating a combat encounter

When I add a specific entity (like a goblin)
  And that entity has a page of information in the relevant section (i.e. it exists in the underlying database)

Then relevant information for that entity should be pulled into the encounter page

## Data Model Sketch
```mermaid
erDiagram
	direction TB
	CAMPAIGN {
		string name PK
		string description
	}

	NPC {
		string name PK
		string race
		string class
		int age
		string location
		string description
        string notes
        string campaign FK
	}

	SESSION {
        int number PK
		date date
		string notes
        string campaign FK
	}

	LOCATION {
		string name PK
		string description
        string notes
        string campaign FK
	}

	PLAYER {
		string name PK
		string race
		string class
		int age
		string description
        string notes
        string campaign FK
	}

	ENEMY {
		string name PK
		string race
		string class
		int age
		string description
        string notes
        string[] campaigns FK
	}

	COMBAT {
		string name PK
		string description
        string notes
        string campaign FK
	}

	QUEST {
		string name PK
		string description
        string notes
        string campaign FK
	}

	PLOT {
		string name PK
		string description
        string notes
        string campaign FK
	}

	FACTION {
		string name PK
		string description
        string notes
        string campaign FK
	}

	ITEM {
		string name PK
		string description
        string notes
        string[] campaigns FK
	}

	CAMPAIGN||--o{SESSION:"has"
	CAMPAIGN||--o{NPC:"has"
	CAMPAIGN||--o{LOCATION:"has"

	NPC}o--o{LOCATION:"appears at"
    NPC||--o{ITEM:"has"

	SESSION}o--o{NPC:"features"
	SESSION}o--o{LOCATION:"takes place at"
```
