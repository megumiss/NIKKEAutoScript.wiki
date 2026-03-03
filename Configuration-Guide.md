# To be updated...

# NKAS Configuration Guide

## 1. Basic Configuration

### 1.1 NKAS Settings

#### 📦 Emulator Settings

---

Configure how NKAS interacts with the emulator.

#### Emulator Serial (ADB Connection Address)

Set the emulator's ADB connection address, used for NKAS to establish communication with the emulator.

How to fill:

* Specify the emulator's IP address and port, e.g.:
    `127.0.0.1:5555`
* Or fill in `auto` to let NKAS auto-detect the emulator (**not supported for multi-instance scenarios**)

Default Serial values for common emulators:

| Emulator Type | Default Serial |
| :--- | :--- |
| LeiDian Emulator | `127.0.0.1:5555` |
| MuMu Emulator | `127.0.0.1:16384` |
| BlueStacks 5 International | `127.0.0.1:5555` |

> ⚠️ **Important Notes**
>
> * When multiple emulators are running simultaneously, `auto` cannot be used for auto-detection.
> * Ensure the emulator has ADB debugging enabled, otherwise, a connection cannot be established.

#### Game Server

Select the game client type to ensure NKAS correctly identifies the game content.

Options:

* Global
* HK/MO/TW (Hong Kong/Macao/Taiwan)

> ⚠️ If multiple clients are installed on the emulator, please manually select the correct version, otherwise NKAS will not work properly.

#### Emulator Screenshot Method

> Currently **not modifiable** in the current version, keep the default.

#### Emulator Control Method

> Currently **not modifiable** in the current version, keep the default.

#### Emulator Screenshot Interval

It is recommended to keep the default setting.

#### ⚙️ Optimization Settings

---

#### Auto-click red circles during combat

> Automatically clicks the red circle prompts that appear during combat. When enabled, it will automatically handle red circles in the Tribe Tower, Interception, Union Raid, and Solo Raid.

> ⚠️ Can only guarantee full effectiveness when fighting Kraken, and requires the middle position of the team to be a machine gun or rocket launcher, and **Sync Aim with Tap Position** must be enabled in the game settings.

#### OCR Model Selection

The PaddleOCR model used for text recognition.

Options:

* **Mobile** (Default): Fast recognition speed, low resource consumption, lower accuracy.
* **Server**: Slow recognition speed, high resource consumption, higher accuracy.

#### When the task queue is empty

Configure the processing logic after all tasks are completed:

* **Stay put**: Remains on the current game screen.
* **Go to main screen**: Automatically returns to the main screen.
* **Close game**: Automatically closes the game process.

#### 📢 Notification Settings

---

Sends a notification when daily tasks are successfully executed. Windows will use **system notifications**, Linux requires filling in **Push Settings**.

#### Send notification when dailies are completed

Recommended to enable for 24-hour unattended operation.

#### Send notification when dailies encounter an error

Recommended to enable for 24-hour unattended operation.

#### Push Settings

Configure notification services for task completion or errors.

Fill in using YAML format:

