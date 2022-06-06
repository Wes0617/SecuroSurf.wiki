<img src="md_images/logo.png" align="right" height="108">

## 🔹 SecuroSurf 2.0

✔️ **Implement the basic firewall functionality**<br>
Implement a basic JSON-defined allow-list of IPs. Also add an option to include all LAN IPs, ie 192.168.0.0/16. If
this option is not enabled, individual LAN IPs can be allowlisted like other IPs.

✔️ **Implement T2 recognition and throttling**<br>
T2 gaming servers appear to be used as mediators for matchmaking, but also as proxy for players that can't connect in a
p2p fashion. For example, if you block a cheater's IP, they will be automatically switched to a T2 tunneled connection,
which you need to block as well if you want to get rid of the cheater. But, T2 gaming servers cannot be fully blocked,
not if you want friends to play with you. Therefore, only allow a limited amount of traffic from them, which should give
your friends a window to connect to your lobby, but keep any stranger attempting full-blown connections out. Recognize
T2 gaming servers by the small size of packets (currently 12 and 18 bytes). This functionality has precedence over
the allow-list; if disabled, the allow-list must block the packet (unless the IP is allowed, that is).

✔️ **Implement local crews and built-in session configurations**
Session configurations such as the allow-list or the T2 throttling, are defined with JSON files kept in the
application's folder. Custom configurations (i.e. "crews") should be allowed as well as built-in configurations (i.e.
"Solo"). These JSON files should contain the parameters for the firewall, but also meta-parameters such as the
update frequency.

✔️ **Implement telemetry window**<br>
The telemetry window displays the traffic as it's handled by the firewall. Packets coming from the same IP must be
grouped, e.g. "12x packets coming from 123.123.123.123" must show in a single line rather than 12. Figure out how to
group contiguous packets as appropriate.

✔️ **Implement remote crews**<br>
Except for the fact that the JSON is fetched from a URL rather than from a local file, remote crews should be identical
to local crews. The content of the JSON must be obfuscated.

✔️ **Implement status frames**<br>
Status frames should give an idea about what the application is doing, and to help solve problems. Things such as
informing the user that the program has attempted to refresh the session configuration from the source, whether that has
been a successful operation, how long before the next attempt, etc.  

✔️ **Add "wait N seconds before joining the crew" message** (related to the previous entry)<br>
This simple functionality should help users avoid the "Player no longer in session" errors, when they try to connect to
their mates before their firewall could be updated with the new IP. Roughly speaking, the firewall requires
"update_frequency" seconds to update for everybody, so the user should wait "update_frequency" seconds before joining an
existing lobby. This message must be implemented by returning the JSON session configuration for the crew together with
some flag indicating that the firewall app should show the message to the user. Such flag must be set only if the
request of the remote crew session configuration came from a different IP than the one previously known. A bell sound
should be played (optionally?) when the message is shown. 

✔️ **Implement strangers throttling**<br>
Allow a minimal amount of packets (mostly matchmaking requests) from strangers. Blocking all packets is still also a
possibility and sometimes a necessity (ie for crews that are frequently under attack), but doing that might cause
unforeseen issues in the long run, so it is better if it's avoided by default. The idea is to block the connection after
the matchmaking process has been completed, not prevent it altogether. Like with T2 throttling, this is done with
simple heuristics, e.g. "only allow 30 packets in a 60 seconds window".

⚪ **Implement session lock and Dynamic mode**
TBD

------------------------------------------------------------------------------------------------------------------------

## 🔹 SecuroSurf 2.1

⚪ **JSON user-settings**<br>
A simple JSON registry for miscellaneous user-specific configurations.

⚪ **Allow users to customize the T2 servers (depends on "JSON user-settings")**<br>
T2 servers are currently recognized by the small packet sizes. However, this is nothing more than a guess, and it might
cause problems in the future. Therefore, it should be allowed to override the T2 server IPs In the user's configuration
file. 

------------------------------------------------------------------------------------------------------------------------

## 🔹 SecuroSurf 2.2

⚪ **Active lobbies list**<br>
When selecting a remote crew, the list of the active lobbies for that crew should be displayed. This should give the
user an idea of where the crew is currently gathering, so that they can join the correct lobby instead of accidentally
joining someone that is busy in a heist. Clicking on a lobby should show the last known list of people in it. We can't
assume that the player is friends with everybody in the crew, so people should be allowed to highlight specific names
(basically "mark as friend") so that they can join them in the future. Maybe a user search could be useful as well.

------------------------------------------------------------------------------------------------------------------------

## 🔹 SecuroSurf 2.3

⚪ **Implement manual disconnect of non-firewalled users.**<br>
TBD

------------------------------------------------------------------------------------------------------------------------

## 🔹 Minor improvements

⚪ **Set and remember refresh rate (depends on "JSON user-settings")**<br>
Given how lightweight the app is, this is only going to benefit people that leave GTA running on their laptops
overnight, or people that really care about saving every penny of electric power (I do respect that). On the other hand
though, this should be very easy to implement when the JSON user-configurations "infrastructure" has been put together.
So why not? Naturally this could be implemented without the JSON bit, but having to set the value every time the app is
started is not nice.

⚪ **Remember window position (depends on "JSON user-settings")**<br>
TBD

⚪ **Add notifications, e.g. play bell sound when people join or leave (depends on "JSON user-settings")**<br>
TBD

⚪ **Custom enable-telemetry setting (depends on "JSON user-settings").**<br>
E.g. always enabled, disabled if minimized, always disabled.

⚪ **Add transfer rate in the telemetry window**<br>
TBD

------------------------------------------------------------------------------------------------------------------------

## 🔹 Future versions

⚪ **Switch to a better GUI toolkit. Possibly [libui](https://github.com/libui-ng/libui-ng). Any suggestions?**<br>
TBD

⚪ **Port the project to Rust**<br>
For performance and for the updated WinDivert bindings.

⚪ **Update PyDivert**<br>
TBD
