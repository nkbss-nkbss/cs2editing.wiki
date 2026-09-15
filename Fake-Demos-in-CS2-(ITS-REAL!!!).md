<details> 
<summary> Rikki configs </summary>

## Installation 
1. Download the configs: https://github.com/eirisocherry/cs2-editing/releases
2. Extract them to `..\Counter-Strike Global Offensive 730\game\csgo\cfg`
3. Adjust `_reset.cfg` to your needs, so you can reset the game settings at any time
</details>

<details>
<summary> Launch options </summary>

`
-insecure -console -language english
`

> `-insecure` disables VAC
>
> `-console` enables console
>
> `-language english` sets your game language to English
>
> # NOTE
> I use configs through HLAE - it's much more convenient, since the configs won't affect the main game. Below i explain, how to do it.

### Usage

1. After launching game, open console with `~`

2. Type `exec _fake` - you can see many commands that may be used

3. Type `map ...` - any map you want (FROM OFFICIALS)

4. After joining map, press `[BACKSPACE]` to kick all bots

5. Then press `[F1]` to restart round

> If you want ajust config, change `_fake.cfg`

</details>

<details>
<summary> Main cores </summary>

## Preparing

You can read full guide here: https://docs.cssharp.dev/docs/guides/getting-started.html

> Create folder `addons` in `..\Counter-Strike Global Offensive 730\game\csgo`
>
> It should look like `..\Counter-Strike Global Offensive 730\game\csgo\addons` - this is our main folder for this step.
>
> **ALSO** make backup for `gameinfo.gi` and name it how you want. For me, it would be `gameinfo_original.gi'

Change `gameinfo.gi`: under `Game_LowViolence` add line: 
```
Game csgo/addons/metamod
```
This should looks like this https://docs.cssharp.dev/images/gameinfogi-example.png

## Metamod

1. Download Metamod 2.0.0.1411 from https://github.com/alliedmodders/metamod-source/releases

2. Extract `addons` folder and merge with `..csgo\addons` folder

3. Run CS2, open console and type `meta list` to see if Metamod loaded

## Counter-Strike Sharp

1. Download latest release from https://github.com/roflmuffin/CounterStrikeSharp/releases/

> ## NOTE
>
> You must download the `with-runtime` version!

2. Extract `addons` folder and merge with `..csgo\addons` folder

3. Run CS2, open console and type `meta list`. If it looks like this, everything is set up:

```
meta list
Listing 1 plugin:
  [01] CounterStrikeSharp (0.1.0) by Roflmuffin
```
## Grant your account with admin permissions

Full guide: https://docs.cssharp.dev/docs/admin-framework/defining-admins.html

1. Get your SteamID here - just paste your profile link: https://steamid.io/

2. Create `admins.json` in `..Counter-Strike Global Offensive 730\game\csgo\addons\counterstrikesharp\configs`

3. Open `admins.json` and paste code below. Change nickname and SteamID for yours:

```
{
	"Nickname": {
		"identity": "STEAM_0:0:000000000",
		"flags": ["@css/changemap", "@css/generic"]
	}
}
```

4. Save changes

## Another setup

Edit `..\Counter-Strike Global Offensive 730\game\csgo\addons\counterstrikesharp\configs\core.json` and set `FollowCS2ServerGuidelines` to `false`

</details>

<details>
<summary> Plugins </summary>

<details>
<summary> Server skinchanger </summary>

## Download

Download latest release: https://github.com/ianlucas/cs2-inventory-simulator-plugin

## Installation

Extract `addons` folder to `..\Counter-Strike Global Offensive 730\game\csgo`

## Usage

1. Sign in https://inventory.cstrike.app/ with a steam account you play on, craft any skins you like and equip them

2. Close CS2 and launch again: after joining map, you must see skins

</details>

<details>
<summary> Bot Controller (Bot Mimic for Source2) </summary>

## Download

Download latest release from https://github.com/XBribo/CS2-Bot-Controller/releases

**ATTENTION:** download - `CSS API`, `MM` for your system and `SW2 API`.

## Installation

Extract `addons` folder from every archive to `..\Counter-Strike Global Offensive 730\game\csgo`

## Usage

Launch CS2, after joining the map add bot with `[<]` (adds CT) or `[>]` (adds T). If bot have custom model (paid agent), everything should be working.

## Recording, replaying

### Recording

1. Type to chat `!record [name]`. One record = one movement = one replay bot

> `[name]` - name of recording


2. Walk around map as you want

3. When finish, type to chat `!stoprecord`

### Replaying

1. Open console, type `status`. You should see table - find your bot and check `ID` number. Remember it.

2. Type to chat `!replay <id> [name]`

> `<id>` - your bot id
>
> `[name]` - name of recording

3. Bot should replay your movement

</details>

</details>

<details>
<summary> How to disable plugins (if you want join VAC servers) </summary>

## Change

1. Find your updated `gameinfo.gi`. Rename it as you wish. For me, it will be `gameinfo_fake.gi`

2. Rename `gameinfo_original.gi` to 'gameinfo.gi`

3. You can join VAC servers. If still not, verify game files through Steam

</details>

<details>
<summary> How to launch CS2 through HLAE? </summary>

> ## NOTE
> this part will NOT explain recording and etc. I explain ONLY fake demos through HLAE

## Preparing
1. Download latest release from https://github.com/advancedfx/advancedfx/releases

2. Create any folder (preferrably without cyrillic) anywhere and copy path.

## Setting up HLAE

1. Launch HLAE.exe

2. `File` -> `Launch CS2` 

3. Fill empty spaces:

> file cs2.exe: `Browse...` -> `..\Counter-Strike Global Offensive 730\game\bin\win64\cs2.exe`
>
> Parent folder for moviemaking config - check, paste your folder from preparing step 2 
>
> Resolution - any, really any
>
> Launch options: `-console +sv_lan 1 -language -insecure`
>
> Save changes - check

</details>