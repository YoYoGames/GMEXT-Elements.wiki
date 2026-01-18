<a id="top"></a>

# **Elements**

This GameMaker extension brings the full power of the **Namazu Elements Core API** directly into your GameMaker projects—turning what's normally a heavy backend integration into a clean set of GML-friendly functions. Instead of spending weeks building authentication, player profiles, cloud saves, inventory, leaderboards, matchmaking, missions, and live notifications from scratch, you can plug in a proven backend and start shipping features immediately. It's ideal for studios that want modern online functionality (and the ability to scale it) without becoming a backend engineering team—while still keeping control of gameplay logic inside GameMaker and letting Elements handle the infrastructure.

> [!NOTE]
>
>  This documentation is under development.

## Extension's Features

* **GameMaker-native wrapper:** Simple GML calls that map to Elements endpoints—no wrestling with raw REST requests.
* **Player identity & sessions:** OAuth2/OIDC-based login/session flows made engine-friendly.
* **Core live-game backend modules:** Profiles/users, cloud save data, items/inventory, missions/progress/rewards, and metadata/specs.
* **Competitive & social systems:** Leaderboards/ranks/scores plus followers/friends-style social graph features.
* **Matchmaking & matches:** Services to support online play loops and session-based gameplay.
* **Live ops hooks:** Notifications/schedules and health/version endpoints for operating and updating your game more safely.
* **Commerce support:** Receipt validation flows (e.g., Apple IAP) to connect purchases to in-game rewards.
* **Optional advanced capabilities:** "Omni" modules for wallets/vaults/smart contracts if your project needs multi-chain features.

## Guides

Before you start using this extension make sure to check the [GML Wrapper Structure](api_structure) for a better understanding of its features.

The following are the available guides for the Elements extension:

* [Getting Started](getting_started)

## Schemas

The schemas used by the Elements extension can be found under the following module:

* [Schemas](elements_rest_schemas)

## Modules

These are the modules in the Elements extension:

* [iOS](ios)
* [Application](application)
* [Authentication](auth)
* [Blockchain](blockchain)
* [Deployment](deployment)
* [Codegen](codegen)
* [Follower](follower)
* [Friend](friend)
* [Item](item)
* [Google](google)
* [Index](index)
* [Inventory](inventory)
* [Invite](invite)
* [LargeObject](largeobject)
* [Leaderboard](leaderboard)
* [Rank](rank)
* [Score](score)
* [Match](match)
* [Metadata](metadata)
* [Mission](mission)
* [Progress](progress)
* [Reward Issuance](reward_issuance)
* [Schedule](schedule)
* [Notification](notification)
* [Profile](profile)
* [Save Data](save_data)
* [Session](session)
* [Health](health)
* [Version](version)
* [Signup](signup)
* [Crossfire](crossfire)

<br>

---