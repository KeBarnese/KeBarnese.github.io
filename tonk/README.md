# Tonk online

A five-card Tonk game that runs entirely in the browser. One player hosts a
table, the others join with a five-character code, and the three computer
players (Ruby, Hank and Pearl) can fill empty seats. It also plays on a single
device, alone or passed round between up to three people.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game: page, rules, computer players and online play |
| `peerjs.min.js` | PeerJS 1.5.5, the library that connects the browsers to each other |
| `PEERJS-LICENSE.txt` | The licence for PeerJS (MIT) |

Keep `index.html` and `peerjs.min.js` in the same folder. Nothing needs to be
installed or built.

## Playing online

1. Everyone opens the same web address.
2. The host types a name and presses **Host a table**. A code appears.
3. The host tells the others the code. Each of them types a name and the code,
   then presses **Join**.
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

They are listed on the page itself, in the "Rules in this game" panel.
