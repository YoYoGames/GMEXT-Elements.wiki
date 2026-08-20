<a id="top"></a>

# **Elements**

This GameMaker extension brings the full power of the **Namazu Elements Core API** directly into your GameMaker projects—turning what’s normally a heavy backend integration into a clean set of GML-friendly functions. Instead of spending weeks building authentication, player profiles, cloud saves, inventory, leaderboards, matchmaking, missions, and live notifications from scratch, you can plug in a proven backend and start shipping features immediately. It’s ideal for studios that want modern online functionality (and the ability to scale it) without becoming a backend engineering team—while still keeping control of gameplay logic inside GameMaker and letting Elements handle the infrastructure.

## Extension's Features

* **GameMaker-native wrapper:** Simple GML calls that map to Elements endpoints—no wrestling with raw REST requests.
* **Player identity & sessions:** OAuth2/OIDC-based login/session flows made engine-friendly.
* **Core live-game backend modules:** Profiles/users, cloud save data, items/inventory, missions/progress/rewards, and metadata/specs.
* **Competitive & social systems:** Leaderboards/ranks/scores plus followers/friends-style social graph features.
* **Matchmaking & matches:** Services to support online play loops and session-based gameplay.
* **Live ops hooks:** Notifications/schedules and health/version endpoints for operating and updating your game more safely.
* **Commerce support:** Receipt validation flows (e.g., Apple IAP) to connect purchases to in-game rewards.
* **Optional advanced capabilities:** “Omni” modules for wallets/vaults/smart contracts if your project needs multi-chain features.

If you want, paste your extension’s actual selling points (async pattern, caching, retries, error handling, example projects, supported platforms like desktop/mobile/HTML5), and I’ll rewrite this into a tighter “launch post” with a punchy headline + feature sections + CTA.

## Guides

Before you start using this extension make sure to check the [GML Wrapper Structure](api_structure) for a better understanding of it's features.


## Modules

The following are the available modules from the Elements API. One page per REST resource,
plus the structs they exchange. These are generated from the OpenAPI specification.

* [Application](elements_application)
* [Auth](elements_auth)
* [Auth Scheme](elements_auth_scheme)
* [Blockchain](elements_blockchain)
* [Codegen](elements_codegen)
* [Deployment](elements_deployment)
* [Elements](elements_elements)
* [Elm](elements_elm)
* [Followee](elements_followee)
* [Follower](elements_follower)
* [Friend](elements_friend)
* [Google](elements_google)
* [Health](elements_health)
* [Index](elements_index)
* [Inventory](elements_inventory)
* [Invite](elements_invite)
* [Ios](elements_ios)
* [Item](elements_item)
* [Large Object](elements_large_object)
* [Large Object Mp](elements_large_object_mp)
* [Leaderboard](elements_leaderboard)
* [Meta](elements_meta)
* [Metadata](elements_metadata)
* [Metadata Spec](elements_metadata_spec)
* [Mission](elements_mission)
* [Mock Session](elements_mock_session)
* [Multi Match](elements_multi_match)
* [Notification](elements_notification)
* [Oidc](elements_oidc)
* [Product](elements_product)
* [Profile](elements_profile)
* [Progress](elements_progress)
* [Rank](elements_rank)
* [Receipt](elements_receipt)
* [Reward Issuance](elements_reward_issuance)
* [Save Data](elements_save_data)
* [Schedule](elements_schedule)
* [Score](elements_score)
* [Session](elements_session)
* [Signup](elements_signup)
* [Steam](elements_steam)
* [User](elements_user)
* [Verify](elements_verify)
* [Version](elements_version)
* [Schemas](elements_schemas)

<br>

---
