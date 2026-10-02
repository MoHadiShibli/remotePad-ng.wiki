# Players and PS4 Users

Every pad plays as a player in the game. A pad's player is either a **guest** or a **real PS4 user**.

## Guests (the default)

When someone picks a pad, a guest player joins the game. Guests are named after their pad ("Remote1" for
Pad 1, "Remote2" and so on), or whatever name you give the pad in **Settings → Pads**.

Guests work for most local multiplayer games. Some games can't do everything with a guest: saving progress
for that player, playing online, or earning trophies. For those, use real PS4 users.

## Real PS4 users

1. **Create the users** on the PS4, once: Settings → Users → Create User.
2. **Sign them in** after every boot: hold the PS button, choose **Power → Switch User**, and sign in each
   user. The game's own player stays signed in.
3. **Pick them on the page**: Settings → Pads, then choose the user under **PS4 user** for each pad, and
   Save.

While that user is signed in, the pad plays as them. When they aren't, the pad plays as a guest, so it keeps
working either way. The home screen shows which: "PS4 user 1A2B3C4D", or "Guest (1A2B3C4D isn't signed in)".

If the list doesn't show a user, choose **Type an ID…** and enter the user ID that
[Apollo Save Tool](https://github.com/bucanero/apollo-ps4) shows on its About page, like `1A2B3C4D`. The page
shows how it will save the ID.

## Single-player games, or using your own user

Set **Pad 1** to the user who started the game, and choose how it combines with your DualShock:

| Use with the DualShock | What happens |
|---|---|
| **On** | Your DualShock and the page both control your player, at the same time. |
| **Off** | The page replaces your DualShock in the game. |

You still need the DualShock to start the game, because RemotePad NG only works inside games, not in the
PS4's menus.

## Games that only look for players when they start

Some games only check for controllers when they start, or on their title screen. If a game doesn't see your
pad, open **Settings → Players**, turn on **Guests join when the game starts**, and restart the game. The
guests are then in the game from the start, like with the original remotePad.

**Pads always look connected** makes the game see a controller on every pad, even while nobody uses it. Only
turn it on if a game needs it.

## Saving for one game

Settings apply right away. When you save, choose **For all games** or **Only for this game**. A game's own
settings replace the "all games" settings for that game.
