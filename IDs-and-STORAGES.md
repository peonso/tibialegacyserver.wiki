actions/movements folder structure

|- quests
|- rookgaard
	|- quests
|- mainland


1000-1999|aid|act|level doors
2000|aid|act|system.lua
2000-2008|aid|act|vocation doors
--keys start
3001|aid|act|Draconia silver key
3002|aid|act|Draconia silver key
3003|aid|act|Draconia silver key
3004|aid|act|Draconia silver key
3005|aid|act|Draconia silver key
3006|aid|act|Draconia silver key
3007|aid|act|Draconia silver key
3008|aid|act|Draconia silver key
3012|aid|act|Hellgate key
3033|aid|act|
3142|aid|act|
3301|aid|act|
3302|aid|act|
3303|aid|act|
3304|aid|act|
3350|aid|act|
3520|aid|act|
3600|aid|act|
3610|aid|act|
3620|aid|act|
3650|aid|act|
3666|aid|act|
3667|aid|act|
3701|aid|act|
3702?
3800|aid|act|
3801|aid|act|
3802|aid|act|
3899|aid|act|Paradox Tower  key
3940|aid|act|
3950?
3960?
3980|aid|act|
4001|aid|act|
4009|aid|act|
4022|aid|act|
4023|aid|act|
4037|aid|act|
4055|aid|act|
4501|aid|act|
4502|aid|act|
4503|aid|act|
4600|aid|act|Rookgaard academy silver key
4601|aid|act|Bear room cooper key
4603|aid|act|Katana room silver key
5000|aid|act|Wyda silver key
5002|aid|act|Black knight silver key http://www.tibiawiki.com.br/wiki/Key_5002
5010|aid|act|Black Knight silver key
5050|aid|act|Dark Catedral bone key
6010|aid|act|Demon Quest golden key
--keys end

10001|uid|STG|bear room 1
10002|uid|STG|bear room 2
10003|uid|STG|bear room 3
10004|uid|STG|bear room 4
10005|uid|STG|captain iglues 1
10006|uid|STG|captain iglues 2
10007|uid|STG|doublet
10008|uid|STG|dragon
10009|uid|STG|honey flower
10010|uid|STG|katana 1
10011|uid|STG|katana 2
10012|uid|STG|katana 3
10013|uid|STG|minotaur hell 1
10014|uid|STG|minotaur hell 2
10015|uid|STG|minotaur hell 3
10016|uid|STG|present quest
10017|uid|STG|rapier
10018|uid|STG|short sword
10019|uid|STG|banana 1
10020|uid|STG|banana 2
10021|uid|STG|torch

11001|aid|mov|level_bridge.lua
11002|aid|mov|premium_bridge.lua
11003|aid|mov|sword_of_fury.lua
11004|aid|mov|sword_of_fury.lua
11005|aid|act|lever_sewers.lua
11006|aid|act|lever_bear_room.lua
11007|aid|act|lever_wall_1.lua
11008|aid|act|lever_wall_2.lua
11009|aid|act|lever_wall_3.lua
11010|aid|act|lever_wall_4.lua
11011|aid|act|lever_wall_5.lua

20000-24999 mainland uid and storages

25000-29999 mainland actionids
25000 Pick holes
25001 Tombs entrances
25002 Scarab and coins
25003 Postman doors

30020-30100|aid|mov|citizen.lua
30200-30205|STORAGE_BLESSES|functions.lua
31001|STORAGE_DEATH_BAG|give_bag_after_death.lua
31002|STORAGE_REMOVE_BLESSES|removeblesses.lua
31003|STORAGE_PREMIUM_ACCOUNT|login.lua
31004|STORAGE_PROMOTION|login.lua
31005|STORAGE_SERVERRECORD|record.lua
31006|STORAGE_POWERGAMERS|powergamers.lua
31007|STORAGE_ZNOTEAAC|report.lua


##rookgaard
###movements
actionid="50241" script="rookgaard/premiumbridge.lua"
actionid="50240" script="rookgaard/levelbridge.lua"
fromaid="5635" toaid="5636" script="rookgaard/sword_of_fury.lua"


