# A1 Release (v1.0.0)
### Tony Dang Tran (mdan759)
- Spin Button: Implemented the roulette wheel spin button with three visual states: ready to spin, unavailable when no bet has been placed, and spin in progress. The button updates dynamically based on the current game state.
- Bull Rush Card: Implemented the Bull Rush card which allowed the player to trigger an additional spin when the ball lands on a "6" tile.
- Free Spin System: Added reusable free-spin functionality to support Bull Rush and future cards or game mechanics that grant additional spins without consuming the player's remaining spins.
- Ticket Display: Added the UI display for the player's current ticket balance.
- Quota Progress Bar: Contributed to the implementation of the quota progress bar, allowing players to visually track their progress toward the current round quota.
- Initial Quota UI: Contributed to the initial design and implementation of the quota-related user interface.
- Used SonarQube and SonarCloud while coding to continuously improve code security. Fixed most of the medium and high issues on SonarCloud
- Refactored AbstractCharm class to fit code convention, settled on Charm class. 
- Created most of the feature requests on the "issues" based on our specifications of A1. 

### Raymond Wang (nway919)
- Roulette wheel: Implemented the roulette wheel's procedural generation.
- Roulette pockets/tiles: Implemented the tiles generation and visualisation.
- Tile types: Implemented the framework for tile modifiers and made some modifiers (Gold, Metallic, Striped)
- Shop: Updated the UI to what it looks like now.
- Tooltips: Implemented the entire tooltips framework.
- Tweens: Implemented the entire tweening library.
- Managers: Implemented managers for Renderers and Fonts.
- Artwork: Some card and tile textures
- Various bug fixes

### Hanxiang Wang (hwan931)
- Created ball: Different states while dropping, uses Box2D physics to collide with frets with delta timing.
- Game Manager refactoring: Moved game manager functionality into Roulette
- Round system: Transitions between gameplay, result screen, shop and back to gameplay
- Round information tracking, boss round tracking.
- Boss System: Boss pool management, boss round setting, base boss class and effects management
- Made two bosses: The Bartender, The Gamer
- Card System: Base card class, card pool, rarity, pricing, visual rendering, effects
- Charm System: Base charm class, charm pool, charm effect management and requirement management
- Item UI Panel: Auto snapping and position UI element for both Cards and Charms
- Round Info Panel: Panel on the left that takes round and run information and displays it
- Win Breakdown Animation: Upon winning shows a visual display of how the players winnings is calculated
- Game Music: Self-made bg track made in FL Studio
- Art: Made simple art for Black Card, Odd Card, Green Card, Extra Change, Extra Credit, Red Card, Even Card, Bull Rush
- SFX: Created sound effects in FL Studio, a mix of modifying samples from Splice and using Synths.
- General bug fixes around all areas of the game
- Added flat bonus mechanics: Goes between getting the winning stake and the payout multiplier.
- Modifications to bet resolution calculations (For adding flat multipliers)
- Floating Text: A temporary particle-like visual display used for showing card triggers and error messages.
- General rebalance of round payouts and card and charm prices.

### Jonathan Wu (jwu867)
- Documentation: Wrote the README, CONTRIBUTING, CODE_OF_CONDUCT, and a large portion of the Wiki pages.
- Betting Screen: Implemented the betting screen, and buttons to jump between the game and betting screen.
- Betting table: Implemented the betting table's procedural generation.
- Chips: Implemented drag and drop logic for chips, and snapping to locations on the grid.
- Payouts: Implemented bet specific payouts and logic handling which chips are placed on which bets.
- Artwork: Chip textures
- Various bug fixes

### Susan Shi (sshi443)
- Charm basic functionality: Implemented inital basic functionality for the charms (i.e. displaying them correctly on the screen and being able to interact with them).
- Charm consumption: Started on the implementation of being able to consume charms. Eventually handed over to Hanxiang to implement.
- UI Overhaul: Reworked the main game screen looked. Created a background for the game and recolored various UI elements. Created the background image for the roulette wheel. Also added a background to the betting screen.
- Game Icon: Created artwork for the game icons.
- Code Review: Reviewed various pull requests. 

