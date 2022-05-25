<h1>
    <img src="md_images/logo.png" align="left" height="108">
    SecuroSurf
</h1>

<p><b>TODO & Changelog</b></p>

------------------------------------------------------------------------------------------------------------------------

**Jump to:** 🔹 [TODO](#todo) 🔹 [Changelog](#changelog)

------------------------------------------------------------------------------------------------------------------------

## TODO

_What's cooking? Let me know._

------------------------------------------------------------------------------------------------------------------------

### 🔹 SecuroSurf 2.0

✔️ **Implement the basic firewall functionality**

✔️ **Implement T2 recognition and throttling**

✔️ **Implement telemetry window**

✔️ **Implement local crews**

✔️ **Implement remote crews**

✔️ **Implement status frames**

⚪ **Add "wait N seconds before joining the crew" message**<br>
This simple functionality should help users avoid the "Player no longer in session" errors, when they try to connect to
their mates before their firewall could be updated with the new IP. Roughly speaking, the firewall requires
"update_frequency" seconds to update for everybody, so the user should wait "update_frequency" seconds before joining an
existing lobby. This message must be implemented by returning the JSON session configuration for the crew together with
some flag indicating that the firewall app should show the message to the user. Such flag must be set only if the
request of the remote crew session configuration came from a different IP than the one previously known. A bell sound
should be played (optionally?) when the message is shown. 

⚪ **Implement session lock and Dynamic mode**

------------------------------------------------------------------------------------------------------------------------

### 🔹 SecuroSurf 2.1

⚪ **JSON user-settings**<br>
A simple JSON registry for miscellaneous user-specific configurations.

⚪ **Allow users to customize the T2 servers (depends on "JSON user-settings")**<br>
T2 servers are currently recognized by the small packet sizes. However, this is nothing more than a guess, and it might
cause problems in the future. Therefore, it should be allowed to override the T2 server IPs In the user's configuration
file. 

------------------------------------------------------------------------------------------------------------------------

### 🔹 SecuroSurf 2.2

⚪ **Active lobbies list**<br>
When selecting a remote crew, the list of the active lobbies for that crew should be displayed. This should give the
user an idea of where the crew is currently gathering, so that they can join the correct lobby instead of accidentally
joining someone that is busy in a heist. Clicking on a lobby should show the last known list of people in it. We can't
assume that the player is friends with everybody in the crew, so people should be allowed to highlight specific names
(basically "mark as friend") so that they can join them in the future. Maybe a user search could be useful as well.

------------------------------------------------------------------------------------------------------------------------

### 🔹 SecuroSurf 2.3

⚪ **Implement manual disconnect of non-firewalled users.**<br>
TBD

------------------------------------------------------------------------------------------------------------------------

### 🔹 Minor improvements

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

### 🔹 Future versions

⚪ **Switch to a better GUI toolkit. Possibly [libui](https://github.com/libui-ng/libui-ng). Any suggestions?**<br>
TBD

⚪ **Port the project to Rust**<br>
For performance and for the updated WinDivert bindings.

⚪ **Update PyDivert**<br>
TBD

------------------------------------------------------------------------------------------------------------------------

## Changelog

### 🔹 SecuroSurf 1.0
Legendary experimental version that was never made available to download.