##mainland
###movements
fromaid="50025" toaid="50026" script="others/thaislighthousequest.lua"
actionid="50025" script="others/thaislighthousequest.lua"
actionid="60999" script="others/parchment.lua"
fromaid="50084" toaid="50086" script="others/deeperBanutaShortcutTeleports.lua"
actionid="50022" script="others/waterfallquest.lua"
fromaid="5630" toaid="5631" script="others/ankrahmun/whitepearlquest.lua"
	- Bright Sword Quest
	actionid="5634" script="others/brightswordentrance.lua"
	- Draconia Quest
	actionid="4246" script="quests/draconia/escape.lua"
	fromaid="4247" toaid="4248" script="quests/draconia/fall.lua"
	fromaid="4251" toaid="4252" script="quests/draconia/walls.lua"
	fromaid="4251" toaid="4252" script="quests/draconia/walls.lua"
	actionid="4253" script="quests/draconia/exit.lua"
	- Banshees Quest
	uniqueid="50004" script="quests/the queen of the banshees/theFirstSealFlame.lua"
	uniqueid="50011" script="quests/the queen of the banshees/theSixthSealFlame.lua"
	uniqueid="50012" script="quests/the queen of the banshees/theFifthSealFlame.lua"
	fromaid="50014" toaid="50015" script="quests/the queen of the banshees/theFifthSealPath.lua"
	uniqueid="50013" script="quests/the queen of the banshees/theFourthSealSacrifice.lua"
	uniqueid="50014" script="quests/the queen of the banshees/theFourthSealFlame.lua"
	actionid="50016" script="quests/the queen of the banshees/theThirdSealWarlockTile.lua"
	uniqueid="50020" script="quests/the queen of the banshees/theThirdSealFlame.lua"
	actionid="50017" script="quests/the queen of the banshees/theSecondSealPearl.lua"
	uniqueid="50021" script="quests/the queen of the banshees/theSecondSealFlame.lua"
	uniqueid="50022" script="quests/the queen of the banshees/theLastFlame.lua"
	- The Ape City Quest
	actionid="12124" script="quests/the ape city/Mission4ParchmentDecyphering.lua"
	uniqueid="12129" script="quests/the ape city/Mission9TheDeepestCatacombsteleport1.lua"
	uniqueid="12130" script="quests/the ape city/Mission9TheDeepestCatacombsteleport2.lua"
	-- The Ancient Tombs Quest
	actionid="12101" script="quests/the ancient tombs/peninsulaTombmaze.lua"
	fromuid="3950" touid="3956" script="quests/the ancient tombs/tombTeleports.lua"
	actionid="12108" script="quests/the ancient tombs/tombTeleports.lua"
	actionid="60626" script="quests/the ancient tombs/craftHelmet.lua"
	uniqueid="50135" script="quests/the ancient tombs/enterThalasTeleportSwitchesDone.lua"
	uniqueid="50136" script="quests/the ancient tombs/enterThalasPoisonTile.lua"
	uniqueid="50137" script="quests/the ancient tombs/enterDiprathTeleportSwitchesDone.lua"
	uniqueid="50138" script="quests/the ancient tombs/enterAshmunrahTeleportSwitchesDone.lua"
	fromuid="50139" touid="50146" script="quests/the ancient tombs/stepMorguthisBlueFlames.lua"
	-- Demon Helmet Quest
	actionid="980" script="quests/demon helmet/walls.lua"


## Storages

GlobalStorage = {
	TheAncientTombs = {
		ThalasSwitchesGlobalStorage = 200,
		DiprathSwitchesGlobalStorage = 201,
		AshmunrahSwitchesGlobalStorage = 202
	},
	NaginataStone = 50058,
	SwordOfFury = 5635
}

