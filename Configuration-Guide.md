# NKAS Configuration Guide

This article introduces each configuration item in the order of the left menu of the GUI, covering 12 menus in total. The configuration item names are consistent with the Chinese text in the interface, and the default values follow the program's built-in configuration.

**Table of Contents**

* [1. NKAS](#1-nkas): NKAS Settings, Emulator, PC Client, Notification Tasks, Restart Settings
* [2. Collection](#2-collection): Collection, Annihilation, Mailbox
* [3. Dailies](#3-dailies): Daily Gacha, Dailies, Mission Pass, Advising, Shop, Scrap Shop, Bond Episode Appreciation
* [4. Outpost](#4-outpost): Dispatch, Liberation, Synchro Device, Recycling Room, Outpost Story
* [5. Ark](#5-ark): Simulation Room, Simulation Room Overclock, Tribe Tower, Anomaly Interception, Rookie Arena, Special Arena, Special Arena Monitor, Champion Arena
* [6. Limited-Time Operation](#6-limited-time-operation): Cooperative Operation, Solo Raid, Union Raid
* [7. Story Event](#7-story-event): Story Event, Story Event 2
* [8. Surface (BETA)](#8-surface-beta): Surface Dailies
* [9. Nikke Community Site](#9-nikke-community-site): Cookie, Community Site Dailies, Community Site CDK, Community Site Exchange
* [10. Free Packs](#10-free-packs): SETPUP Gift Pack, Daily Pack, Weekly Pack, Monthly Pack
* [11. Data Charts](#11-data-charts): Item Statistics, Anomaly Interception
* [12. Tools](#12-tools): Auto-climb Tower, Semi-auto Clicking, Bond Episode Appreciation, CDK Redemption, Screen Rotation, Hosts Modification

> 📌 **General Notes**
>
> **Task Settings**: Most task pages have a common set of "Task Settings" at the top, which will not be repeated below:
>
> * **Enable this feature**: When checked, the task will be scheduled and executed
> * **Next run time**: The next scheduled execution time of the task, which can be manually modified
>
> **Screenshot / File Paths**: For path-type configurations such as gacha screenshots and drop screenshots, nothing is saved if left blank; Windows example `D:\PCR\NIKKE`, Docker users need to fill in a folder starting with `/app/NIKKEAutoScript`.

## 1. NKAS

Basic script settings: client platform, connection method, logs, notifications, and account.

### 1.1 NKAS Settings

#### Client Settings

| Configuration Item | Options | Default | Description |
| ------ | ---- | ------ | ---- |
| Client Platform | ADB (Emulator) / Windows (PC Client) | Windows (PC Client) | Selects the platform on which the game runs, and determines whether to use the emulator or the PC client related settings |
| Game Language | 简体中文 / English | 简体中文 | Must be consistent with the actual language in the game, otherwise OCR cannot recognize it correctly |

#### Optimization Settings

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Auto-click red circles during combat | — | Automatically clicks the red circle prompts that appear during combat; supported scenarios see the note below |
| OCR Model Selection | Mobile | The PaddleOCR model used for text recognition |
| When the task queue is empty | Go to main screen | The behavior after all tasks are completed; the selectable options are shown in the table below |
| Script to execute after clearing | Blank | The script file path executed when "When the task queue is empty" is set to "Run script" |

**OCR Model Selection** options:

* **Mobile** (default): fast recognition, low resource consumption, slightly lower accuracy
* **Server**: larger model, very slow, slightly higher accuracy

**When the task queue is empty** options:

| Option | Description |
| ---- | ---- |
| Stay put | Stays on the current game screen |
| Go to main screen (default) | Automatically returns to the main screen |
| Close game | Automatically closes the game process |
| Run script | Executes the script configured in "Script to execute after clearing" |

> ⚠️ **Note**
>
> * "Auto-click red circles during combat" requires enabling **Sync Aim with Tap Position** in the game settings; currently supports Anomaly Interception, Tower Climbing, Simulation Room, Solo Raid, Union Raid, Cooperative Operation, etc. Accuracy is low and it is a best-effort feature; red circles beyond the screen cannot be handled for now
> * "Script to execute after clearing": Windows supports `.bat` / `.ps1` / `.exe`, Linux supports `.sh`; relative paths are based on the script root directory. Built-in scripts are located in `scripts\windows`, for example, to lock the screen after tasks are completed, fill in: `scripts\windows\lock.bat`

#### Log Settings

**Log retention period**: Automatically cleans up run log and error log directories older than this number of days; default is 30 days, setting it to 0 disables automatic cleanup.

#### Notification Settings

Sends a notification when the daily tasks are completed or an error occurs. Windows will use **system notifications**, while Linux requires filling in **Push Settings**.

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Send notification when dailies are completed | Off | Recommended to enable for 24-hour unattended operation |
| Send notification when dailies encounter an error | Off | Recommended to enable for 24-hour unattended operation |
| Win extra push | Off | When enabled, on the Windows platform, in addition to system notifications, OnePush will push an additional message |
| Push Settings | `provider: null` | OnePush push service configuration, YAML format |

Push Settings example:

```yaml
provider: bark
key: YOUR_BARK_KEY
group: nkas
```

You can refer to Alas's [Onepush Configuration Documentation (CN)](https://github.com/LmeSzinc/AzurLaneAutoScript/wiki/Onepush-configuration-%5BCN%5D). Change the value of `provider` in the configuration from `gocqhttp` to `onebot11` to support onebot. Currently only smtp and onebot11 support sending images (e.g., anomaly screenshots, gacha screenshots).

> ⚠️ **Tips**
>
> * Windows systems usually do not require additional push configuration; system notifications are sufficient
> * Make sure `provider` and `key` are filled in correctly, otherwise you will not receive messages

#### Account Settings

Used to log in automatically when the login expires. **Only LiPass accounts are supported.**

| Configuration Item | Description |
| ------ | ---- |
| Account | Paste the email directly here; when the login expires, the account will be filled in automatically |
| Password | Paste the password directly here; when the login expires, the password will be filled in automatically |

> ⚠️ The account and password will be stored in plain text in the configuration file. This feature carries some risk; please use it with caution.

### 1.2 Emulator

> Only needs to be configured when the "Client Platform" is set to **ADB (Emulator)**.

#### Emulator Settings

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Emulator Serial | `auto` | The ADB connection address of the emulator, used for NKAS to establish communication with the emulator, e.g. `127.0.0.1:5555`; `auto` means auto-detection (**not supported in multi-instance scenarios**) |
| Game Client | Global | Options: Global / HK/MO/TW, to ensure NKAS correctly identifies the game content |
| Emulator Screenshot Method / Emulator Control Method | — | **Not modifiable** in the current version, keep the default |
| Try to restart ADB when no device is detected | Off | — |
| Emulator Screenshot Interval | 0.5 seconds | Recommended to keep the default |

Common emulator default Serial values:

| Emulator Type | Default Serial |
| -------- | ----------------- |
| LeiDian Emulator | `emulator-5554` or `127.0.0.1:5555` |
| MuMu Emulator | `127.0.0.1:16384` |
| BlueStacks 5 International | `127.0.0.1:5555` |

> ⚠️ **Important Notes**
>
> * When multiple emulators are running at the same time, `auto` auto-detection cannot be used
> * Make sure ADB debugging is enabled on the emulator, otherwise the connection cannot be established
> * If multiple clients are installed on the emulator, please manually select the correct version for "Game Client", otherwise NKAS will not work properly

#### Emulator Info

The emulator type, instance name, and installation path will be **auto-filled** based on the Serial. If you don't understand them, please do not modify them at will.

### 1.3 PC Client

> Only needs to be configured when the "Client Platform" is set to **Windows (PC Client)**.

#### PC Settings

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Game Client | Global | Options: Global / HK/MO/TW; the launcher and game titles and processes will be auto-filled based on the selected client |
| Auto-fill fields | On | Automatically fills in the launcher and game title and process info |
| Launcher Path | Blank | The game launcher path, **required**, e.g.: `E:\NIKKE\Launcher\nikke_launcher.exe` |
| Launcher Title / Launcher Process | Blank | Generally no need to fill in manually |
| Game Path | Blank | Generally no need to fill in manually; it will be auto-filled based on the launcher path; if the auto-fill is wrong, please change it manually |
| Game Title / Game Process | Blank | Generally no need to fill in manually |
| Screenshot Method | pyautogui | See the comparison table below |
| Screenshot Interval | 0.3 seconds | Recommended to keep the default |
| Mouse Control Scheme | pyautogui | `pyautogui` (foreground mode, default) / `postmessage` (background mode) / `driver` (driver-level foreground mode, BETA, requires the virtual mouse driver); in background mode the Screenshot Method is recommended to be `PrintWindow`, see the [PC Client guide](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-PC-Client#control-scheme) |
| Mouse Move Method | driver | Only applies when the mouse control scheme is `driver`; `driver` (relative-report loop, affected by Enhance Pointer Precision and mouse sensitivity) / `cursor` (sets the cursor position through the system cursor API in one call, unaffected by those mouse settings) |

PC Screenshot Method comparison:

| Method | Features |
| ---- | ---- |
| pyautogui (default) | Highest compatibility and most stable, but slower, and affected by occlusion |
| mss | Fastest, but affected by occlusion |
| PrintWindow | Slightly slower than mss, not affected by occlusion, compatibility may be slightly worse |

> ⚠️ Before switching the "Game Client", you need to clear the process and title configurations of the launcher and game first.

#### Usage Settings

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Multi-monitor Mode | Off | When enabled, the game window can run on a secondary/virtual screen; you also need to manually select the game window target screen. Turning on "Enable VDD Virtual Display" turns this on automatically |
| Game Window Target Screen | 0 (main screen) | Requires enabling Multi-monitor Mode first; after selection, the game window will be moved to the corresponding screen; the screen order may differ from the order in the system settings |
| Enable VDD Virtual Display | Off | Enable this when you need a virtual display; recommended for 1080p screen users. Enabling it also turns on **Multi-monitor Mode** automatically: the game window is moved to the virtual display to meet the resolution requirement, and its screen index is located automatically when a task starts — no need to pick the target screen manually |
| Virtual Display Type | ParsecVDD | Which backend drives the virtual display: `ParsecVDD` (recommended; only the official ParsecVDD driver is needed and no administrator rights are required) / `MttVDD` (requires Virtual Display Driver installed, the new screen set to 1920×1080 portrait, and NKAS run as administrator). See the [PC Client guide](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-PC-Client) |
| Auto-Manage VDD Screen | On | The virtual display is automatically enabled and its screen index located when a task starts, and disabled after it finishes |
| Game Window Position | Center | Prevents the window from being occluded or going off-screen; options: Center / Center-Left / Center-Right / Top-Left / Top-Right |
| Game Resolution Settings Compatibility Mode | On | Enable this option when the script reports that the game resolution is incorrect, or the game window resolution in the log output is not 720×1280 |
| Rotate Screen | Off | Only recommended for 1080p screen users to enable; see the explanation below |
| Disable Auto HDR | On | NKAS may not run properly when the system HDR is enabled; enabling this option disables the game's auto HDR, while global HDR is not affected |
| Disable Sound | Off | Automatically disables the game process sound while the script is running, and automatically restores it when finished; if it is not restored, enable it manually in the system taskbar volume mixer |

> 💡 After enabling "Rotate Screen", the screen will rotate to portrait when clicking Start to satisfy the vertical resolution requirement, and will automatically rotate back to landscape after the tasks finish; you can also use the shortcut **Ctrl+F12** to rotate manually. 1080p users can also switch to the VDD virtual display solution; see the [PC Client Usage Guide](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-PC-Client).

> 💡 Before using `driver` (driver-level foreground mode), install the virtual mouse driver from the `Virtual mouse driver` card on the `Tools` page; if the driver is missing, clicking Start is blocked with a prompt. Stop every instance using this scheme before installing or uninstalling the driver, otherwise Windows refuses to remove the device. The scheme is still in BETA and may be detected by anti-cheat.

### 1.4 Notification Tasks

Sends a notification when the daily tasks are completed. **Forced enabled** (cannot be turned off). Notifications are actually sent only when "Send notification when dailies are completed" is enabled in NKAS Settings.

### 1.5 Restart Settings

Schedules a restart of the game client. **Forced enabled and not modifiable**, used to prevent issues that may arise after the game has been running for a long time.

## 2. Collection

### 2.1 Collection

Automatically claims various accumulated rewards.

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Collect Friendship Points | On | Claim or send Friendship Points |
| Collect Special Arena Points | Off | Claim accumulated Special Arena rewards |
| Claim Ranking Rewards | On | Claims the ranking rewards in the top right corner of the Ark interface; only claimed when a red dot appears |

> The Collection task runs once every 12 hours by default (server refresh times 04:00 and 20:00).

### 2.2 Annihilation

Check to enable. Automatically completes the daily Annihilation and claims the rewards.

### 2.3 Mailbox

Check to enable. Automatically claims mailbox attachments.

## 3. Dailies

### 3.1 Daily Gacha

Automatically performs the daily free/cheap gacha pulls.

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Event Free Single Pull | On | Performs the free single pull during the event |
| Friendship Point Single Pull | On | Performs one pull from the Friendship pool |
| Normal 150 Gem Single Pull | Off | The daily 150 gem pull in Normal Recruitment |
| SSR Notification | Off | Sends a notification when an SSR is pulled |
| Gacha Screenshot Path | Blank | Saves gacha screenshots under this path; path filling rules see the "General Notes" at the top of the page |

### 3.2 Dailies

Additional operations before completing the daily missions.

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Gifting | Off | Gives one lowest-rarity bond voucher to the first Nikke whose bond is not maxed; recommended to enable |
| Enhance Equipment | Off | Enhances a random piece of equipment in the inventory; consumes one Module Booster (Blue) or Module High Booster (Purple) |
| Repeat Collection | Off | Runs Collection once more before claiming the daily mission rewards; recommended to enable |

### 3.3 Mission Pass

Check to enable. Automatically claims the Mission Pass rewards.

### 3.4 Advising

Automatically advises Nikkes whose bond is not maxed, and automatically selects the correct dialogue options with an accuracy close to 100%.

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Only Advise Favorited | Off | Only advises favorited Nikkes |
| Only Advise Incomplete Logs | Off | Only advises Nikkes whose advising log count is below 20; it is recommended to also enable "Only Advise Favorited", which can be used to backfill the advising log |

> 💡 It is generally recommended to favorite more than 10 Nikkes to prevent advising from ending early because no Nikke to advise can be found.

### 3.5 Shop

#### Normal Shop

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Enable this feature | On | Automatically purchases items from the Normal Shop |
| Purchase Priority | `GRATIS > CORE_DUST_CASE > ORNAMENT` | If not filled in, only free items are purchased by default; format see the "General Notes" at the top of the page |

All selectable items:

* GRATIS: Free items
* CORE_DUST_CASE: Core Dust Case
* ORNAMENT: Profile Ornament

#### Arena Shop

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Enable this feature | Off | Automatically purchases items from the Arena Shop |
| Auto-fill Code Manuals | Off | Automatically fills in the Arena Shop purchase priority based on the quantities of the five code manuals from the most recent inventory statistics; requires running "Item Statistics" first |
| Code Manual Purchase Threshold | 3000 | When the number of a code manual is below this value, it is added to the purchase priority, sorted by the gap from largest to smallest |
| Purchase Priority | Blank | Nothing is purchased if not filled in; format see the "General Notes" at the top of the page, e.g. `ELECTRIC_CODE > MANUAL_SELECTION_BOX` |

All selectable items:

* ELECTRIC_CODE: Electric Code
* FIRE_CODE: Burning Code
* IRON_CODE: Iron Code
* WATER_CODE: Water Code
* WIND_CODE: Wind Code
* MANUAL_SELECTION_BOX: Code Manual Selection Box
* ORNAMENT: Profile Ornament
* WEAPON: Manufacturer Weapon Forge

### 3.6 Scrap Shop

Automatically purchases items from the Scrap Shop.

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Core Purchase Priority | `GEM > CORE_DUST_CASE` | Gems and Core Dust Cases; purchased according to this default even if not filled in; format see the "General Notes" at the top of the page |
| Bone Purchase Priority | Blank | Purchase priority for the bone currency; nothing is purchased if not filled in |

Items purchasable with Core:

* GEM: Gem
* CORE_DUST_CASE: Core Dust Case
* CREDIT_CASE: Credit Case
* CREDIT: Credit
* BATTLE_DATA_SET_CASE: Battle Data Set Case
* GROWTH_SET: Growth Set
* ORNAMENT: Profile Ornament
* GENERAL_TICKET: Commander General Pass
* ELYSION_TICKET: Elysion VIP Voucher
* MISSILIS_TICKET: Missilis VIP Card
* TETRA_TICKET: Tetra VIP Care Voucher
* PILGRIM_TICKET: Pilgrim Supply Set Exchange Voucher
* ABNORMAL_TICKET: Abnormal Pass

Items purchasable with Bones:

* GOOD_TEAMWORK_BOX: Good Teamwork Box
* MAINTENANCE_KIT_BOX_2: Maintenance Kit Box II
* CURATED_MANUFACTURER_ARMS: Curated Manufacturer Arms

> ⚠️ Occasionally misses items, to be fixed.

### 3.7 Bond Episode Appreciation

Check to enable. Automatically watches the Bond Episode Appreciation and claims the rewards. Runs once after the weekly refresh.

## 4. Outpost

### 4.1 Dispatch

Check to enable. Automatically dispatches and claims dispatch rewards.

**Collection Items**

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Enable | Off | When enabled, automatically switches collection items based on the priority below |
| Priority | Blank | Nikke priority; when the number of collection items selected by the current dispatch exceeds 160, they will be automatically removed from the list and the next one selected |

Selectable Nikkes (21 in total): Diesel, Exia, Laplace, Prima, Viper, Helen, Miranda, Drake, Milk, Polly, Yulia, Bay, Tove, Privaty, Peony, Zwei, Sandy, Phantom, Sugar, Rosanna, Flora.

### 4.2 Liberation

Check to enable. Automatically claims the completion rewards of Liberation missions. Once all rewards are claimed, this task will be automatically disabled.

### 4.3 Synchro Device

Check to enable. Automatically upgrades the Synchro Device.

> ⚠️ Only supports Synchro Device levels above 200. The "Use Items" option is currently fixed to enabled.

### 4.4 Recycling Room

Check to enable. Automatically performs Recycling Room research.

### 4.5 Outpost Story

Check to enable. Automatically watches the outpost's incidental story events and claims the rewards.

## 5. Ark

### 5.1 Simulation Room

Automatically completes the Simulation Room.

#### Simulation Room Settings

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Quick Simulation | On | Uses Quick Simulation to complete the Simulation Room |
| Complete Now | Off | Uses the Complete Now function |

#### Sector Settings

| Configuration Item | Options | Default |
| ------ | ---- | ------ |
| Difficulty | Level-1 ~ Level-5 | Level-1 |
| Starting Sector | A / B / C | A |
| Ending Sector | A / B / C | A |

> When "Quick Simulation" is not used, please select the difficulty and sectors according to your own progress.

### 5.2 Simulation Room Overclock

Automatically completes Simulation Room Overclock.

#### Overclock Settings

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Ignore Best Record | Off | Recommended to keep off; when enabled, the best record value on the Overclock home page is not checked, and Overclock will be played once every day |
| Reselect Options | Off | Always reselects based on the list below; when off, only selects at the start of the season |
| Overclock Options | See below | Only all general options are supported, one per line |

Overclock option descriptions:

* ENEMY_WEAPON_UP_1/2/3: Enemy Weapon Upgrade I/II/III
* ENEMY_ARMOR_UP_1/2/3: Enemy Armor Upgrade I/II/III
* ENEMY_VITALS_UP_1/2/3: Enemy Vitals Upgrade I/II/III
* NO_RECYCLING: Disable Recycling Room
* AGGRESSIVE_TACTICS: Aggressive Tactics
* RUSH_HOUR_1/2/3: Rush Hour I/II/III
* RELEVANT_PERSONNEL_ONLY: Relevant Personnel Only

> 💡 The default options are Enemy Weapon Upgrade III, Enemy Armor Upgrade III, Enemy Vitals Upgrade III, Disable Recycling Room, Aggressive Tactics, Rush Hour III, and Relevant Personnel Only, totaling a 25x multiplier; if your power is insufficient, you can reduce them based on the actual situation. If the best record value shown on the Overclock home page is equal to or higher than the total multiplier filled in, Overclock will be skipped.

### 5.3 Tribe Tower

Automatically climbs the Tribe Tower.

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Only complete the daily mission, exit after entering | Off | When enabled, only completes the daily mission and exits after entering the Tribe Tower, without climbing |

### 5.4 Anomaly Interception

Automatically performs Anomaly Interception.

#### Anomaly Interception

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| BOSS | Kraken (Stone) | Options: Kraken (Stone) / Indivilia (Body) / Death Maiden (Legs) / Mirror Container (Hands) / Ultra (Head) |
| Stage Reached | 1 | Quick battle is only used when the already-cleared stage reaches the selected stage; recognition may be inaccurate, please modify it according to your own situation (1~9) |
| Quick battle only | Off | Only performs quick battle; when quick battle is unavailable, it will be skipped automatically; suitable for users who play Interception manually on Mondays |
| Drop Screenshot Path | Blank | Creates date folders under this path to save drop screenshots; path filling rules see the "General Notes" at the top of the page |

#### Rotation Settings

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Enable Daily Rotation | Off | When enabled, ignores the BOSS setting above and selects the BOSS based on the day of the week after the server 04:00 refresh, using the weekday configuration below |
| Monday ~ Sunday | All Kraken | Select one BOSS for each day |

#### Team Settings

Automatically selects the corresponding team number (1~5) based on the selected BOSS:

| BOSS | Default Team |
| ---- | -------- |
| Kraken | 1 |
| Indivilia | 2 |
| Death Maiden | 3 |
| Mirror Container | 4 |
| Ultra | 5 |

### 5.5 Rookie Arena

Automatically performs Rookie Arena battles.

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Battle Count | 5 | The number of battles to perform per run (1~5) |
| Sorting Weights | See below | JSON string format; the sum of all weights should be 1; if you only want to enable one or a few, set the other weight values to 0 |
| Selection Strategy | Lowest | After sorting with the input strategy, selects the opponent at the corresponding rank; options: Highest / Middle / Lowest |

> When "Opponent Selection" is enabled, opponents are selected based on the weights and selection strategy; when disabled, the bottom-most opponent is always selected.
>
> ⚠️ Level recognition accuracy is insufficient; opponent selection may not match reality.

Sorting Weights default configuration:

```json
{"Power":0.3, "CommanderLevel":0.2, "SynchroLevel":0.3, "Ranking":0.2}
```

Item descriptions:

* Power: Battle Power
* CommanderLevel: Commander Level
* SynchroLevel: Synchro Device Level
* Ranking: Ranking

### 5.6 Special Arena

The configuration items are the same as Rookie Arena; the "Battle Count" options are 1~2 (default 2).

### 5.7 Special Arena Monitor

Monitors changes in the current rank and sends notifications.

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Check Interval | 10 | Checks the current rank every N minutes; a notification is sent when the rank changes |
| Current Rank | Auto-recognized | Auto-recognized and saved; cannot be manually modified |

### 5.8 Champion Arena

Automatically performs Champion Arena cheering.

#### Cheering Strategy

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Enable Strategy | Off | ⚠️ This switch does not take effect in the current version; cheering always follows the "Selection Strategy" below |
| Selection Strategy | Majority | Selects which side to cheer for based on the strategy and the current ratio of cheerers |

Selection Strategy options:

* Majority (default): the side with more cheerers
* Minority: the side with fewer cheerers
* Random: cheer randomly

## 6. Limited-Time Operation

### 6.1 Cooperative Operation

Check to enable. Automatically performs Cooperative Operation.

> "Matchmaking Difficulty" is **not modifiable** in the current version (only Normal is supported); keep the default.

### 6.2 Solo Raid

Automatically performs Solo Raid.

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Challenge Mode | Off | Automatically plays Challenge once; skips it if Challenge has already been played; requires setting up 5 teams in advance with no Nikke conflicts |

### 6.3 Union Raid

Check to enable.

## 7. Story Event

### 7.1 Story Event

Automatically completes the Story Event contents, including stage clearing, sign-in, shop, etc.

#### Event Info

| Configuration Item | Description |
| ------ | ---- |
| Current Event | Not modifiable; when a new event starts, NKAS will automatically select it after an update |
| Event Chapter | Not modifiable; automatically written by the program based on the current event (Story I / Story II) |
| Chapter Difficulty | Not modifiable; automatically written by the program based on the current event (Normal / Hard) |

#### Event Stages

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Auto-Stage (BETA) | Off | Automatically clears the event stages and skips the story automatically; tries to support all stages, and the script will stop automatically for unsupported ones |
| Auto-Formation | Off | Please make sure the Nikke bonus is sufficient to reach 100% and the power is sufficient |
| Buy Tickets for Hard Stages | Off | When Hard stages are open, buys all the tickets before auto-staging |
| Stage Sweep | On | Quick battle on the second-to-last stage; can only be used normally after clearing the currently open second-to-last stage; you must ensure your stage progress can keep up with the normal event stage progress |

#### Event Settings

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Stamp Sign-in | On | Claims the daily stamp sign-in rewards |
| Challenge | On | Automatically challenges; requires setting up the team in advance |
| Cooperative Operation | Off | Built-in Cooperative Operation on Normal difficulty in major events (idle filler) |
| Shop | Off | Purchases all event currency items in order except titles |
| Shop Deferred Purchase List | TITLE | Items in this list are only purchased once the red balls (core dust) start being purchased, one per line; currently only deferred title purchases are supported: TITLE |
| Minigame | Off | Adapts to the minigame as appropriate; skipped automatically if not adapted |
| Minigame Search Intensity | 200 | The solver's search range; higher values find better (slightly better) solutions, but computation takes longer |
| Minigame Target Score | 0 | Only effective when "Minigame Loop Run" is enabled; stops the loop after reaching the target score |
| Minigame Loop Run | Off | Stop shortcut: F10 |
| Skip Minigame Story | Off | Automatically skips the story within the minigame |

### 7.2 Story Event 2

**Same as Story Event**, used for a second event running at the same time.

## 8. Surface (BETA)

### 8.1 Surface Dailies

Automatically completes the Surface daily missions.

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Auto-Deploy Team | On | Automatically deploys teams 1, 2, 3 to the mission points; when off, you need to manually move the teams to the mission locations |

> ⚠️ The feature may be unstable. On first use, it is recommended to move teams 1, 2, 3 to the base, and there should be no missions already started.

## 9. Nikke Community Site

### 9.1 Cookie

Configures the login credentials of the [blablalink](https://www.blablalink.com) website. The Nikke community site related tasks depend on this section.

#### Cookie Settings

| Configuration Item | Description |
| ------ | ---- |
| Browser UA | Default is fine |
| Cookie | The Cookie of the blablalink website; recommended to obtain via the **One-click login** button, see the tutorial below |
| XCommonParams | The x-common-params parameter in the request header; must contain openid; filled in automatically by **One-click login**, and generally does not need to be updated |
| Auto Renew (BETA) | When enabled, the cookie is renewed automatically before it expires. An expired cookie cannot be renewed — use **One-click login** to obtain a new one |
| Cookie Expire Time | Written automatically after login/renewal; cannot be edited manually |

How to obtain (**One-click login, recommended**):

1. Fill in your LiPass account and password in `NKAS Settings` - `Account Settings`
2. Open the `Nikke Community Site` - `Cookie` page and click the **One-click login** button
3. The script fills in the account and password and submits automatically; if a slider captcha appears, drag the slider to the gap on the image in the popup
4. On success, `Cookie`, `XCommonParams` and `Cookie Expire Time` are filled in and saved automatically

> Playwright is installed automatically on first use; chromium is downloaded automatically if no Chrome/Edge is available. Also works in Docker.

How to obtain (**Browser extension**):

1. Open the browser's **Manage Extensions** page and enable **Developer mode** in the top right corner. Recommended browsers: `Chrome` or `Edge`
2. Click **Load unpacked** in the top left, and select the `dev_tools\cookie` folder under the script directory

    <img src="assets/setting/blablalink_ext1.png" alt="Extension 2" width="300">

3. Log in to `blablalink`, and refer to the **Manual** tutorial below to modify the language option
4. Open the extension. The default API address is `http://127.0.0.1:12271/api/nkas/config`. The IP and port can be manually modified according to your own situation; `nkas` is the instance name on the left side of the script interface

    <img src="assets/setting/blablalink_ext2.png" alt="Extension 3" width="300">

5. The extension automatically checks the login status (Cookie integrity) when opened. Once the check passes, you can click the **Sync Cookie** button

How to obtain (**Manual**):

1. Open the website [blablalink](https://www.blablalink.com)
2. Click the language option at the top of the page, and select Traditional Chinese or English

    <img src="assets/setting/blablalink_lang1.png" alt="Language Selection 1" width="300">

    <img src="assets/setting/blablalink_lang2.png" alt="Language Selection 2" width="300">

3. Click the icon in the top right corner to log in to your account
4. After logging in and returning to the `blablalink` homepage, press F12. In the opened sidebar, select `Network`, and select `Fetch/XHR` below

    <img src="assets/setting/blablalink_f12_1.png" alt="F12" width="300">

5. Click the avatar icon in the top right corner of the page, find `GetUserProfile` in the side window, and click it

    <img src="assets/setting/blablalink_f12_2.png" alt="Profile Request" width="300">

6. Hold down and drag the left mouse button to select the content to the right of `Cookie`, right-click to copy, and paste it into the `Cookie` input box of `NKAS`
7. Hold down and drag the left mouse button to select the content to the right of `x-common-params`, right-click to copy, and paste it into the `XCommonParams` input box of `NKAS`

    <img src="assets/setting/blablalink_f12_3.png" alt="Cookie" width="300">

### 9.2 Community Site Dailies

Completes the daily tasks of the Nikke community site: automatic check-in, randomly liking 5 posts, and randomly browsing 5 posts.

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Execute Immediately | Off | When enabled, the task executes immediately and is no longer postponed due to being in the 4:00 ~ 8:00 time period |
| Remaining Gold Coins | Auto-updated | Automatically updates the remaining gold coin amount after the task is completed; cannot be manually modified |

> ⚠️ The Nikke community site tasks refresh at 8:00 AM Beijing time. When the task schedule falls between **4:00 ~ 8:00 Beijing time**, it will be automatically postponed to execute at a random 5~30 minutes after 8:00 that day.

### 9.3 Community Site CDK

By default, it redeems the CDKs recommended on the [CDK](https://www.blablalink.com/cdk) page of [blablalink](https://www.blablalink.com).

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Additional CDK Source | Off | Fetches the latest 5 CDKs from a third-party website and redeems them automatically; recommended to enable |
| CDK Additional Source | gamewith | Not modifiable; currently only supports the CDKs on the [gamewith](https://gamewith.jp/nikke/article/show/371014) page |

### 9.4 Community Site Exchange

Automatically redeems items from the Nikke community site shop.

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Exchange Priority | `Gem_×320 > Gem_×120 > Gem_×60 > Gem_×30 > Welcome_Gift_Core_Dust_×30` | That is, all gems and 30 red balls (core dust); if not filled in, the default priority is used (only gems are redeemed); format see the "General Notes" at the top of the page |

All selectable items:

* Gem_×320: Gem ×320
* Welcome_Gift_Core_Dust_×30: Commander Welcome Gift: Core Dust ×30
* Gem_×30: Gem ×30
* Skill_Manual_I_×5: Skill Manual I ×5
* Ultra_Boost_Module_×5: Module High Booster ×5
* Code_Manual_Selection_Box_×5: Code Manual Selection Box ×5
* Gem_×60: Gem ×60
* Mid-Quality_Mold_×3: Mid-Quality Mold ×3
* Credit_Case_(1H)_x9: Credit Case (1H) x9
* Core_Dust_Case_(1H)_×3: Core Dust Case (1H) ×3
* Gem_×120: Gem ×120
* Mid-Quality_Mold_×8: Mid-Quality Mold ×8
* Battle_Data_Set_Case_(1H)_×6: Battle Data Set Case (1H) ×6
* Core_Dust_Case_(1H)_×6: Core Dust Case (1H) ×6
* Skill_Manual_I_×30: Skill Manual I ×30
* Ultra_Boost_Module_×30: Module High Booster ×30
* Code_Manual_Selection_Box_×30: Code Manual Selection Box ×30

## 10. Free Packs

Automatically claims various free packs in the game.

### 10.1 SETPUP Gift Pack

Runs once per week. Check to enable.

### 10.2 Daily Pack

Runs once per day. Check to enable.

### 10.3 Weekly Pack

Runs once per week. Check to enable.

### 10.4 Monthly Pack

Runs once per month. Check to enable.

## 11. Data Charts

### 11.1 Item Statistics

After running, it automatically scans the in-game warehouse (inventory), counts the owned quantities of various items, and displays the most recent statistics in the "Item List" on the page.

> ⚠️ The statistics may contain errors and are for reference only. The statistics configuration (item mapping config, statistics CSV path, scroll count) are hidden items and generally do not need to be modified.

### 11.2 Anomaly Interception

Displays the stone counts dropped in Anomaly Interception with three line charts (daily, weekly, monthly); the data comes from the recognition results of the drop screenshots saved by the Anomaly Interception task.

* **Historical Screenshot Import**: recognizes the stone counts from historical Anomaly Interception drop screenshots and imports them into the statistics CSV; reads the Anomaly Interception drop screenshot path by default, and can be manually modified.
* **Line Charts**: displays the stone drop statistics for daily (last 30 days), weekly (last 12 weeks), and monthly (last 12 months).

> This page has no task switch; the data accumulates automatically with the Anomaly Interception task.

## 12. Tools

> The functions in the Tools menu have **no scheduling switch**; they run after clicking "Start" manually on the page.

### 12.1 Auto-climb Tower

Automatically climbs the normal Tribe Tower, and stops automatically on failure.

### 12.2 Semi-auto Clicking

Semi-auto clicking that saves some click operations. It can automatically click battle, quick battle, skip story, next stage, area jump, etc. You need to manually select the stage and configure the team in advance.

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Skip Story | Off | Automatically skips the story |
| Quick Battle | Off | Automatically uses quick battle; disable this when the stage requires tickets |
| Auto-Follow Main Story | Off | When enabled, automatically clicks the story exclamation marks on the main story Normal difficulty and closes the minimap; can push the story automatically to some extent, but it is highly unstable and will 100% miss enemies |

### 12.3 Bond Episode Appreciation

Automatically views bond episodes. Needs to be started on the Nikke gifting/advising button page. When all bond episodes of one Nikke are completed, it automatically switches to the next. Press F10 to stop.

### 12.4 CDK Redemption

Manually redeem CDKs: paste the CDKs into the input box, one per line. After the settings are saved successfully, click "Start" to redeem.

### 12.5 Screen Rotation

Manually changes the screen orientation (landscape/portrait).

> 💡 It is recommended to directly use the shortcut **Ctrl+F12** to rotate the screen.

### 12.6 Hosts Modification

Appends the uncommented content in the page to the system Hosts file (or removes it from it), used to optimize the game server connection. **Windows only.**

| Configuration Item | Default | Description |
| ------ | ------ | ---- |
| Operation | Add | Options: Add / Remove |
| Hosts | See the page | The global server is enabled by default; to change servers, uncomment the corresponding server; it is recommended to only enable the Hosts of the server you are on; the content can be modified based on the actual situation |