```yaml
provider: bark
key: YOUR_BARK_KEY
group: nkas
````

You can refer to Alas's [Onepush Configuration Documentation (CN)](https://github.com/LmeSzinc/AzurLaneAutoScript/wiki/Onepush-configuration-%5BCN%5D)

> ⚠️ **Tips**
>
>   * Windows systems usually do not require additional push configurations; system notifications are sufficient.
>   * Please ensure that `provider` and `key` are filled in correctly, otherwise, you will not receive messages.

### 1.2 Restart Settings

-----

#### Scheduled Restart Configuration

Enabled by default.

## 2. Collection

### 2.1 Collection

-----

#### Collect Friendship Points

Claim or send Friendship Points.

#### Collect Special Arena Points

Claim accumulated Special Arena rewards.

#### Claim Ranking Rewards

Claim the ranking rewards in the top right corner of the Ark interface. Will only claim when a red dot appears.

### 2.2 Annihilation

-----

Check to enable.

### 2.3 Dispatch

-----

Check to enable.

### 2.4 Mailbox

-----

Check to enable.

## 3. Dailies

### 3.1 Daily Gacha

-----

#### Event Free Single Pull

Perform the free single pull during an event.

#### Friendship Point Single Pull

Perform one pull from the Friendship pool.

### 3.2 Dailies

-----

#### Gifting

Give one lowest-rarity bond voucher to the first Nikke whose bond is not maxed. Recommended to enable.

#### Enhance Equipment

Enhance one random piece of equipment in the inventory. Will consume one Module Booster (Blue) or Module High Booster (Purple).

#### Repeat Collection

Run the collection tasks once more before claiming daily mission rewards. Recommended to enable.

### 3.3 Mission Pass

-----

Check to enable.

### 3.4 Liberation

-----

Check to enable.

### 3.5 Advising

-----

Automatically advise Nikkes whose bond is not maxed. It is generally recommended to have more than 10 favorited Nikkes to prevent advising from ending early because it cannot find a Nikke to advise.

#### Only Advise Favorited

Only advise favorited Nikkes.

#### Ignore Bond Level

Ignores bond level when advising. Recommended to also enable "Only Advise Favorited" to backfill bond episodes in the log.

### 3.6 Shop

-----

#### Normal Shop

Automatically refresh and buy the first free item and the **Profile Pack**.

#### Arena Shop

Requires filling in a purchase priority. If not filled, nothing will be purchased.

Format: `ELECTRIC_CODE > MANUAL_SELECTION_BOX`, with items separated by a greater-than sign.

All available items:

  * ELECTRIC\_CODE: Electric Code
  * FIRE\_CODE: Burning Code
  * IRON\_CODE: Iron Code
  * WATER\_CODE: Water Code
  * WIND\_CODE: Wind Code
  * MANUAL\_SELECTION\_BOX: Code Manual Selection Box
  * ORNAMENT: Profile Ornament
  * WEAPON: Manufacturer Weapon Forge

### 3.7 Scrap Shop

-----

Requires filling in a purchase priority. Buys Gems and Core Dust Cases by default.

Format: `GEM > CORE_DUST_CASE`, with items separated by a greater-than sign.

All available items:

  * GEM: Gem
  * CORE\_DUST\_CASE: Core Dust Case
  * CREDIT\_CASE: Credit Case
  * BATTLE\_DATA\_SET\_CASE: Battle Data Set Case
  * GENERAL\_TICKET: Commander Free Pass
  * ELYSION\_TICKET: Elysion VIP Voucher
  * MISSILIS\_TICKET: Missilis VIP Card
  * TETRA\_TICKET: Tetra VIP Card
  * PILGRIM\_TICKET: Pilgrim Supply Exchange Voucher
  * ABNORMAL\_TICKET: Abnormal Pass

> ⚠️ Occasionally misses items, to be fixed.

## 4. Ark

### 4.1 Simulation Room

-----

Waiting for a rewrite.

#### Sector Settings

#### Difficulty

Recommended to choose Level-5.

#### Starting Sector

Recommended to choose C.

#### Ending Sector

Recommended to choose C.

### 4.2 Tribe Tower

-----

#### Only complete the daily mission, exit after entering

Only completes the daily mission, will exit after entering.

### 4.3 Interception

-----

Check to enable.

### 4.4 Rookie Arena

-----

#### Opponent Selection Settings

When enabled, opponents will be selected based on weights and selection strategy. When disabled, it will always select the bottom-most opponent.

> ⚠️ Level recognition accuracy is insufficient, opponent selection may not match reality.

#### Sorting Weights

JSON string format. The sum of all weights should be 1. If you only want to enable one or a few, set the other weight values to 0.

Default configuration:

```json
{"Power":0.3, "CommanderLevel":0.2, "SynchroLevel":0.2, "Ranking":0.3}
```

Item descriptions:

  * Power: Battle Power
  * CommanderLevel: Commander Level
  * SynchroLevel: Synchro Device Level
  * Ranking: Ranking

#### Selection Strategy

After sorting using the input strategy, selects the opponent at the corresponding rank. "Highest" means the highest rank after sorting.

### 4.5 Special Arena

-----

**Same as Rookie Arena**

### 4.6 Champion Arena

-----

#### Cheering Strategy

-----

#### Enable Strategy

If not enabled, will cheer randomly.

#### Selection Strategy

Selects which side to cheer for based on the strategy and the current ratio of cheers.

## 5. Limited-Time Operation

### 5.1 Cooperative Operation

-----

#### Matchmaking Difficulty

> Currently **not modifiable** in the current version, keep the default.

### 5.2 Solo Raid

-----

Check to enable.

### 5.3 Union Raid

-----

Check to enable.

## 6. Story Event

### 6.1 Story Event

-----

#### Current Event

Not modifiable. When a new event starts, NKAS will automatically select it after an update.

#### Stamp Sign-in

Claim daily stamp sign-in rewards.

#### Challenge

Automatically runs the Challenge stage. Requires setting up the team in advance.

#### Auto-Stage

Clears the second-to-last stage. Needs to be enabled after you have beaten the currently open second-to-last stage.

Stage Selection and Stage Difficulty must match the stages actually open in the current event.

#### Stage Selection

For mini-events, please select `Story 1`. For major events, please select `Story 2` after it is updated.

#### Stage Difficulty

Must be selected according to the currently open stage difficulty in the event. Will automatically exit if it does not match.

#### Cooperative Operation

Cooperative operation within a major event. May require adaptation based on the event.

#### Shop

Automatically buys items starting from the lottery tickets. When it has already bought the last red ball in the list, it will return to the first page to buy the title first (currently bugged).

#### Minigame

Will adapt to minigames as appropriate. If not adapted or if there is no minigame, it will be skipped automatically.

### 6.2 Story Event 2

**Same as Story Event**

## 7. Nikke Community Site Configuration

### 7.1 Cookie Configuration

-----

#### Browser UA

Default is fine.

#### Cookie

Cookie for the [blablalink](https://www.blablalink.com) website. Needs to be obtained after logging in.

---

**How to get (Automatic):**

1. Open your browser's **Manage Extensions** page and enable **Developer mode** in the top right corner. Recommended browsers: `Chrome` or `Edge`.
2. Click **Load unpacked** in the top left and select the `dev_tools\cookie` folder under the script directory.

    <img src="assets/setting/blablalink_ext1.png" alt="Extension 2" width="300">

3. Log in to `blablalink` and refer to the **Manual** guide below to change the language settings.
4. Open the extension. The default API address is `http://127.0.0.1:12271/api/nkas/config`. The IP and port can be manually modified. `nkas` is the configuration file name on the left side of the script interface.

    <img src="assets/setting/blablalink_ext2.png" alt="Extension 3" width="300">