Storage = {

	ExplorerSociety = {
		QuestLine = 90,
		bansheeDoor = 91,
		bonelordsDoor = 92,
		calassaDoor = 93,
		edronDoor = 94,
		elvenDoor = 95,
		orcDoor = 96,
		urnDoor = 97
	},
	
	TravellingTrader = {
		Mission01 = 101,
		Mission02 = 102,
		Mission03 = 103,
		Mission04 = 104,
		Mission05 = 105,
		Mission06 = 106,
		Mission07 = 107,
		packageDoor = 108
	},
	
	DjinnWar = {
		Faction = {
			Greeting = 50717,
			Marid = 50718,
			Efreet = 50719
		},

		RecievedLamp = 50720,

		-- blue djinn
		MaridFaction = {
			Start = 110,
			Mission01 = 111,
			Mission02 = 112,
			RataMari = 113,
			Mission03 = 114,
			DoorToLamp = 115,
			DoorToEfreetTerritory = 116
		},
		-- green djinn
		EfreetFaction = {
			Start = 120,
			Mission01 = 121,
			Mission02 = 122,
			Mission03 = 123,
			DoorToLamp = 124,
			DoorToMaridTerritory = 125
		}
	},

	TheAncientTombs = {
		DefaultStart = 12100,
		VashresamunInstruments = 12109,
		MorguthisBlueFlameStorage1 = 50214,
		MorguthisBlueFlameStorage2 = 50215,
		MorguthisBlueFlameStorage3 = 50216,
		MorguthisBlueFlameStorage4 = 50217,
		MorguthisBlueFlameStorage5 = 50218,
		MorguthisBlueFlameStorage6 = 50219,
		MorguthisBlueFlameStorage7 = 50220
	},
	
	TheApeCity = {
		Started = 12120,
		Questline = 12121, -- Storage through the Quest
		DworcDoor = 12122,
		ChorDoor = 12123,
		ParchmentDecyphering = 12124,
		FibulaDoor = 12125,
		WitchesCapSpot = 12126,
		CasksDoor = 12127,
		Casks = 12128,
		HolyApeHair = 12129,
		SnakeDestroyer = 12151,
		ShamanOufit = 12152
	},

	postman = {
		Mission01 = 12450,
		Mission02 = 12451,
		Mission03 = 12452,
		Mission04 = 12453,
		Mission05 = 12454,
		Mission06 = 12455,
		Mission07 = 12456,
		Mission08 = 12457,
		Mission09 = 12458,
		Mission10 = 12459,
		Rank = 12460,
		Door = 12461,

		TravelCarlin = 251,
		TravelEdron = 252,
		TravelVenore = 253,
		TravelCormaya = 254
	},

	QueenOfBansheesQuest = {
		FirstSeal = 50013,
		SecondSeal = 50019,
		ThirdSeal = 50018,
		FourthSeal = 50016,
		FifthSeal = 50015,
		SixthSeal = 50014,
		LastSeal = 50021,

		ThirdSealWarlocks = 50017,
		Kiss = 50020
	},

	DeeperBanutaShortcut = 50095,
	AnnihilatorDone = 2215,
	
	QuestChests = {
		DemonHelmetQuestDemonShield = 2212,
		DemonHelmetQuestDemonHelmet = 2213,
		DemonHelmetQuestSteelBoots = 2214,

		-- Custom Quests, currently not using system.lua (aid 2000)
		BlackKnightTreeCrownShield = 490,
		BlackKnightTreeCrownArmor = 491,
		BlackKnightTreeKey = 9196,

		SilverBrooch = 9185,
		FamilyBrooch = 2286,

		DCQGhoul = 9155,

		FirewalkerBoots = 9130,

		DeeperFibulaKey = 9136,

		SixRubiesQuest = 50057,

		ParchmentRoomQuest = 60994,

		OutlawCampKey1 = 3301,
		OutlawCampKey2 = 3302,
		OutlawCampKey3 = 3303,

		DoubletQuest = 64121,
		HoneyFlower = 64131,
		BananaPalm = 64132,

		WhisperMoss = 50033,
		OldParchment = 50034,

	},
	
	SwampDiggingTimeout = 50143,
	HydraEggQuest = 320,
	Dragonfetish = 504,
	EdronRopeQuest = 505,
	GhostShipQuest = 5556,
	OrcKingGreeting = 83,
	MarkwinGreeting = 258,
	SamsOldBackpack = 330,
	wagonTicket = 1131,
	BloodHerbQuest = 50032,
	firstMageWeapon = 50079,
	toOutfoxAFoxQuest = 50135,
	madMageQuest = 50136,
	KawillBlessing = 50139,
	RentedHorseTimer = 50561,
	FountainOfLife = 50572,
	KnightwatchTowerDoor = 9054,

}