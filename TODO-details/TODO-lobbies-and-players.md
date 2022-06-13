<img src="md_images/logo.png" align="right" height="108">

## 🔹 People and lobbies (p2p Lobby detection)

**When selecting a remote crew, the list of the active lobbies for that crew should be displayed in _SecuroSurf_**.
This should give the players an idea of where the crew is currently gathering, so that they can join the correct lobby
instead of accidentally joining someone that is busy in a heist. Furthermore, **clicking on a lobby should display the
last known people in it**.

Players running the firewall will send their lobby's players list (`playing_with`) to the remote crew endpoint. In
return, they will get the list of lobbies, and the players in them, together with the rest of the JSON. The people in a
lobby are determined by each player's p2p connections. For example, if player A is playing with B and C, and player B is
playing with A and C, and player C is playing with A and B, it's easy to assume they are in the same lobby.

### Tunnel indicator

The lobby detection method should also account for cases of accidental tunneling, i.e. when the game tunnels a player
through another even if a direct connection is allowed by the firewall rules. In fact, **the firewall UI should display
whether someone is being tunneled through a crew mate**, as that will allow them to fix their connection in case they
need the best possible performance from their internet (e.g. for races or heists).

### Firewalled/unprotected indicator

The lobby detection should also cover players that aren't running the firewall. In fact, only one instance of the
firewall is necessary to communicate the list of players to the remote crew. **_SecuroSurf_ should show whether someone
is using the firewall or not**.

### Unprotected host warning

Similarly, **_SecuroSurf_ should display who is hosting the lobby, and consequently display a warning in case someone
without the firewall is hosting it**.

### Mark as friend

We can't assume that the player is friends with everybody in the crew, so people should be allowed to remember specific
names (basically "mark as friend") so that they can find them in the future.

### Player Rank

As `playing_with` is communicated to the server, a counter may be used to determine how much a player was active in the
crew and calculate a rank based on that. The player rank is just a symbolic name, and thus just a string or number, that
should reflect the actual permissions given to the individual user, such as the `can_name_lobby` described below. 

### Strict lobbies

Veteran players may mark a lobby as strict, i.e. only people running the firewall may be allowed to join. TBD

### Lobby naming

While figuring out the active lobbies is more or less trivial, giving the users the ability to name them is not.

Consider the example in which the user A is in a lobby named A_lobby, and B is in a lobby named B_lobby, if the two
users then move to the same lobby, there is no reliable way to know whether A joined B or B joined A. So which lobby
name should be retained? One of the two, or none? Or both?

If 2 players join a lobby of 4 it would make sense to use the 4 people's lobby name, given it is larger; but what if 10
people returning from a race join a lobby of 4? the lobby of 4 will have their topic forcefully changed to "Racing"?

Of course this is not acceptable. Instead, the topic of a room should be associated to a veteran player running the
firewall and "hosting" the lobby. In fact, a lobby might have multiple topics, such as "Freemode" and "Racing", simply
because there is no reliable way to avoid multiple topics for the same lobby. This permission for this functionality is
the `can_name_lobby` JSON field.

### Lobby naming delegation

If the player holding the topic wishes to leave, they can delegate the topic to another veteran player running the
firewall. Near each player there should be a button saying "Delegate Topic" if they have no topic set. If that is
clicked, the respective player will receive a message like "Wes made you host of the topic: Racing", and then "You can
either cancel the topic or delegate it to someone else".
