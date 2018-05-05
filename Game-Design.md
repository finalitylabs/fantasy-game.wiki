**Name: **Undecided

**Requirements:**

* Resource building of ERC20 fungible token - reference:https://ethergoo.io

* A DCL integration on LAND parcels for contested battle area (We will design this in a similar way as Genesis City)

* Cost Effective - (Plasma and State-Channels)

* Turn-based combat

* Limited real-time disputable interaction (limited by Plasma judge gas limit on Turing complete game logic)

* Under Consideration: mined creatures/items ERC721 (Mining protocol for discovering new units/items) reference:[https://mooncatrescue.com](https://mooncatrescue.com)

**Genre:**

* (Medieval Fantasy) Empire-building economy game

* Metaverse game

**Tech Stack:**

* JS/TS

* Solidity

* Generalized State Channels - [https://github.com/finalitylabs/general-state-channels](https://github.com/finalitylabs/general-state-channels)

* Plasma - Coming soon

* HTML5 / React / game state system

* … 

**Abstract:**

PLACEHOLDER is an expansive world where gamers will build a decentralized economy, discover rare units/items, and battle for control of strongholds and resources…. 

**Story:**

See [Story page](Story) that covers story and who the player is

**Game Mechanics:**

**_Grid System_**

We are mapping (x,y) positional coordinates to units. 

**_Build System_**

Once the player buys a building, they can place it on a map grid. There is no strategic reason for placement other than visual appeal [for MVP].

Possibly player base attacks can cause buildings to require repair before resuming their purpose.

**_Battle System_**

**Mass unit resource battles (non-interactive):**

Buying and finding military units increases two global stats of the players, attack points AP and defense points DP.  Ethergoo handles units with arrays like *unitInfo[5] = Unit(5, 500, 250, 0, 20, 0, 0, 0, true); *while we are going to explore the option of tradable units. We will likely have base units as arrays of packed bytes and rare units as 721 objects. Mining units must provide the vok resources needed to fuel battle campaigns. Vok will need to be burned to amass and move armies into attacking positions against enemy strongholds.

Each mass unit combat results in one of three outcomes:

* Attacker Wins - In this case the attacker will take over or pillage the targets resources

* Defender Wins - Attacker loses all attacking units

* Draw - Both parties lose units 

Attacking and defending units are destroyed during the battle, so great care must be taken when deciding to attack another player. The winner is the one with units left after calculations have been conducted.

*Combat Example:*

Alice attacks Bob - Alice has amassed an army of variable units with a collective AP of 100. Bob has set an army with a collective DP of 90 to defend a resource outpost.  She calculates that she has enough AP, but will suffer heavy losses. Alice spends the necessary Vok to move her army within attack position. She will call the attack function and reduce Bob’s army to nothing, and reduce her own to 10% of what it was before attacking. The remaining troops that Alice have are now defending the resource outpost and she may now position her mining units there.

**Turn-style hero keep battles (interactive):**

Keeps allow players to build more units in parallel like having multiple bases of operation. Once a keeps mass units battle has been lost, the attackers may then initiate a hero battle that will decide whether or not the attackers will take over the defenders keep. These heroes will fight 1v1 turn-based battles until this first heroes HP reduces to 0 hit points declaring them the loser of the battle. The attacker must wait a certain amount of time for their opponent to come online and interactive battle to defend the keep. 

**_Resource Mining_**

Players start off with a basic amount of units that mine a power resource called vok. Vok is used to buy more mining units, mining unit upgrades, attack and defense units, keep upgrades, and movement cost. Vok will be a mintable token that inflates and deflates. 

Idea: could what the Vok mine be represented visually in the game grid? For example, there’s a huge crack in the earth that the Vok climb down to gather energy and return to the surface with its bounty.

**_Rare Unit/Item Mining_**

Current area of research. But early ideas here revolve around a decentralized generation process for NFTs in our game.

**Decentraland Battlegrounds:**

Visually this can look similar to World of Warcraft battleground maps.

**_Decentraland Calculations:_**

Here we describe the contested battle arena as represented in 3D by the Decentraland client. This will need parcels of land to be owned and how much is calculated here. We should keep the number of contested keeps/strongholds to a finite N. N=1 is the simplest case and would require the least amount of land contested.

Current Max units of Parcels in DCL: 90,000 

Parcel area in meters: 10m x10m = 100 m^2

Genesis City area: 5592.34073 miles x 5592.34073 miles or 31,274,274.84 mi^2

(for reference the Earth is 196,600,000  mi^2, Genesis is ~16% of Earth’s surface)

A futbal field is ~70m x 100m with an area of (70x100=7000m) so for simplicity we will imagine that (7000/100=70) parcels of DCL land is about one soccer field. With this kind of scale in mind we could do a lot with ~5000 parcels.

**Scalability Technology:**

**_Generalized State-Channels:_**

[https://github.com/SpankChain/general-state-channels](https://github.com/SpankChain/general-state-channels)

State-channels gives the game the ability to play turn based combat in a trustless way that also escrows ether, tokens, and units. Heroes will partake in state-channel based fights.

**_Plasma:_**

We will be building an application specific plasma chain to run the game logic so that transaction fees and consensus lag can be averted. This chain will have a judge contract on the mainnet that can detect illegal state transitions in PLACEHOLDER. This technology will be the first (known) plasma construct that is not bound UTXO based state. 

**Access Token:**

The investors and Finality Labs combined FNT (total supply) will be considered locked in a staking contract during the Alpha and Beta development phase of the game, producing the initial QRT tokens that will be used to purchase access. These tokens represent a preorder voucher for the service provided (The Game). We will stake a finite supply to be issued to the public where ownership of the staked QRT will be proportionally divided between Finality Labs and any investors. All initial sales of QRT will go to paying back investor seed funding. Once seed funding is paid back we will sell QRT turn-based until the investor supply of QRT is depleted. Finality Labs will sell the remainder of the finite QRT supply from the staking event if there is any interest to purchase access remaining. The investor FNT may be unlocked or locked further to alleviate securities concerns.

--------------