### Taiki Yorifuji (tyor819)
* Core Systems: Implemented the game manager, run state, ticket system, and quota progression.
* Cards and Charms: Added various cards, charms, tile effects, and matching artwork.
* Shop: Implemented buying, selling, rerolls, random offers, pricing, and ownership limits.
* UI: Added card indicators and contributed to shop-related UI behaviour.
* Documentation: Added feature request and bug report templates.
* Code Review: Reviewed pull requests and provided feedback.

# A2 Release (v2.0.0)
### Bryan Quach (SimonB-Engineer)
* A2 Refactor: Replaced the string-based values used for the game's lifecycle events with an `EffectType` enum to improve the code's maintainability.
* SonarCloud Integration: Added SonarCloud automatic analysis to the new main repository.
* Snyk Integration: Added Snyk security analysis to the new main repository.
* Main Menu Interface: Created the image for the main menu background and also implemented the button rendering, alongside some interactive states such as hovering, clicking, etc.
* High Score Tracker: Made the game able to track and record a device's high score based on Act and Round reached. Displayed in the main menu.
* In-Game Tutorial: Added an page-based tutorial that covers the game's basic outline and mechanics (e.g., progression, charms, how to bet)
* Refined Quota System: Changed the original fixed-value quota calculator to an algorithm-based one that supports infinite rounds.
* Documentation: Updated the Contributing Guidelines and main editor for the wiki.
* Code Review: Reviewed various pull requests and provided feedback.

### Takahiro Kanaizumi (Takahiro-uni)
* Documentation: Added MIT license to the project.
* Documentation: Updated the README for the project to include more detailed installation instructions, project details and fixed a broken link.
* Added the Taxman boss to the game, which takes a set amount of your chips after each spin. 
* Test coverage for the Taxman boss.
* Victory screen implementation for when the player beats Act 3 Round 5, giving them a choice to progress to endless mode, start a new game or go back to the main menu.
* Reviewed pull requests, providing feedback, bug testing, and playtesting. 



### Mansher Bhullar (MansherB)
* Defeat Screen Revamp: Replaced the placeholder defeat screen with a panel in the game's art style that shows why the run ended, along with the quota, chips, spins left, and the act/round reached. Added a "Play Again" button that starts a fresh run and a "Main Menu" button that resets the run and returns to the main menu.
* Overweight Sticker Card: Implemented the Overweight Sticker card, which doubles the ball's weight when equipped, making it lose speed faster and drop onto the wheel sooner.
* Added a helper class that separates the ball weight maths from the physics so it can be unit tested on its own, alongside test files.
* Documentation: Updated the wiki's workflow page, including the branch naming convention the team follows.
* Code Review: Reviewed pull requests and provided feedback.

### Jeffrey Song (JeefJerky)
* Implemented Gambler's Charm that converts a tile into an evil tile which takes 50% of saved money when landed on but otherwise gives a 25% global payout bonus
* Implemented The House Boss with various abilities and debuffs that acts as the final boss for Act 3 before endless mode.
* Incorporated endless boss and set 1-3 act boss stages.
* Test coverage for The House boss and Gambler's Charm.
* Bug fix for Golden Ticket Card textures.
* Performed various pull requests and reviews.

### Tevita 'Akau'ola (taka052)
* Implemented the Icy Charm that reduces the friction done to the ball when spinning.
* Implemented the Overstock Charm that increases the amount of card and charm offers given in the next shop.
* Added test coverage for the additional charms.
* Improvement of maintainability through the refactoring.
* Given feedback, and or approved of pull requests.

### Wayne Tian (WayneTian0929)
* Implemented the Paper Charm mechanic that converts a tile into a paper tile that grants an additional 100 chips and breaks when scored.
* Implemented the Sledgehammer Charm mechanic that permanently destroys a tile on the wheel.
* Added test coverage for the new charm systems.
* Refactored code to reduce duplication and improved maintainability.
* Fixed UI polish issues and bugs such as tooltip sizing and duplicate showings.
* Updated tile number styling for improved readability on numbers.
* Provided constructive feedback and reviews over pull requests.