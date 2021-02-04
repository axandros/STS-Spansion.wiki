# buttonEffect( int i )
## enum CUR_SCREEN 
Most of the events in the game use an integer to manage which screen of the event is active.  It is easier to read and debug your own code if you use a custom enumerator that displays the name of the screen's content.  -This may be how the events were originally written, but the compiled code got crunched into integers.- Both ints and enums are in the code.
`private enum CUR_SCREEN {INTRO, COMPLETE;}`
## Switch Switch Statement
This function is handled using nested switch statements.  The outer switch statement is dependent on the current screen of the event, with the inner switch statement being determined by the button number passed into the event.
## Moving On
`imageEventText.updateBodyText(DESCRIPTIONS[1]);
this.screenNum = 2;
this.imageEventText.updateDialogOption(0, OPTIONS[2]);`

Clear remaining options can be after the screen options.
`this.imageEventText.clearRemainingOptions();`

## OpenMap
`openMap();`

# Image Event Text
## Tooltips
This is the Accursed Blacksmith's event to show the relic and curse for the second option.
`this.imageEventText.setDialogOption(OPTIONS[1], CardLibrary.getCopy("Pain"), (AbstractRelic)new WarpedTongs());`

# Grid Selection
`AbstractDungeon.gridSelectScreen.open(CardGroup, 1, OPTIONS[3], false, false, false, true);`
## Update
`pickCard` is the boolean that was set to true.

`if (this.pickCard && 
!AbstractDungeon.isScreenUp && 
!AbstractDungeon.gridSelectScreen.selectedCards.isEmpty() )`

You can then get the selected card with 
`AbstractCard c = AbstractDungeon.gridSelectScreen.selectedCards.get(0);`

Alternatively, remove will remove it from the grid pool.
`AbstractCard c = AbstractDungeon.gridSelectScreen.selectedCards.remove(0);`

Make sure to clear the grid when you're done.
`AbstractDungeon.gridSelectScreen.selectedCards.clear()`

# EnterRoom
The `onEnterRoom()` function is usually used to play a sound effect to add atmosphere.

# Ascension Changes
In the constructor, you can do a check for the ascension level and make balance changes.
`AbstractDungeon.ascensionLevel >= 15` 

# Misc Effects
`CardCrawlGame.screenShake.shake(ScreenShake.ShakeIntensity.HIGH, ScreenShake.ShakeDur.SHORT, false);`
`CardCrawlGame.music.playTempBgmInstantly("MINDBLOOM", true);`

# Blocking an option
`this.imageEventText.setDialogOption(OPTIONS[0], !AbstractDungeon.player.hasRelic("Golden Idol"), (AbstractRelic)new BloodyIdol());
} else {
this.imageEventText.setDialogOption(OPTIONS[1], 
!AbstractDungeon.player.hasRelic("Golden Idol"), (AbstractRelic)new BloodyIdol());`

# Going to the boss
`MapRoomNode node;
node = new MapRoomNode(-1, 15);
node.room = (AbstractRoom)new MonsterRoomBoss();
AbstractDungeon.nextRoom = node;
AbstractDungeon.pathX.add(Integer.valueOf(1));
AbstractDungeon.pathY.add(Integer.valueOf(15));`


***
# Cards
## CardGroup
To get a shuffled copy of the player's deck:
`ArrayList<AbstractCard> list = new ArrayList<>;
for (AbstractCard c : AbstractDungeon.player.masterDeck.group) {
list.add(c);
} 
Collections.shuffle(list, new Random(AbstractDungeon.miscRng.randomLong()));`




