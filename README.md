# Freedom Runners

A free 3D endless runner that plays in your browser. You are an ostrich on the run, and a police bear is right behind you. Grab the bitcoins, jump over trouble and see how far you can get!

### ▶ [Play the game](https://samalkahansana.github.io/Freedome-Runners/)

No download and no sign-up needed.

[![The start screen: the police bear chasing the ostrich](fr_ss.jpg)](https://samalkahansana.github.io/Freedome-Runners/)

## How to play

| Move | Phone | Keyboard |
|---|---|---|
| Change lane | Swipe left or right | ← → or A D |
| Jump | Swipe up | ↑, W or Space |
| Dive | Swipe down | ↓ or S |
| Pause | Pause button | P |

The game and its music get faster the longer you run. You can change the sound and music volume in Settings.

## The maps

- **The valley:** climb, dodge and jump over rolling banks.
- **Inside the bank:** get past ATMs and bank workers, and grab the money bags.
- **The sky:** the bitcoin price goes up, and there are bitcoins everywhere. Watch out for birds, planes and whirlwinds.
- **The crash:** the bitcoin price goes down. Look out for falling rocks and earthquakes.

## Power-ups

- **Lightning** pulls bitcoins to you.
- **Surfboard** saves you from one crash.
- **x2** doubles your bitcoins.
- **Jetpack** flies you up to the sky map.
- **Red minus** takes bitcoins away, so avoid it!

## Built with Nostr

There is no game server and no score database. Best runs are signed with the player's own Nostr key and saved on Nostr relays, and the leaderboard is read from those relays.

- Sign in with a Nostr browser extension, or play as a guest with a key the game makes for you.
- You can choose your own relays in the game.
- **Your key is your music.** The tune in the game is made from your Nostr public key, so every player has their own. Tap the note next to a name in Top runners to hear theirs.
- Scores are public, so anyone can see them.
- Your guest key stays in your browser. Never share your secret key with anyone.

## Good to know

The bitcoins are only points and the bitcoin price in the game is made up. No real money is involved.

## Run it yourself

The whole game is one file. Download `index.html` and open it in a browser.

## Thanks to

- [three.js](https://threejs.org) for the 3D graphics (MIT License)
- [nostr-tools](https://github.com/nbd-wtf/nostr-tools) for Nostr (public domain)
- FluidR3 sound set by Frank Wen, for the instruments in the music (MIT License)
- The roar is made from CC0 recordings from [OpenGameArt](https://opengameart.org)
- The Lilita One and Nunito fonts (SIL Open Font License)
