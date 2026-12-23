# Pixel Crypt

A third-person 3D roguelike in one HTML file. Slide, bunny hop and fight through a new map every run, and take weapons from the bosses.

Play it: https://porqueijjmzm1.github.io/pixel-crypt/

## What is in it

- Six maps: the crypt, the plains, the frozen peaks, the sunken dunes, the ember pits and the coliseum. Hover over one in the menu to see it move.
- Four difficulties: Easy, Normal, Hard and Nightmare. Nightmare unlocks when you beat all nine bosses in one run on Hard, in either mode.
- Nine bosses, each dropping its own weapon with a signature move.
- Every hit fills the bar under a boss's health. Fill it to stagger the boss, then get close and attack for a critical hit.
- Bleed, poison, burn and frost, for you and against you. Tinted enemies carry one, and big elites drop weapons that use them: the Blood katana, the Plague mace and the Frost crossbow.
- Over forty upgrades and abilities.
- **Boss rush**: all nine bosses in a row, with upgrades between fights.

## PvP

One on one in the coliseum, best of three rounds. Both players pick from all 14 weapons, and in duels every weapon has its own damage, set for a 100 health player.

- **Find an opponent** pairs you with whoever else is searching.
- **Duel a friend** gives you a link and a 5-letter code.
- **Training** is the same fight against a bot: Rookie, Fighter, Champion or Demon.

Duels connect the same way as multiplayer below, so an opponent, including a stranger from the search, can see your IP address.

## Multiplayer

Pick **Play with friends**, host a game and send the link or the 5-letter code to up to 3 people. The host's browser runs the world, so the run ends if the host closes the page. Connections are direct (WebRTC through PeerJS), which means players can see each other's IP address. If a network blocks direct connections, the game switches by itself to an encrypted relay through a public MQTT server, with slightly more delay.

## Phones and tablets

Open the same page on a touch screen: left thumb moves, right thumb looks, buttons do the rest, and attacks aim themselves. Works sideways and upright, and can be added to the home screen.