## Removal
`AbstractDungeon.topLevelEffects.add(new PurgeCardEffect(this.offeredCard, (Settings.WIDTH / 2), (Settings.HEIGHT / 2)));
AbstractDungeon.player.masterDeck.removeCard(this.offeredCard);`
### Getting Removable Cards
`CardGroup.getGroupWithoutBottledCards(AbstractDungeon.player.masterDeck.getPurgeableCards())`
Under normal circumstances, the card needs to be purgeable (not the [Necronomicurse](https://slay-the-spire.fandom.com/wiki/Necronomicurse), [Curse of the Bell](https://slay-the-spire.fandom.com/wiki/Curse_of_the_Bell), or [Ascender's Bane](https://slay-the-spire.fandom.com/wiki/Ascender%27s_Bane) )
and should not be a bottled card.
This all applies to Upgrade and Transforms as well.


## Upgrade
`AbstractCard.Upgrade()`
### Construction
Does the player have a card that can be upgraded?

`AbstractDungeon.player.masterDeck.hasUpgradableCards().booleanValue()`

### Constructing the grid
`AbstractDungeon.gridSelectScreen.open(AbstractDungeon.player.masterDeck.getUpgradableCards(), 1, OPTIONS[3], true, false, false, false);`

### Effects
`AbstractDungeon.effectsQueue.add(new ShowCardBrieflyEffect(card.makeStatEquivalentCopy()));`
`AbstractDungeon.effectList.add(new ShowCardAndObtainEffect((AbstractCard)pain, (Settings.WIDTH / 2), (Settings.HEIGHT / 2)));`
`AbstractDungeon.topLevelEffects.add(new UpgradeShineEffect(Settings.WIDTH / 2.0F, Settings.HEIGHT / 2.0F));`
`CardCrawlGame.sound.play("CARD_EXHAUST");`

## Transform
`AbstractDungeon.player.masterDeck.removeCard(card);
AbstractDungeon.transformCard(card, false, AbstractDungeon.miscRng);`
### Showing it
You can get the new transformed card using `AbstractCard newCard = AbstractDungeon.getTransformedCard();`

## Duplicate
`AbstractCard c = chosenCard.makeStatEquivalentCopy();
c.inBottleFlame = false;
c.inBottleLightning = false;
c.inBottleTornado = false;`

## A Note for Yourself
`CardLibrary.getCard(CardCrawlGame.playerPref.getString("NOTE_CARD", "Iron Wave"));`
`CardCrawlGame.playerPref.getInteger("NOTE_UPGRADE", 0)`
It looks like playerPref.get... takes in the key value and a default to return if the key is null, invalid, or missing.

***

#Relic
##Obtaining
`AbstractDungeon.getCurrRoom().spawnRelicAndObtain((Settings.WIDTH / 2), (Settings.HEIGHT / 2), (AbstractRelic)new WarpedTongs());`
## Random Relic the player has
`ArrayList<AbstractRelic> relics = new ArrayList<>();
relics.addAll(AbstractDungeon.player.relics);
Collections.shuffle(relics, new Random(AbstractDungeon.miscRng.randomLong()));
RandomRelic = relics.get(0);`

#Potions
## Random Potion
To get a random potion to give to the player:
`AbstractPotion randomPotion = PotionHelper.getRandomPotion();`

To get a random potion from the player's inventory:
`AbstractPotion playersPotion = AbstractDungeon.player.getRandomPotion();`

AbstractDungeon.getCurrRoom()).rewards.add(new RewardItem(potion);
AbstractDungeon.combatRewardScreen.open();`

## Rmove Potion
`AbstractDungeon.player.removePotion( potionToRemove );`
You will need to make sure the potion is from the player's inventory.

# HP
`AbstractDungeon.player.heal(amount);
AbstractDungeon.player.damage(new DamageInfo(null, damage));`
## Max HP
`AbstractDungeon.player.increaseMaxHp(amount, false);`
`AbstractDungeon.player.decreaseMaxHealth(amount);`

# Gold
`AbstractDungeon.player.gainGold( amount );
AbstractDungeon.player.loseGold( amount );`
## Effects
`AbstractDungeon.effectList.add(new RainingGoldEffect(goldAmount));`

***
# Fights
`(AbstractDungeon.getCurrRoom()).monsters = MonsterHelper.getEncounter("Gremlin Nob");`

`(AbstractDungeon.getCurrRoom()).eliteTrigger = true;`

## From Image
this.screen = CurScreen.POST_COMBAT;
`(AbstractDungeon.getCurrRoom()).monsters = MonsterHelper.getEncounter("Colosseum Slavers");
(AbstractDungeon.getCurrRoom()).rewards.clear();
(AbstractDungeon.getCurrRoom()).rewardAllowed = false;
enterCombatFromImage();`
