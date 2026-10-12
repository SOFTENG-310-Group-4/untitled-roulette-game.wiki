A page on some crucial systems in the project and how to navigate around them.

## Quick Access
- [Betting System](#betting-system-architecture)
- [Cards/Charms System](#cards--charms-architecture)

# Betting System Architecture

This page documents the roulette betting system: how the table is generated, how bets are placed and settled, and how it ties into the wheel/tile system. It's aimed at a developer onboarding onto the project for the first time.

## Table of Contents

- [Package Map](#package-map)
- [Core Concepts](#core-concepts)
- [Class Reference](#class-reference)
- [End-to-End Code Flow](#end-to-end-code-flow)
- [Design Patterns Used](#design-patterns-used)
- [How to Contribute](#how-to-contribute)
- [Gotchas & Footguns](#gotchas--footguns)

## Package Map

All core betting logic lives in `io.wasabi.urg.elements.betting`. Two other packages are tightly coupled to it and worth knowing about up front:

- `io.wasabi.urg.elements.game` — `BettingTable` (owns rendering + bet placement, despite living in the `game` package for historical reasons), `Tile` (a single pocket), `Wheel`, `Ball`.
- `io.wasabi.urg.elements.tiles` — `TileType` and its subclasses (`DefaultTile`, `GoldTile`, `NullTile`, `MetallicTile`, `StripedTile`, `VoidTile`). This is where a tile's actual colour and texture live.
- `io.wasabi.urg.state.RunState` — the single source of truth for the player's chip balance, tile list, and active bets. Survives screen transitions; `BettingTable` does not.

Files in `io.wasabi.urg.elements.betting`:

| File | Role |
|---|---|
| `TableLayoutGenerator.java` | Procedurally builds the entire table layout (grid + every bet zone) from the current tile list. The heart of the system. |
| `TableLayoutConfig.java` | All geometry constants (cell size, strip widths, dozen count, etc.). Nothing is hardcoded elsewhere. |
| `TableGeometry.java` | Pure grid-cell math (`cellX`/`cellY`/`cellRect`) shared between the generator and anything that needs to re-derive a cell's position later. |
| `BettingTableLayout.java` | The immutable output of `TableLayoutGenerator#generate` — every zone, grid position, and the table's bounding rectangle. |
| `BetZone.java` | A single snap-target on the table (a hit region + the tiles it covers). Every bet type is represented uniformly as one of these. |
| `BetType.java` | Enum of bet categories (STRAIGHT, SPLIT, STREET, CORNER, SIX_LINE, COLUMN, DOZEN, RED, BLACK, ODD, EVEN, HIGH, LOW) with payout multipliers. |
| `PocketColor.java` | A single summarising colour (RED/BLACK/GREEN/SPECIAL) for a tile — used only where exactly one answer is needed. |
| `Bet.java` | A single placed wager: a zone + an amount. Computes win/payout. |
| `Chip.java` | A visual chip (denomination, position, optionally linked to a `Bet`). |
| `ChipDenomination.java` | Enum of chip sizes, each a percentage of the player's balance (ONE=1%, FIVE=5%, ... HUNDRED=100%). |
| `ChipDragController.java` | Input-only: translates touch/drag events into calls on `BettingTable`. Contains no state-mutation logic itself. |
| `BetScreenButton.java` | Generic clickable UI button (used for the bet/spin button, not betting-specific logic). |

## Core Concepts

### 1. Procedural, regenerate-from-scratch layout

The table is never incrementally patched. Any time the tile list changes (a roguelike card adds/removes/duplicates a pocket), `BettingTable.rebuildLayout()` calls `TableLayoutGenerator.generate()` again and throws away the old `BettingTableLayout`, producing a brand new one. `TableLayoutGenerator` is pure data-in/data-out — no rendering calls — so it's fully testable without a graphics context.

The grid is horizontal, like a real table: `TableLayoutConfig.ROWS` is fixed at 3, and columns grow sideways as pockets are added. Numbers fill bottom-to-top within a column, then move to the next column right (matching a real table's 1,2,3 / 4,5,6 layout).

### 2. BetZone as the universal abstraction

Every single bet type — straight, split, corner, street, six-line, column, dozen, red/black/odd/even/high/low — is represented as the same `BetZone` shape: a hit polygon, a chip anchor point, a `BetType`, and a list of covered `Tile`s. This means `ChipDragController` and `BettingTable`'s placement logic never special-case bet types; they just hit-test a flat list of zones. Adding a new bet type means adding a new `build*Zones()` method to `TableLayoutGenerator` — nothing downstream needs to change.

### 3. Duplicate-number tiles collapse to one zone

The roguelike layer can add a second physical tile with a number that's already on the wheel (e.g. to bias probability toward it). `TableLayoutGenerator` groups tiles by NUMBER, not by Tile identity (`groupByNumber`), so duplicates share one grid cell and one `BetZone` — but that zone's `getCoveredTiles()` includes every physical tile with that number, so a bet on it wins if the ball lands on ANY of them. Payouts are unaffected (still one bet, one stake, the normal multiplier).

This has a knock-on effect worth knowing: `BettingTable.isOrphaned()` (used when tiles are removed mid-round) checks per-NUMBER survival, not per-tile — losing one duplicate of a number shouldn't invalidate a bet if another tile with that number still exists.

### 4. Reserve, don't deduct — a single settlement point

Placing a bet does **not** deduct chips from `RunState`. `BettingTable.placeBet()` only checks that the new bet's amount fits within `balance - totalCommitted()` (the sum of everything already pending) and adds a `Bet` to `RunState.activeBets`. This keeps chip denominations stable for the whole betting round (a FIVE chip is always 5% of your real balance, not 5% of whatever's left after prior bets).

The only place chips actually change hands is `RunState.resolveActiveBets()`, called after the ball lands: it sums total staked and total payout across every active bet and applies `chips = chips - totalStaked + totalPayout` in one shot. `clearActiveBets()` (the player clearing their own bets before spinning) just clears the list — there's nothing to refund since nothing was deducted.

### 5. Tile colour/texture is polymorphic, not switch-based

A tile's colour and texture are NOT derived from its number. Each `Tile` delegates to a `TileType` (`DefaultTile`, `GoldTile`, `NullTile`, ...), which independently reports:

- `getTexture()` — whatever texture this tile type actually renders with.
- `isRed()` / `isBlack()` / `isGreen()` — independent booleans, not a single enum. A striped tile can be both red AND black; a "special" tile (gold, null, etc.) can be none of the three.

`BettingTable` never contains an `instanceof TileType` chain. It calls `tile.getTexture()` generically to render a straight-bet cell, and `tile.isRed()`/`tile.isBlack()` independently to bucket tiles into the RED/BLACK outside bets. A brand new tile type only needs to override the relevant `TileType` methods — no rendering code elsewhere needs to change.

`PocketColor` (RED/BLACK/GREEN/SPECIAL) is a convenience summary used only where a single answer is required (e.g. "which one texture represents this straight-bet cell"). It is derived FROM the booleans above (`TableLayoutGenerator.getColor(Tile)`), never the other way around, and it is deliberately NOT used for RED/BLACK outside-bet bucketing, since that needs to allow a tile to count as both.

## Class Reference

### TableLayoutGenerator

The core of the system. `generate(List<Tile> tiles, float originX, float originY)` returns a `BettingTableLayout`. Internally:

1. Splits tiles into zero-type and standard, sorts standard ascending by number.
2. Groups by number (`groupByNumber`) — this is where duplicate-number collapsing happens.
3. Assigns each unique number a grid cell (`assignGridPositions`) — fixed 3 rows, columns grow.
4. Builds every zone type in turn: straight, horizontal/vertical splits, streets, corners, six-lines, columns, dozens, outside categories (red/black/odd/even/high/low), and zero zones.
5. Computes the table's overall bounding rectangle.

Two small classification helpers live here too: `isZeroTile(Tile)` (number == 0) and `getColor(Tile)` (see Core Concepts #5 above).

Dozens (`buildDozenZones`) and high/low (inside `buildOutsideCategoryZones`) are both rank-based, not hardcoded to 1-12/13-24/25-36 or 1-18/19-36 — they split the actual current column/number range into `TableLayoutConfig.DOZEN_COUNT` (3) or 2 even groups respectively, so they keep making sense as the roguelike layer changes what numbers exist.

### BettingTableLayout

Immutable snapshot returned by the generator. Holds:

- `Map<Tile, GridPoint2> gridPositions` — every physical tile's cell (duplicates share their number's cell).
- `List<Tile> zeroTiles`, `List<BetZone> betZones`, `Rectangle tableBounds`, plus `columns`/`rows`/`originX`/`originY`.
- `getZonesOfType(BetType)` — the main way callers filter zones (rebuilds a filtered list each call, so callers should call it once per frame and reuse the result rather than call it in a loop).

### BetZone / BetType / Bet

- `BetZone` — hit polygon + covered tiles + chip anchor + `BetType`. See Core Concepts #2.
- `BetType` — enum carrying `payoutMultiplier` (a "total return" multiplier, e.g. STRAIGHT = 36f meaning 36x stake back, not 35x profit) and `requiredPockets` (currently informational only, not enforced anywhere).
- `Bet` — `wins(Tile)` checks zone membership; `payout(Tile)` returns `amount * multiplier` if it wins, else 0.

### Chip / ChipDenomination

`Chip` is purely visual/interactional state: position, denomination, dragging flag, and an optional link to a `Bet` (null while in the tray or mid-drag). `ChipDenomination` values are percentages of balance (ONE=1% ... HUNDRED=100%) — see Core Concepts #4 for why the percentage is always computed against the real balance, not a shrinking one.

### ChipDragController

Pure input translation. `touchDown`/`touchDragged`/`touchUp` convert screen coordinates to world space and call `BettingTable.getTrayChipAt`/`getPlacedChipAt`/`findNearestZone`/`placeBet`/`beginDragFromTray`/`beginDragFromPlaced`/`discardChip`. It holds no betting state itself — every actual mutation happens in `BettingTable`.

### BettingTable (in `io.wasabi.urg.elements.game`)

Owns three things: bet placement/removal, the chip tray, and rendering. Key methods:

- `rebuildLayout()` — regenerates the layout from `RunState.getTiles()`, drops orphaned bets, rebuilds the tray position. Called from the constructor, `setPosition()`, and every `update()` where the tile list has changed.
- `placeBet(BetZone, Chip)` — validates against `balance - totalCommitted()`, creates a `Bet`, links it to the chip.
- `beginDragFromPlaced(Chip)` — picks a placed chip back up, removing its `Bet` (no refund needed, see Core Concepts #4).
- `render()` — draws, in order: straight-zone tile textures (`drawStraightZoneTextures`/`pickStraightZoneTexture`), outside/dozen zone fills, zone labels (numbers + RED/BLACK/EVEN/ODD/range labels), zone outlines, leftover snap-point markers (split/corner/street/six-line/column — these don't have dedicated shapes yet), and finally the chips (tray, placed, dragging).

`pickStraightZoneTexture` implements the duplicate-number texture priority: if any covered tile is "special" (`PocketColor.SPECIAL`), use the LATEST one; otherwise use whichever base colour has the most covered tiles (ties go to whichever colour reaches that count first).

### RunState (betting-relevant parts)

- `chips` — the real balance. Only mutated by `addChips`/`spendChips` (general-purpose) and, for the betting flow specifically, `resolveActiveBets()`.
- `activeBets` — the list of pending `Bet`s. Lives here (not in `BettingTable`) because `BettingTable` is screen-local and gets recreated on screen transitions; bets must outlive that.
- `resolveActiveBets()` — the single settlement point (see Core Concepts #4).
- `clearActiveBets()` — player-initiated clear, no chip movement.

## End-to-End Code Flow

1. **Screen entry** — `BettingScreen` constructs a `BettingTable`, which immediately calls `rebuildLayout()`, reading `RunState.getTiles()` and generating a full `BettingTableLayout`. It also re-creates `Chip` visuals for any bets already in `RunState.activeBets` (surviving a screen transition).
2. **Per-frame** — `BettingTable.update(delta)` checks if the tile list changed since last frame (cheap `equals` comparison) and rebuilds if so; also prunes chip visuals whose `Bet` was removed elsewhere (e.g. by settlement).
3. **Player drags a chip** — `ChipDragController.touchDown` hit-tests the tray/placed chips, `touchDragged` finds the nearest `BetZone` within `TableLayoutConfig.CHIP_SNAP_RADIUS`, `touchUp` calls `BettingTable.placeBet` (or `discardChip` if not over a zone).
4. **placeBet** — computes `amount` from the chip's denomination percentage of the real balance, validates it fits in the unreserved balance, creates a `Bet`, adds it to `RunState.activeBets` and a `Chip` to `BettingTable.placedChips`. No chips are deducted.
5. **Spin** — the player transitions to `GameScreen`; `Ball` physics resolves a winning `Tile`; `RunState.setLastTile()` is set and `resolveActiveBets()` runs, settling every active bet in one shot and clearing the list.
6. **Back to BettingScreen** — a new `BettingTable` is constructed, re-reading whatever's left in `RunState` (should be empty after settlement, or contain a `clearBets()`'d state).

## Design Patterns Used

- **Generate-from-scratch over incremental patching** — `TableLayoutGenerator` never mutates an existing layout; it's always a pure function from the current tile list to a new one. Simpler to reason about at the cost of some redundant object allocation each rebuild (acceptable at this scale).
- **Uniform abstraction to avoid special-casing** — `BetZone` lets every bet type share one code path through input handling and payout math.
- **Delegation over conditionals for extensibility** — `Tile` delegates colour/texture to `TileType`; new tile types are new subclasses, not new `switch`/`instanceof` branches in the rendering code.
- **Single source of truth, screen-local views** — `RunState` owns persistent state (chips, tiles, active bets); `BettingTable` is a disposable, screen-local presentation layer rebuilt from `RunState` each time.
- **Reserve/settle separation** — chip balance mutation is isolated to exactly one method (`resolveActiveBets`), making the "what can go wrong with money" surface area small and auditable.

## How to Contribute

**Adding a new bet type** (e.g. a hypothetical "corner-of-the-board" special bet):
1. Add the enum value + payout multiplier to `BetType`.
2. Add a `build<Name>Zones(...)` method to `TableLayoutGenerator`, following the existing pattern (build a `Polygon` hit area, a chip anchor `Vector2`, and the covered-tiles list), and call it from `generate()`.
3. If it needs a dedicated shape (not just the generic light-grey snap marker), add fill/outline/label handling in `BettingTable.render()`/`drawZoneLabels()` — see how outside/dozen zones do it.
4. Nothing in `ChipDragController` needs to change — it already handles any `BetZone`.

**Adding a new tile type** (e.g. `SilverTile`):
1. Create a class in `io.wasabi.urg.elements.tiles` extending `TileType`.
2. Override whichever of `setColour`/`getTexture`/`isRed`/`isBlack`/`isGreen`/`drawTextures`/`drawOverlay`/`drawOutline`/`onLanded` differ from the default. If the tile's true visual comes from a mesh/overlay rather than the base `texture` field (see `NullTile`/`StripedTile`), make sure to override `getTexture()` too, or the betting table will show the wrong flat colour instead of the real pattern.
3. Nothing in `BettingTable` or `TableLayoutGenerator` needs to change — texture and colour are pulled generically.

**Changing table geometry** (cell size, strip widths, etc.): everything is in `TableLayoutConfig` — never hardcode a magic number elsewhere in `betting`/`BettingTable`.

## Gotchas & Footguns

- **`getZonesOfType`/`outsideCategoryZones` rebuild a filtered list every call.** Call once per frame in `render()` and pass the result around — don't call it inside a loop.
- **`FONT` is a shared static `BitmapFont`** (also used by `Tile` for wheel-pocket numbers). Any scale/colour change made for betting-table text (`drawZoneLabels`) is saved before and restored after — if you add new font tweaks here, follow the same save/restore pattern or you'll corrupt rendering elsewhere in the same frame.
- **`ShapeRenderer`/`SpriteBatch` `begin()`/`end()` should be called once per group of draws, not once per zone.** Calling it per-zone turns a couple of draw calls into dozens and gets worse as the table grows procedurally.
- **`PocketColor` is a summary, not ground truth.** Never use it for RED/BLACK outside-bet membership — always check `tile.isRed()`/`isBlack()` directly, since a tile can belong to both or neither.
- **Duplicate-number zones can have more than one covered tile.** Code that assumes `zone.getCoveredTiles().get(0)` is "the" tile (fine for reading its number/texture, since duplicates share a number) should not assume `size() == 1`.
- **`ROWS` is fixed at 3 and `DOZEN_COUNT` is fixed at 3** — both assume a real-table-shaped layout. If either ever needs to be genuinely variable, `TableLayoutGenerator`'s column-boundary math (`buildDozenZones`, `assignGridPositions`) will need re-deriving, not just the constant changed.
- **There is currently no test suite** for this project (no JUnit dependency, no headless libGDX backend configured). `TableLayoutGenerator` is written to be pure/testable in principle, but `Tile` requires a live Box2D world + GL context to construct, so an isolated unit test would need a headless harness that doesn't exist yet.

# Cards & Charms Architecture
This section documents the system for items in the game, how they work, and how to add more for incoming developers.

## Table of Contents
- [Package Map](#package-map-1)
- [Core Concepts](#core-concepts-1)
- [End-to-end Code Flow](#end-to-end-code-flow-1)
- [How to Contribute](#how-to-contribute-1)

## Package Map

All cards are placed in `io.wasabi.urg.elements.card`, and charms are placed in `io.wasabi.urg.elements.charms`.
- The abstract base class for cards is `Card.java`.
- The abstract base class for charms is `Charm.java`.
All cards and charms extend off their base abstract class, and are placed in the same package.

Both of these packages rely on the following:
- `io.wasabi.urg.state.RunState` for handling events. This is what triggers card effects during the round through `triggerEffects()` and tells charms what tiles are currently selected through `getSelectedTiles()`.
- `io.wasabi.urg.managers.TextureManager` for acquiring textures. Textures placed inside `assets/cards` and `assets/charms` are automatically placed inside of `TextureManager`, and each card and charm automatically tries to map its class name to an asset inside `TextureManager`.
- `io.wasabi.urg.managers.CardInputHandler` and `io.wasabi.urg.managers.CharmInputHandler` to handle player input for these items.

## Core Concepts

### 1. Item abstraction
All cards are treated as `Card` and all charms are treated as `Charm`. 
This allows the other sectors of the game to treat every type of card/charm as one, this allows everything regarding card/charm effects to be triggered in one place. Adding a new type of card trigger only requires changing `triggerEffects()` inside `RunState` and the base `Card` class, with no refactoring required for existing cards.
If a card triggers on a certain condition, all it needs to do is override the equivalent event trigger in the base class.

### 2. Item functionality should never go out of its own class
Functionality should always be encapsulated in its own class. Take Ouroboros for example, it applies visuals to the previously landed tile. It must do this within `Ouroboros.java` and nowhere else. This keeps classes tidy and ensures that the card type is the only point of failure for its own functionality. 
Everything you will need is acquirable through singleton managers and the information that `Card` holds.
The same applies for charms.

## End-to-End Code Flow

### Cards
1. `triggerEffects()` is called, and a list of possible sources are:
- `roundStart` - The round has started
- `roundEnd` - The round has ended through player win
- `beforeSpin` - The ball has begun to spin
- `afterSpin` - The ball has landed on a tile, the tile is stored in `RunState`'s `lastTile`, and can be retrieved through `getLastTile()`.
- `charmConsumed` - A charm has been consumed
- More effects can be added as the project needs.
2. Every owned card by the player will be called with their individual effects, even if the card has an empty function for them.

### Charms
1. (OPTIONAL) The player selects tiles through `GameScreen`'s `handleTileSelectionInput()`.
2. The player clicks and drags the charm through `CharmInputHandler` onto the wheel to consume it.
3. The charm's `consume()` is called, which will call `requirements()`.
4. `consume()`'s effects will only trigger if `requirements()` are met.
- Note that the `requirements()` for the charm activation is completely up to the implementer. Refer to the currently in game charms for more detail.

## How to Contribute
### Making a new Card
Let's make a new card from scratch!
For this example, we'll be replicating the currently in-game "Green Card".

Before we start, we'll have to decide on our class name, so since our card is called Green Card, we'll name it `GreenCard.java` and place it in our `card` folder.

#### Textures
Cards only need one texture of size `48x64`, do your art and **upscale** the image to `96x128`.
Save this image into `assets/cards` with the same name as your class with a `.png` extension, in our case it would be `GreenCard.png`.

#### Setting up the class
Now we can go inside of our newly created `GreenCard.java`, and we want to make it extend the base `Card` abstract class.
Then in our constructor, we can provide the rarity, title and description of our card.
```java
public class GreenCard extends Card {
    public GreenCard() {
        super(Rarity.COMMON);
        tooltip.setTitle("Green Card");
        tooltip.setDescription("[GREEN]Green [BLACK]tiles give [RED]3x [BLACK]payout");
    }
}
```
LibGDX's text supports markup! refer to [their page](https://libgdx.com/wiki/graphics/2d/fonts/color-markup-language) on it for more details.

#### Implementing our card
Since our card affects all green tiles, we should make it modify the payout modifier on every green tile on round start.
So we should override the `roundStartEffect()` function and do our own implementation:
```java
@Override
public void roundStartEffect() {
    triggerDisplay(); // Display the card trigger effect so the user knows this card triggered
    List<Tile> tiles = Roulette.getInstance().getGameScreen().getWheel().getTiles(); // Get the current tiles
    for (Tile tile : tiles) {
        if (tile.getType().isGreen()) { // If it's green...
            tile.setBetMultiplier(tile.getBetMultiplier() * 3f); // Multiply the payout multiplier by 3!
        }
    }
}
```
Now our card's code is done! But that is not all!

#### Adding our card into the card pool
The game uses a card pool to keep track of unowned cards, no duplicates are allowed.
This can be found in `managers/CardPool.java`.
In the constructor function here, we want to add our newly made card into the mix, it is a common card so we will add it to the pool of commons:

``commonCards.add(new GreenCard());``

and we're good!
Now if you go in the game you should be able to see the card in all of its glory (if you manage to find it in the shop, that is)

### Making a new Charm
Let's make a charm from scratch!
We'll replicate the game's red charm for this example, it allows us to select up to 2 tiles and change them to red.

Like the card example, we'll need to make a new class but in the `charms` folder this time, we'll name it `RedCharm.java`.

#### Textures
Unlike cards, charms don't have a set resolution for the initial texture, as long as it is 64x64 it will be fine!
Save the texture with a `.png` extension into `assets/charms` with the same name as your class, so in our case `RedCharm.png`.

#### Setting up the class
Inside of our class, we want to extend `Charm` and override the `consume()` and `requirements()` methods.
In our constructor, we'll call the super constructor and set our charm's title and description using the `Tooltip` inside of it.
```java
public class RedCharm extends Charm {
    public RedCharm() {
        super();
        tooltip.setTitle("Red Charm");
        tooltip.setDescription("Choose up to two tiles, turn them into red tiles.");
    }

    @Override
    public void consume() {
        if (requirements()) {
            super.consume(); // remember to call consume on the super class
        }
    }

    @Override
    public boolean requirements() {
        return true;
    }
}
```
You should end up with something like the above.

#### Implementing consume()
Now we will implement what the charm will do upon consumption.
```java
@Override
public void consume() {
	if (requirements()) {
		super.consume();
		List<Tile> selectedTiles = Roulette.getInstance().getRunState().getSelectedTiles(); // Get the user's selected tiles
		for (Tile tile : selectedTiles) {
			tile.setColor(TileType.TileColour.RED); // Set them to red
		}
		Roulette.getInstance().getRunState().clearSelectedTiles(); // Clear any tiles we have
		removeAndReturnToPool(); // Return the charm into the charm pool (we can't hold duplicates!)
		SoundManager.getInstance().playSound("charmConsume"); // Play the sound consume sound
	}
}
```

#### Implementing requirements()
As for requirements, basically all charms need to check if the wheel is currently in motion.
Then for our case we need to check if at least one tile is selected but not more than 2.
```java
@Override
public boolean requirements() {
	if (Roulette.getInstance().getGameScreen().getWheel().isSpinning()) { // Check if wheel is spinning
		Roulette.getInstance().getGameScreen().addParticle(new FloatingText("You cannot use charms while the wheel is spinning!", getX(), getY(), Color.RED, 1f));
		SoundManager.getInstance().playSound("error");
		return false;
	}

	List<Tile> selectedTiles = Roulette.getInstance().getRunState().getSelectedTiles();
	if (selectedTiles.isEmpty()) { // No tiles selected
		Roulette.getInstance().getGameScreen().addParticle(new FloatingText("Select at least one tile!", getX(), getY(), Color.RED, 1f));
		SoundManager.getInstance().playSound("error");
	} else if (selectedTiles.size() > 2) { // More than 2
		Roulette.getInstance().getGameScreen().addParticle(new FloatingText("You can only select up to two tiles!", getX(), getY(), Color.RED, 1f));
		SoundManager.getInstance().playSound("error");
	} else { // All good!
		return true;
	}
	return false;
}
```
And that should be it for our implementation!

#### Adding to the charm pool
Now we need to add the charm into the pool so that the game can actually put it in the shop.
This is stored in `managers/CharmPool.java` and we want to just add a new entry into the `CHARM_SUPPLIERS` list.
For us we will add in `RedCharm::new`, and that should be all!

Now you should be able to go into the shop and try out the new charm you've made.