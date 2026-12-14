# Tonk online

A five-card Tonk game that runs entirely in the browser. One player hosts a
table, the others join with a five-character code, and the three computer
players (Ruby, Hank and Pearl) can fill empty seats. It also plays on a single
device, alone or passed round between up to three people.

## Files

| File | What it is |
|---|---|
| `index.html` | The game: home screen, local play, online play and the computer players |
| `rules.html` | The full rules, linked from every screen of the game |
| `version.txt` | The name of the newest version, so an open page can tell it is out of date |
| `peerjs.min.js` | PeerJS 1.5.5, the library that connects the browsers to each other |
| `PEERJS-LICENSE.txt` | The licence for PeerJS (MIT) |

Keep `index.html`, `rules.html` and `peerjs.min.js` in the same folder. Nothing needs to be
installed or built.

## Seeing the newest version

Browsers and GitHub Pages both keep copies of the page for a while, so after an
update you may still get the old one. The version is shown at the bottom of the
page. When a newer one has been uploaded, a bar appears at the top with a
**Load the new version** button. A hard refresh also works: Ctrl+Shift+R on
Windows, Cmd+Shift+R on a Mac. Everyone at an online table should be on the
same version.

## The home screen

The page opens on three choices:

- **Play local**: on this device, alone or passed between up to three people.
- **Host a table**: type your name to open an online table.
- **Join a table**: type your name and the host's code.

## Playing online

1. Everyone opens the same web address.
2. The host types a name under **Host a table** and presses **Host**. A code appears.
3. The host tells the others the code. Each of them types a name and the code
   under **Join a table**, then presses **Join**.
4. The host ticks any computer players to add and presses **Start new game**.

The host's browser runs the game and sends each player only their own cards.

- The host must keep the page open. If the host leaves, the table closes.
- A player who loses the connection is played by the computer until they join
  again with the same name and code.
- Only the host can deal, change the stakes or start a new game.

## If two players cannot connect

The browsers connect directly to each other. A free public service
(the PeerJS cloud server) introduces them at the start. Two things can go wrong:

- The public service is busy or unreachable. Wait a moment and try again.
- A player is on a network that blocks direct connections, which happens on
  some office, school and mobile networks. Trying from a home connection
  usually works.

## House rules

They are in `rules.html`, reached from the **Rules** link at the top of every screen.