5. The extension will automatically check the login status (Cookie integrity) upon opening. Once the check passes, click the **Sync Cookie** button.

---

**How to get (Manual):**

1. Open the website [blablalink](https://www.blablalink.com).
2. Click the language option at the top of the page and select **Traditional Chinese** or **English**.

    <img src="assets/setting/blablalink_lang1.png" alt="Language 1" width="300">

    <img src="assets/setting/blablalink_lang2.png" alt="Language 2" width="300">

3. Click the icon in the top right corner to log in to your account.
4. After logging in and returning to the `blablalink` homepage, press **F12**. In the sidebar that opens, select **Network**, and then select **Fetch/XHR**.

    <img src="assets/setting/blablalink_f12_1.png" alt="F12" width="300">

5. Click the avatar icon in the top right corner of the page, find `GetUserProfile` in the side window, and click it.

    <img src="assets/setting/blablalink_f12_2.png" alt="Profile Request" width="300">

6. Click and drag the left mouse button to select the content to the right of `Cookie`, then right-click to copy and paste it into the `Cookie` input box in `NKAS`.
7. Click and drag the left mouse button to select the content to the right of `x-common-params`, then right-click to copy and paste it into the `XCommonParams` input box in `NKAS`.

    <img src="assets/setting/blablalink_f12_3.png" alt="Cookie" width="300">

#### XCommonParams

See the **Cookie** acquisition steps above.

### 7.2 Community Site Dailies

-----

Completes the daily tasks on the Nikke community site: browse, like, check-in, comment. Requires manually configuring which post and which comment to reply to.

> ⚠️ Because the community site tasks refresh at 8:00 AM, all community site tasks will be delayed and executed randomly between `8:00 AM and 8:30 AM` on that day.

#### Remaining Gold Coins

Automatically updates the remaining gold coin amount after tasks are completed.

### 7.3 Community Site CDK

-----

By default, it will redeem the recommended CDKs from the [CDK](https://www.blablalink.com/cdk) page on [blablalink](https://www.blablalink.com).

#### Additional CDK Source

Finds unredeemed CDKs from the `Additional CDK Source` website. Recommended to enable.

#### Additional CDK Source

Not modifiable. Currently only supports CDKs from the [gamewith](https://gamewith.jp/nikke/article/show/371014) page.

### 7.4 Community Site Exchange

-----

#### Exchange Priority

Requires filling in a purchase priority. The default is `Gem_×320 > Gem_×120 > Gem_×60 > Gem_×30 > Welcome_Gift_Core_Dust_×30`, which is all gems and 30 Core Dust.

Format: `Gem_×320 > Gem_×120`, with items separated by a greater-than sign.

All available items:

  * Gem\_×320: Gem ×320
  * Welcome\_Gift\_Core\_Dust\_×30: Commander Welcome Gift: Core Dust ×30
  * Gem\_×30: Gem ×30
  * Skill\_Manual\_I\_×5: Skill Manual I ×5
  * Ultra\_Boost\_Module\_×5: Module High Booster ×5
  * Code\_Manual\_Selection\_Box\_×5: Code Manual Selection Box ×5
  * Gem\_×60: Gem ×60
  * Mid-Quality\_Mold\_×3: Mid-Quality Mold ×3
  * Credit\_Case\_(1H)\_x9: Credit Case (1H) x9
  * Core\_Dust\_Case\_(1H)\_×3: Core Dust Case (1H) ×3
  * Gem\_×120: Gem ×120
  * Mid-Quality\_Mold\_×8: Mid-Quality Mold ×8
  * Battle\_Data\_Set\_Case\_(1H)\_×6: Battle Data Set Case (1H) ×6
  * Core\_Dust\_Case\_(1H)\_×6: Core Dust Case (1H) ×6
  * Skill\_Manual\_I\_×30: Skill Manual I ×30
  * Ultra\_Boost\_Module\_×30: Module High Booster ×30
  * Code\_Manual\_Selection\_Box\_×30: Code Manual Selection Box ×30

## 8. Tools

### 8.1 Auto-climb Tower

-----

Automatically climbs the normal Tribe Tower. Stops automatically on failure.

### 8.2 Semi-auto Combat

-----

Semi-auto for pushing story maps. Story cutscenes need to be skipped manually (not yet implemented).

### 8.3 Semi-auto Event

-----

**Deprecated**

## 9. Free Packs

### 9.1 Daily Pack

-----

Runs once per day. Check to enable.

### 9.2 Weekly Pack

-----

Runs once per week. Check to enable.

### 9.3 Monthly Pack

-----

Runs once per month. Check to enable.
