---
layout: default
title: Patch Notes
permalink: /patch-notes
menu: About
num: 1
type: fullpage
---
#### SAMMI 2026.7.0

====================================
   SAMMI 2026.7.0 (December 2026)
====================================


[SAMMI Core]
-------------------------------------

New Features:

- Added a "Twitch Ext" category to the side menu with a link to install the extension and a link to its documentation
- Added "Hide Disabled Decks" to the SAMMI Settings under UI and Beauty (off by default)
  - Disabled decks disappear from the deck overview, inside folders as well
  - The companion option "Show Hidden Decks in Search" (on by default) keeps hidden decks findable through the deck search, so you can still reach one without turning the option off. The deck search is a SAMMI Pro feature, so without Pro the only way back to a hidden deck is unticking "Hide Disabled Decks"


New Commands:

- "INI: Save Boolean" - Saves a boolean to a key in an INI file, stored as 0.000000/1.000000 so it stays compatible with "INI: Load Number"
- "INI: Load Boolean" - Loads a key from an INI file and saves it as a boolean variable, 0.000000 becomes false and 1.000000 becomes true
- "Array Reverse" - Flips the order of an array
- "Array Unique" - Removes duplicate entries from an array, optionally ignoring upper and lower case
- "Array Slice" - Copies a range out of an array into another array. Negative positions count from the end, so -1 is the last entry
- "Array Math" - Sum, Mean, Max or Min over all numbers in an array


New Triggers:

- "Twitch Extension - Power Unlock" - Runs when the Twitch Extension backend reports an unlocked Power. Filtered by a Minimum/Maximum Power range like the Bits trigger


Improvements:

- The "Twitch Extension" trigger is now "Twitch Extension - Redemption" and works exactly as before. Existing buttons keep running, only the name in the trigger list changed
- The Trigger Pull Data list for "Twitch Extension - Redemption" now offers "Event Id" and no longer offers "User Name", which the extension never sent
- All YouTube triggers now have a "Raw Data" pull value containing the complete unfiltered payload YouTube sent for that event, so you can read fields SAMMI does not map yet
- "Pull Wildcard" has a new "Save As Number" checkbox that converts the pulled wildcard into a number, using the same conversion as "String to Number" - text without any leading digits becomes 0
- "Array Find Value" has a new "Case Insensitive" checkbox, so text entries are found regardless of upper or lower case
- New "YouTube Super Chat" and "YouTube Super Sticker" triggers now default to a Maximum of 500000000 instead of 1000000 - the amount is in micros, so the old default ignored every Super Chat above a single dollar. Existing triggers keep their own range
- Removing a Twitch account now asks before it happens and offers "Relink Account Instead" as an answer


UI Changes:

- "Only buttons with stored variables" in the Variable Viewer is now enabled by default, so the list no longer starts out full of buttons without any variables - uncheck it to see every button
- The Variable Viewer now remembers that checkbox across restarts, just like the sorting option
- The "Case Sensitive" and "Allow Wildcard" checkboxes in a trigger box now move aside for long trigger names instead of being drawn on top of them


Bug Fixes:

- Fixed SAMMI crashing whenever a viewer sent a YouTube Jewels gift - the gift data is read from the correct place in the payload now
- "YouTube Jewels" now fills "Gift Duration Seconds" correctly and has three new pull values: "Gift Duration" (the raw value, for example "3s"), "Display Message" and "Gift Details" (an object with the complete unmodified gift data from YouTube)
- An unexpected YouTube payload can no longer crash SAMMI - every YouTube trigger now falls back to empty values for missing fields instead, and "Raw Data" still shows what was actually received
- "YouTube Super Chat" and "YouTube Super Sticker" delivered their amount as text, so the trigger's Min/Max range compared it as text and could drop a matching event. The amount is a number now, which also makes it usable for maths
- The "Twitch Extension - Redemption" trigger added a "From Channel Id" value that a real redemption never has - neither Twitch Extension trigger invents a channel for it now
- Fixed long alerts running off the side of the window and over whatever sat behind it. Alerts now wrap onto as many lines as they need, while the alert log keeps one line per entry
- Fixed a bug where if the Twitch token that no longer matches SAMMI's Client ID, it produced the same EventSub error around forty times over, once per event type. Repeats only go to the log now, and the single alert you get names the account and what to do about it


[SAMMI Bridge]
-------------------------------------

Improvements:

- The "Jewels" test trigger now sends the same values as a real YouTube gift, including the new "Gift Details", "Gift Duration", "Display Message" and "Raw Data" pull values
- All YouTube test triggers whose live payload we could capture now send a "Raw Data" value rebuilt in YouTube's own format: Chat Message, Member, Member Renewal, Super Chat, Super Sticker, Jewels, Membership Gift Sent and Membership Gift Received
- The "Member" test trigger was missing "Message" and "Months", and "Member Renewal" never sent the month count the trigger's Min/Max range is compared against - both match the live trigger now
- The "Super Sticker" test trigger was missing "Tier" and showed the raw micros amount as its display string instead of a formatted price
- The "Twitch Extension - Redemption" test trigger now sends exactly the same values as a real redemption, including the new "Event ID" - a button you build against the test keeps working once viewers press it for real. "User Name" is gone, because the extension never sent it
- New "Twitch Extension - Power Unlock" test trigger. Pick one of the extension's nine Power packages and it sends exactly what that purchase sends live, down to the bonus Power
- The Bridge now announces its version to the extension backend when it connects. The backend only sends Power Unlock events to a Bridge that can route them, so an older Bridge no longer fires them on the Redemption trigger
- The Bridge now reads a "Kind" field from the extension backend to decide between the Redemption and the Power Unlock trigger. Without that field everything stays a redemption, so older backends are unaffected
- The "Twitch Extension WebSocket" box in the Bridge's Settings tab now names the Twitch account it is connected as, so a Bridge sitting on the wrong default channel no longer looks like a dead connection


Bug Fixes:

- The "Twitch Extension - Redemption" trigger never delivered "Event ID" for real redemptions, so a redemption could not be matched against its entry in the extension's redemption log
- Updated the Bridge's icon font to Font Awesome 6.7.2. The old version declared the wrong size for 371 of its icons, which flooded the browser console with "Glyph bbox was incorrect" warnings



[Special Thanks]
-------------------------------------

Legendary Supporter:

- Zen Sherpa
- Anonymous Supporter

Prime Supporter:

- LosPigeon
- Youji
- healtheundying_pbp
- krackatoa
- peacedubz
- pepewuhu
- pumpkinpetty

#### SAMMI 2026.6.0

====================================
   SAMMI 2026.6.0 (September 2026)
====================================


[SAMMI Core]
-------------------------------------

New Features:

- Added GIF Keyboard support to Twitch Chat Message triggers
  - The new "GIF List" pull value contains GIF positions, IDs, and the unmodified full URL provided by Twitch
  - "Message No Emotes" now also removes GIFs from chat messages


New Commands:

- "YouTube: Get Member List" - Retrieves all current active channel members and saves their channel and membership details as an array of objects (Currently not working yet, still waiting for additional permissions from YouTube)
- Added the old "Play Sound Effect" command as "Play Sound Effect (Deprecated)" to replicate the exact old behaviour from before the rework for users wanting to use the old limited functionality (only available in Dev Mode)


New Triggers:

- "YouTube Jewels" - Runs when a viewer redeems Jewels for a YouTube Live gift
- "YouTube Membership Gift Sent" - Runs when a viewer gifts YouTube channel memberships
- "YouTube Membership Gift Received" - Runs for every viewer who receives a gifted YouTube channel membership
- "YouTube Members-only Chat" - Runs when YouTube enables or disables members-only chat; filter by Started or Ended
- "YouTube User Banned" - Runs when a moderator bans a YouTube Live chat user
- "YouTube Poll" - Runs when a YouTube Live poll opens or closes; filter by Started or Closed


Improvements:

- "Wait For Dialog" can now display its choices in a dropdown list.
- Color boxes now accept RGB hex values and variable values, for example `/$myColor$/` resolving to `FF00FF`.
- "Modify Button/Group" now edits the currently executing button when Button/Group ID is empty.
- "Play Sound Effect" now resolves relative sound paths from the SAMMI folder, for example `music/test.mp3`.


Bug Fixes:

- Fixed a memory leak where every matching Channel Point Redemption and Custom Power-Up trigger left an object behind that was never freed
- "Deactivate Event Log" in the SAMMI Settings is now enabled by default, since stored events keep using memory until the log is cleared - uncheck it to get the Log button back


[SAMMI Pro]
-------------------------------------

New Commands:

- "Delete Scene" - Deletes an OBS scene


[SAMMI Bridge]
-------------------------------------

Improvements:

- Added test triggers for all new YouTube events: Jewels, Membership Gift Sent and Received, Members-only Chat, User Banned and Poll
- Added a test trigger for Twitch Mod Anniversary
- Twitch Chat Message test triggers can now include an EventSub GIF fragment and its matching IRC-compatible GIF List entry


[Special Thanks]
-------------------------------------

Legendary Supporter:

- Zen Sherpa
- Anonymous Supporter

Prime Supporter:

- LosPigeon
- Youji
- krackatoa
- peacedubz
- pepewuhu
- pumpkinpetty

#### SAMMI 2026.5.0

====================================
   SAMMI 2026.5.0 (July 2026)
====================================


[SAMMI Core]
-------------------------------------

New Features:

- Added folders to SAMMI, allowing you to group your decks
  - Folders can be reordered with decks and can use custom folder images
  - Folder data is stored separately from deck JSON data
  - You can leave a folder with the Back tile or "ESC" on the main screen
- Meld support has been officially added to SAMMI
- The button settings now have a new option called "Expose Payload".
  This is turned on by default for all new buttons (and disabled for all old ones for compatibility reasons).
  While this feature is on, on the button execution, the trigger payload is always saved as "payload" object, allowing you to use variables like "/$payload.user_name$/" without having to use a trigger pull value first
- Added a new option to the settings menu to turn on button borders in SAMMI itself
- Added multi-button selection in the Deck Editor
  - Hold "CTRL" and click buttons to build a selection
  - "CTRL" + click again to deselect individual buttons
  - Clicking an already-selected button without "CTRL" keeps the full selection and starts a drag from that button
  - All selected buttons can be dragged and moved together while respecting grid boundaries and collision rules
  - "CTRL + C" copies all selected buttons, pasting via right-click preserves their relative positions
  - "DELETE" removes all selected buttons at once
  - Undo and Redo work correctly with all multi-button operations
- Added a dedicated "SAMMI Supporters" page showing everyone supporting SAMMI on Patreon, grouped by their Patreon tiers instead of listing them on the about page


New Commands:

- "Twitch: Edit Reward" - New combined command replacing the old "Twitch: Edit Reward" and "Twitch: Extra Edit Reward", with an optional "Save Variable As" output for the updated reward object
- "Zip Folder" - Compresses a folder into a ZIP archive, with support for relative and dynamic file paths
- "Unzip Files" - Extracts a ZIP archive into a target folder, with support for relative and dynamic file paths
- "Control Replay Buffer" - Controls the OBS Replay Buffer with a Start / Stop / Toggle dropdown
- "Save Replay Buffer" - Saves the current Replay Buffer contents to a file
- "Get Replay Buffer Status" - Checks whether the OBS Replay Buffer is currently active
- "Get Last Replay Buffer" - Retrieves the file path of the last saved Replay Buffer recording
- "Control Virtual Camera" - Controls the OBS Virtual Camera with a Start / Stop / Toggle dropdown
- "Get Virtual Camera Status" - Checks whether the OBS Virtual Camera is currently active 
- "Set Studio Mode Scene" - Sets the Preview scene in OBS Studio Mode without changing the Program output
- "Activate Studio Mode Scene" - Triggers the Studio Mode transition, moving the Preview scene to Program
- "Get Studio Mode Scene" - Retrieves the name of the current Preview scene in OBS Studio Mode
- "Get Stream Status" - Retrieves the current OBS stream status including uptime, congestion, and bytes sent
- "Get Recording Status" - Retrieves the current OBS recording status including timecode, pause state, and file size
- "Get Stats" - Retrieves OBS performance statistics: CPU usage, RAM, FPS, disk space, and frame data
- "Meld: Connect" - Connects SAMMI to Meld Studio's WebChannel API
- "Meld: Disconnect" - Disconnects SAMMI from Meld Studio
- "Meld: Send Command" - Sends a raw Meld command, such as screenshot, streaming, recording, replay, or virtual camera actions
- "Meld: Streaming" - Starts, stops, or toggles streaming in Meld Studio
- "Meld: Recording" - Starts, stops, or toggles recording in Meld Studio
- "Meld: Show Scene" - Switches Meld Studio to the selected scene
- "Meld: Set Staged Scene" - Sets the selected scene as the staged scene in Meld Studio
- "Meld: Show Staged Scene" - Shows the currently staged scene in Meld Studio
- "Meld: Change Track Mute" - Toggles, mutes, or unmutes a selected track in a selected scene
- "Meld: Change Track Monitoring" - Toggles, enables, or disables monitoring for a selected track in a selected scene
- "Meld: Set Track Volume" - Sets the volume of a selected track in a selected scene
- "Meld: Layer Toggle Visibility" - Toggles visibility for a selected layer in a selected scene
- "Meld: Toggle Effect" - Toggles a selected effect on a selected layer
- "Meld: Set Properties" - Sets a custom Meld layer property value, such as visible, width, height, text, url, source, or rotation
- "Meld: Control Widget" - Sends a Meld widget event with an optional JSON payload
- "Meld: Call Function" - Calls a function on a selected Meld layer, with optional JSON arguments
- "Meld: Get Status" - Saves the current Meld connection and session status as an object
- "Meld: Set Track Position" - Sets the playback position of a selected track in a selected scene
- "Meld: Take Screenshot" - Takes a normal or vertical screenshot in Meld Studio
- "Meld: Layer Change Visibility" - Sets a selected layer to visible or hidden
- "Meld: Event Pull" - Pulls values from a Meld trigger payload into a variable
- "Meld: Replay" - Shows or dismisses Meld Replay
- "Meld: Record Clip" - Records a clip in Meld Studio
- "Meld: Toggle Virtual Camera" - Toggles the Meld Studio virtual camera
- "Meld: Control Media" - Plays or pauses a selected media layer
- "Meld: Set Size" - Sets the width and height of a selected layer
- "Meld: Set Position" - Sets the X and Y position of a selected layer
- "Meld: Set Visibility" - Sets a selected layer to visible or hidden
- "Meld: Set Rotation" - Sets the rotation of a selected layer
- "Meld: Set Text" - Sets the text value of a selected text layer
- "Meld: Set URL" - Sets the URL of a selected browser layer
- "Meld: Set Source" - Sets the file source of a selected layer
- "Meld: Set Media Source" - Sets the media file source of a selected layer
- "Meld: Set Layer Name" - Renames a selected layer


New Triggers:

- "Meld Trigger: Connected" triggers when SAMMI connects to Meld Studio
- "Meld Trigger: Disconnected" triggers when SAMMI disconnects from Meld Studio
- "Meld Trigger: Session Changed" triggers when Meld Studio reports a session update
- "Meld Trigger: Scene Changed" triggers when the current Meld scene changes
- "Meld Trigger: Layer Created" triggers when a new layer is created in Meld Studio
- "Meld Trigger: Layer Removed" triggers when a layer is removed in Meld Studio
- "Meld Trigger: Scene Created" triggers when a new scene is created in Meld Studio
- "Meld Trigger: Scene Removed" triggers when a scene is removed in Meld Studio
- "Meld Trigger: Streaming Changed" triggers when Meld Studio's streaming state changes
- "Meld Trigger: Stream Started" triggers when streaming starts in Meld Studio
- "Meld Trigger: Stream Stopped" triggers when streaming stops in Meld Studio
- "Meld Trigger: Recording Changed" triggers when Meld Studio's recording state changes
- "Meld Trigger: Recording Started" triggers when recording starts in Meld Studio
- "Meld Trigger: Recording Stopped" triggers when recording stops in Meld Studio


Improvements:

- "Wait For User Choice", "Wait For User Input", "Wait For Dialog" and "Popup Message" no longer freeze all running buttons
  - Only the current button is paused while the dialog is open
  - All other buttons continue running normally in the background
  - The old behavior (freezing all buttons) can be restored individually per command in "SAMMI Settings"
- Reworked the Button appearance menu, allowing you to now configure even more options, for example:
  - Text Font Color
  - Border Color
  - Font Shadow
- Updated the "Modify Button / Group" command to support the new parameters (Deck Apps will need to be updated to support this)
- Added support for multiline commands, allowing command boxes to take more than 1 line
- Added support for command row width arrays and row height arrays
- Added a new "Save as number" checkbox to the "CSV: Get Box" command that allows you to directly save the value as a number
- "Play Sound Effect" now has full OGG support, on par with MP3 and WAV
  - Added playback support for OGG Opus files (previously only OGG Vorbis could be played)
  - OGG files now play on any selected output device
  - OGG files now fully support stop, volume (including fades) and playback speed
- The Variable Viewer now lets you select text directly with the mouse, in addition to the existing copy buttons
  - Left-click and drag to highlight any text, then press "CTRL + C" to copy it
  - Double-click selects a word, triple-click selects the whole line
- OBS and Meld scene dropdowns now support "Current Scene" and "Previous Scene" aliases
- "Twitch: Edit Reward" (old, cmd 186) and "Twitch: Extra Edit Reward" (cmd 231) are now deprecated — replaced by the new combined "Twitch: Edit Reward" command
- Twitch commands now validate string field lengths against Twitch API limits before sending the request. If a value is too long, a warning alert is shown and the string is automatically truncated so the command does not fail silently. Affected commands and limits:
  - "Twitch: Create Poll" — title: 60 characters, each choice: 25 characters
  - "Twitch: Modify Channel Info" — stream title: 140 characters, each tag: 25 characters
  - "Twitch: Send Announcement" — message: 500 characters
  - "Twitch: Ban User" / "Twitch: Timeout User" — reason: 500 characters
  - "Twitch: Edit Reward" — title: 45 characters, description: 200 characters
- Added a "Sidebar Min Columns" setting under "Interface" in "SAMMI Settings", allowing you to control at what window width the sidebar expands (default: 3 columns).
- Added a "Verify Commands on Save" setting under "General" in "SAMMI Settings" (default: enabled). When disabled, SAMMI skips checks for empty Save Variable boxes and duplicate Case statements when saving a button
- Deck App button payloads now include "border", "border_color", "font_color", and "font_shadow"
- Added a new "message_no_emotes" trigger pull value to the following triggers, containing the message text with all emotes (including bits) removed:
  - "Twitch Chat Message"
  - "Twitch Announcement"
  - "Twitch Bits"
  - "Twitch Default Power-Ups"
  - "Twitch Automatic Reward Redemption"
- Added a "Mod Anniversary" event to the Twitch Moderation trigger, fired when a moderator celebrates their mod anniversary in chat, with its own trigger pull values
- Added subcategories to the Twitch, YouTube, and SAMMI Pro categories in the "Button Command Editor" for faster navigation
- Extension commands are now sorted alphabetically in the command search and Extension Commands menu, while favorite commands remain prioritized in search


New Global Variables:

- New "Meld" variable that contains various information about your meld connection as well as Meld studio


UI Changes:

- Updated the design of the following menus
   - "Color Picker"
   - "Button Appearance"
   - "Trigger" menu
   - "Deck Editor"
   - "Button Editor"
- The Twitch, OBS, YouTube and Meld Studio buttons have been replaced by a shared connection button
- Added Button Icons in many buttons for easier navigation
- Updated many menu buttons to grow and position themselves depending on the text content
- Standardized button placement across all menus: Save/Confirm is always on the right, Cancel/Close is always on the left
- Reworked the about page to use the remaining space more efficiently
- Updated the default popup color preset for better contrast and readability


Bug Fixes:

- Fixed missing translations in several places across the UI
- Fixed "Play Sound Effect" silently not playing certain files (such as some MP3s) when no audio device was selected, by switching to a more compatible audio output and falling back automatically when a device or driver rejects playback
- Fixed a bug where the Button Editor scrollbar could be scrolled past the bottom of the content using the mouse wheel
- Fixed a bug where the Variable Viewer scrollbar could be scrolled past the bottom of the content using the mouse wheel
- Fixed a bug where long string values in the Variable Viewer (such as minified JSON without spaces) ran off the side of the window instead of wrapping; long values now wrap to the window width
- Fixed a bug where the Trigger window could be scrolled when its content already fit or past the bottom of the content using the mouse wheel
- Fixed a bug where Trigger window dropdown fields could keep a stale text cursor or selection overlay after choosing another dropdown option
- Fixed a bug where the About window would immediately close itself before the page had finished loading
- Fixed a bug where button borders were not working correctly
- Fixed a bug where Twitch accounts wouldn't display correctly, when there were linked more than 2
- Fixed a crash in Twitch Connections after removing the selected Twitch EventSub account. SAMMI now automatically selects another linked account as the default EventSub/chat account when needed
- Fixed a bug where clicking "Enable Persistent Variables" in the Default Variable Window would not make the button persistent if the init variable text had not been changed
- Fixed a crash in the Open URL command when the URL was empty
- Fixed a crash in Deck App "Wait For Input", "Wait For Choice", and "Wait For Multi Choice" commands when "Timeout After" was empty. Empty timeouts now default to 30 seconds
- Fixed a crash in "Mouse Simulate Click" when "Duration" was empty. Empty durations now default to 200 ms
- Fixed a bug where saving a Twitch reward with cooldown enabled could set disabled redemption limit options to 1
- Fixed a bug in the following commands, where it would delete all button variables when the Save Variable as box was empty and async behaviour was turned off:
   - "Twitch: Create Clip"
   - "Twitch: Run Ad (Commercial)"
   - "Commandline"
   - "HTTP Upload File"


[SAMMI Pro]
-------------------------------------

New Features:

- Added a new "UI Color Menu" accessible from the "SAMMI Pro Features" menu
  - Allows you to fully customize the colors of every window and UI element in SAMMI
  - 22 separate categories, one per window (Main Screen, Search Bar, Deck Editor, Button Command Editor, Button Trigger Editor, Button Appearance Editor, OBS, Twitch, YouTube, Meld, Popups, and more)
  - Colors are saved to json/ui.json and only applied when SAMMI Pro is active — defaults are restored when Pro is inactive
  - Supports Export and Import of your full color configuration as a JSON file
  - The UI Color Menu can be moved by dragging its title bar and freely resized
  - Can be opened from anywhere with "CTRL + U"; the UI Color Menu, Variable Viewer, and Event Log cannot be open at the same time
  - Includes a transparency preview toggle in the top-left corner; click the eye icon or press "T" to see the underlying UI while editing colors
  - Closing the menu with Cancel, the window close button, "ESC", or "CTRL + U" asks for confirmation when there are unsaved changes
- Added a new "Command Editor" accessible from the "SAMMI Pro Features" menu
  - Allows you to enable or disable individual commands or entire command categories
  - Disabled commands are hidden from the command list to keep it clean and focused
  - Commands can be marked as favorites and will appear at the top of the command list for quick access
  - Supports subcategory-level filtering for fine-grained control
- Added the ability to save multiple selected command blocks permanently and insert them from the "Quickbar" at the selected command position
- Added a Pro search bar to the main screen for searching across all your decks and folders
  - Six search modes selectable via dropdown:
    - "Decks & Folders": searches deck names and folder names (default)
    - "Button Labels": searches the display text of every button across all decks
    - "Button IDs": searches button IDs across all decks
    - "Trigger Names": searches the trigger types attached to buttons (e.g. "Twitch Chat", "Hotkey", "Timer")
    - "Commands": searches the command names used inside buttons (e.g. "Set Local Variable", "Switch Scene")
    - "Text": searches variable names, values, and other text fields stored inside commands
  - Results update as you type and are cached so repeat searches are instant
  - Note: Trigger Names, Commands, and Text scan button data across all decks and may take a moment longer depending on the number of decks and buttons in your project
- SAMMI Pro can now be unlocked through a linked YouTube channel
  - Link your YouTube channel and Patreon account on the SAMMI account linking page
  - SAMMI verifies your Pro status when a YouTube channel is connected
  - Pro status is re-verified when a YouTube channel is removed from YouTube Connections


New Commands:

- "File: JSON to Object" - Reads a JSON file and converts it into a SAMMI object / array
- "Convert Time" - Converts time into a different format, for example 100 seconds into 1:40
- "Set Stream Caption" - Sends a text caption to the current OBS stream output
- "Window: Find" - Finds a window by title or process name and returns its handle
- "Window: Minimize" - Minimizes a window by title or handle
- "Window: Maximize" - Maximizes a window by title or handle
- "Window: Restore" - Restores a minimized or maximized window to its normal state
- "Window: Close" - Closes a window by title or handle
- "Window: Focus" - Brings a window to the foreground and gives it focus
- "Window: Hide" - Hides a window from the taskbar and screen
- "Window: Show" - Makes a previously hidden window visible
- "Window: Set Position" - Moves a window to a specified X/Y position on screen
- "Window: Set Size" - Resizes a window to a specified width and height
- "Window: Get Info" - Retrieves the title, position, and size of a window as an object
- "Window: Set Always On Top" - Enables, disables, or toggles the always-on-top state of a window
- "Window: Get Active" - Returns the title of the currently focused window
- "Process: Is Running" - Checks whether a process with the given name is currently running
- "Process: Kill" - Terminates a process by name or PID
- "Process: Get List" - Returns an array of all currently running processes
- "System: Get Master Volume" - Returns the current Windows master volume level (0-100)
- "System: Set Master Volume" - Sets the Windows master volume level (0-100)
- "System: Get Master Mute" - Returns the current Windows master mute state
- "System: Set Master Mute" - Enables, disables, or toggles the Windows master mute
- "System: Get Audio Devices" - Returns an array of available audio output device names
- "System: Set Application Audio Level" - Sets the volume (0-100) of a specific running application's audio session


Improvements:

- SAMMI Pro status is always checked again when the Twitch EventSub account is switched


[SAMMI Bridge]
-------------------------------------

Improvements:

- Extension commands now support optional row unit and row height arrays as the last two arguments, for example `[1,3]` and `[50,50]`
- Updated "SAMMI.modifyButton" to support "font_color", "border_color", and "font_shadow"
- Added a "Twitch Announcement" test trigger to the Twitch Triggers tab
- Test triggers now include the new "message_no_emotes" pull value ("Twitch Chat Message", "Twitch Announcement", "Twitch Bits", "Twitch Default Power-Ups", "Twitch Automatic Reward Redemption")


Bug Fixes:

- Fixed a bug with the shoutout test trigger
- Fixed the SubGift checkbox in the Sub test trigger getting re-enabled after using the Community Gift test trigger
- Fixed the Community Gift test trigger changing the Sub test trigger's tier and other form values


[SAMMI Panel]
-------------------------------------

New Features:

- Added support for the "Wait For Input" command — the panel now shows a modal dialog with a text field, allowing users to respond to input requests from buttons
- Added support for the "Wait For Choice" command — the panel shows a modal with clickable option buttons for each available choice
- Added support for the "Wait For Multi Choice" command — the panel shows a modal with checkboxes for selecting multiple options
- Added a "← Back" button overlay on the deck view for quickly returning to the deck selection screen without navigating via browser history


Improvements:

- Reworked the connection screen layout: IP address and port are now combined on a single row, the layout is cleaner and more compact
- The connection card now displays a subtle status accent on its top edge to indicate the current connection state (green = connected, red = error, amber = reconnecting)
- Deck navigation now supports "Next Deck" and "Previous Deck" as switch deck destinations, cycling through all enabled decks
- Button payload from SAMMI Core now includes "border_color" and "font_shadow", which the panel respects when rendering buttons
- Border color is now correctly applied to image buttons as a visible color ring around the image


Bug Fixes:

- Fixed ghost buttons remaining visible when a deck is reloaded or the window is resized
- Fixed a crash when navigating to a deck that has not fully loaded yet
- Fixed a crash when a pointer-up event fires without a matching pointer-down (e.g. during rapid gestures)
- Fixed placeholder images causing an uncaught error when the image data was an object instead of a string


[Special Thanks]
-------------------------------------

Legendary Supporter:

- Zen Sherpa
- Anonymous Supporter


Prime Supporter:

- Bruce Szego
- LosPigeon
- Youji
- buckaroobrogan
- peacedubz
- pepewuhu
- pumpkinpetty

#### SAMMI 2026.4.2

====================================
   SAMMI 2026.4.0 (May 2026)
====================================


[SAMMI Core]
-------------------------------------

New Features:

- Added a new Event Log window to SAMMI
  - You can open it from the main screen using the new Log button, or from anywhere with CTRL + E
  - The Event Log shows all events that triggered SAMMI, including their full payload data
  - Users can copy the full payload directly from the Event Log
  - This feature can be turned off in the settings menu
- Added support for the upcoming official SAMMI Twitch Extension:
  - Enables viewers to trigger SAMMI buttons directly from a Twitch overlay
  - Extension buttons are configurable by the broadcaster
  - SAMMI connects to a new backend via WebSocket, integrated into SAMMI Bridge, to listen for channel events
  - Supports manual and automatic connection via the new settings option
  - Requires restarting SAMMI and SAMMI Bridge after changing the automatic connection setting
  - Includes a Power system where viewers can unlock predefined amounts of Power with Bits
  - Bits-based Power unlocks follow the Twitch Extension Guidelines
- Added a new option to the settings menu that lets you automatically connect to the Twitch Extension (Only enable this if you are actively using the feature to avoid unnecessary WebSocket connections)
- Added the new SAMMI_V2.dll file to support upcoming and newly introduced features
- Added a startup notification that warns users when their Twitch token is about to expire


New Commands:

- "Try Block" - Allows commands inside the block to fail without stopping the entire button execution
- "Wait For Dialog" - Creates a popup with any number of buttons and saves the selected response
- "File: Create Folder" - Creates a folder directly from SAMMI
- "JSON: Get Value" - Extracts values from JSON using paths such as user.name or items[0].name
- "Twitch: Get Custom Power-Ups" - Fetches available custom Power-Ups for a Twitch channel
- "Open Folder" - Opens a folder in Windows Explorer
- "Twitch: Get Pinned Chat Message" - Retrieves the pinned chat message of a Twitch channel
- "Twitch: Pin Chat Message" - Pins a chat message in Twitch chat
- "Twitch: Update Pinned Chat Message" - Updates the pinned chat message in Twitch chat
- "Twitch: Unpin Chat Message" - Removes the pinned chat message from Twitch chat


New Triggers:

- "Twitch Extension" triggers for the official SAMMI Twitch Extension
- "Twitch Custom Power-Ups" trigger for the new Twitch Custom Power-Ups (the old "Power-Ups" trigger has been renamed to "Default Power-Ups" because default and custom Power-Ups behave differently)


Improvements:

- Reworked several popup and input commands with the new SAMMI_V2.dll file, adding Enter / Escape / Up / Down / Left / Right support and the new design:
  - "Wait For User Input"
  - "Wait For User Choice"
  - "Popup Message"
- Reworked the "Play Sound Effect" command:
  - Now supports various audio files, including .mp3, .wav, .m4a, .ogg, and .mp4 (audio only)
  - Added a new optional "Audio Device" dropdown
    - Leave it empty to play sounds on your active default audio device
    - Select a specific audio device from the dropdown to always play sounds through that device instead
    - You can still enter a custom device name manually if needed
  - When using the default audio device, SAMMI now automatically follows changes to your Windows default device
  - SAMMI no longer needs to be restarted after changing your default audio device
- Added a checkbox to allow case-insensitive comparison for multiple statement commands:
  - "If Statement"
  - "Switch Statement"
  - "Exit"
  - "Break"
- Improved the update check so SAMMI can still run offline when no internet connection is available, as long as you've been online in the last 7 days
- Turned the message box in the "Discord: Send Message" command into a multiline box, allowing line breaks
- Copying a variable value from the Variable Viewer now includes the Button ID
- Updated the SAMMI Panel URL: https://panel.sammi.solutions/
- Reworked the save logic:
  - SAMMI now only saves the affected deck instead of all decks every time you change something
  - This makes the save process up to 10 times faster in tests when saving or running buttons from SAMMI Core directly
- Improved the "Reveal in File Explorer" option in the side menu to be much faster
- Added a new checkbox to "Twitch: Send API Chat Message" to pin the message after sending
- Added validation for malformed Bridge extension trigger payloads, preventing invalid extension data from crashing SAMMI


New Global Variables:

- "auto_connect_twitch_extension" - Indicates whether SAMMI Bridge should automatically connect to the SAMMI Twitch Extension backend
- "twitch_default_chat_id" - Indicates the ID of the default Twitch account used for chat


UI Changes:

- Reworked many system messages to use the new SAMMI_V2.dll design
- Reworked the patch notes page


Bug Fixes:

- Fixed a bug where "Twitch Chat Message" triggers from old decks sometimes would fail in combination with bot accounts
- Fixed a bug where the global variable "twitch_default_channel_id" would be populated with the chatter ID
- Fixed a bug where extension commands would completely change their color when selected
- Fixed a bug in the "Stringify Object" command


Removed Features:

- Removed Twitch Combo support because Twitch deprecated the feature



[SAMMI Pro]
-------------------------------------

Introduction:

SAMMI Pro has been introduced as an optional way to support ongoing SAMMI development, server infrastructure, maintenance, and long-term sustainability.
It is available to all active Patreon supporters pledging at least 1 Euro per month after linking their Twitch and Patreon accounts at https://api.sammi.solutions/.
SAMMI itself remains free, and SAMMI Pro only adds optional extra features, quality-of-life improvements, extra commands, and extended functionality.


New Features:

- SAMMI Pro users can now replay logged events directly from the Event Log
- SAMMI Pro users can create unlimited viewer buttons without Power requirements in the official SAMMI Twitch Extension


New Commands:

- "Regex: Is Match" - Checks whether a string matches a regular expression
- "Regex: Replace String" - Replaces text using a regular expression
- "Regex: Get Captures" - Extracts regex capture groups into an array
- "File: Folder Get Files" - Reads files from a folder into an array, with optional file extension filtering and subfolder support
- "File: Get Information" - Retrieves file name, file extension, folder path, file size, created date, file duration (s), or modified date
- "Discord: Send File" - Uploads a file to a Discord webhook
- "Source Save Screenshot" - Saves a screenshot of an OBS source or scene locally
- "Source Get Settings" - Retrieves OBS source settings and saves them as an object
- "Source Get Transform" - Retrieves OBS source transform data and saves it as an object
- "Filter Get Settings" - Retrieves OBS filter settings and saves them as an object
- "OBS Get Scene List" - Retrieves the current OBS scene list and saves it as an array
- "OBS Get Source List" - Retrieves OBS sources and saves them as an array, optionally limited to a specific scene
- "Get Random Color" - Generates a random color value
- "INI: Create Leaderboard" - Generates a leaderboard from an INI file section, either as a string or as an array in a format of your choice


New Global Variables:

- "sammi_pro" - Indicates whether the user has SAMMI Pro


UI Changes:

- Added a SAMMI Pro indicator lamp and a context menu for quick access to SAMMI Pro information and upgrades
- Added visual SAMMI Pro indicators for Pro-only commands



[SAMMI Bridge]
-------------------------------------

New Test Triggers:

- "Watch Streaks"
- "Twitch Extension"
- "Custom Power-Up"
- "Whisper" test trigger
- "Automatic Reward Redemption"
- "Extension Trigger"
- "Prediction Canceled"


Improvements:

- Improved the "Community Gift" test trigger in SAMMI Bridge
- Reworked the "Twitch Chat Message" test trigger to send the newest payload
- Updated the complete SAMMI Bridge design to be more user-friendly and modern

#### SAMMI 2026.3.0

====================================
   SAMMI 2026.3.0 (March 2026)
====================================

[SAMMI Core]
-------------------------------------

New Features:

- Added a new command "Send Aitum Request" that allows you to control the Aitum plugin with 31 different premade request templates (huge shoutout to TheBurge for providing and testing the requests)
- Added the option "Only Trigger in own chat" to the "Twitch Chat Messages" trigger
  This checkbox is automatically enabled for all triggers and will automatically ignore chat messages received from other chats in a Shared Chat session
- Added a new setting in the settings menu to disable the new "Only Trigger in own chat" option
- Added a new global variable "twitch_default_channel_id" which will contain the channel id of the channel that is listening to events
- Added a mandatory version check after beeing contacted by Twitch about users still running the deprecated V1 Hype Train EventSub endpoint
  This was added to help keep SAMMI compatible with future Twitch EventSub updates and avoid disruptions for the users and will only used when major changes need to be applied to SAMMI.  
  
Improvements:

- Added the "followed_at" to the Trigger Pull values for the Twitch Follow Trigger
- Added the "is_own_chat" to the Trigger Pull values for the Twitch Chat Message Trigger
- Prepared the Source Code to swap Twitch Chat messages from IRC to EventSub if necessary (applying this change will be postponed due to a lot of missing values in the EventSub endpoint until it is necessary)

UI Changes:

Bug Fixes:

#### SAMMI 2026.2.1

====================================
   SAMMI 2026.2.1 (February 2026)
====================================

[SAMMI Core]
-------------------------------------

New Features:

- Added a new "Stop" button that stops the current execution of the button as well as all queued up instances of it
- Added a new command "Twitch: Get Hype Train Status" which provides information about the broadcasters Hype Train
- Added a new command "Twitch: Add Suspicious Users" which lets you flag users with the "Active Monitoring" or "Restricted" flag
- Added a new command "Twitch: Remove Suspicious Users" which lets you remove the suspicious flag from users
- Added Twitch Combo and Powerup Test Triggers to the bridge
- Added more people to the test payloads in the bridge
- Added the new "moderator:manage:suspicious_users" scope
  
Improvements:

- Reworked the Hype Train Test Triggers in the bridge to reflect the new Payload
- Updated the SAMMI Updater to reinstall extensions successfully when using a bridge with Version 8.00 or higher

UI Changes:

- Reworked the Button Editor to have the same horizontal distance between the buttons

Bug Fixes:

- Fixed the Trigger Pull Values for "Hype Train - Ended" and "Hype Train - Progressed"
- Fixed the Hype Train Test Menu in the Bridge ("Progressed" now fires "Progressed" correctly instead of "End" and "End" fires "End" instead of "Progressed")
- Fixed a bug where Hype Train Progressed Events couldn't be processed correctly in 2026.1.0
- Fixed a bug where Gamepad Trigger couldn't trigger with the right analog stick
- Added a lot of the missing language keys with the help of the translators:
  DE - Chrizzz
  EN - Chrizzz
  SP - KevinPorKevin
  FR - MisterK
  PT - JzTurrini

Known Issues:

- Button border sliders not working as intended
- Twitch Connection window UI not displaying more than 3 accounts

#### SAMMI 2026.2.0

====================================
   SAMMI 2026.2.0 (January 2026)
====================================

[SAMMI Core]
-------------------------------------

New Features:

- Added a new "Stop" button that stops the current execution of the button as well as all queued up instances of it
- Added a new command "Twitch: Get Hype Train Status" which provides information about the broadcasters Hype Train
- Added a new command "Twitch: Add Suspicious Users" which lets you flag users with the "Active Monitoring" or "Restricted" flag
- Added a new command "Twitch: Remove Suspicious Users" which lets you remove the suspicious flag from users
- Added Twitch Combo and Powerup Test Triggers to the bridge
- Added more people to the test payloads in the bridge
- Added the new "moderator:manage:suspicious_users" scope
  
Improvements:

- Reworked the Hype Train Test Triggers in the bridge to reflect the new Payload

UI Changes:

- Reworked the Button Editor to have the same horizontal distance between the buttons

Bug Fixes:

- Fixed the Trigger Pull Values for "Hype Train - Ended" and "Hype Train - Progressed"
- Fixed the Hype Train Test Menu in the Bridge ("Progressed" now fires "Progressed" correctly instead of "End" and "End" fires "End" instead of "Progressed")
- Fixed a bug where Hype Train Progressed Events couldn't be processed correctly in 2026.1.0
- Fixed a bug where Gamepad Trigger couldn't trigger with the right analog stick
- Added a lot of the missing language keys with the help of the translators:
  DE - Chrizzz
  EN - Chrizzz
  SP - KevinPorKevin

Known Issues:

- Button border sliders not working as intended
- Twitch Connection window UI not displaying more than 3 accounts

#### SAMMI 2026.1.1

====================================
   SAMMI 2026.1.0 (January 2026)
====================================

[SAMMI Core]
-------------------------------------

New Features:

- Moved Hype Train Event Subscriptions to V2 (this change heavily effects the available payload and was necessary due to the deprecation of the old version on the 15th january. Please check out the removed and new values below:
   
  Hype Train Begin:
  =================
  Removed: Current Goal, Current Level, From Channel Id, Goal Progress, Is Golden Kappa Train, Last Contribution, Top Bits Contribution, Top Other Contribution, Top Subscription Contribution, Total Progress
  
  Added: All Time High Level, All Time High Total, Broadcaster Display Name, Broadcaster User ID, Broadcaster User Login, Goal, Is Shared Train, Level, Progress, Shared Train Participants, Top Contributions, Total
  
  Hype Train Progressed:
  ======================
  Removed: Current Goal, Current Level, From Channel Id, Goal Progress, Is Golden Kappa Train, Last Contribution, Top Bits Contribution, Top Other Contribution, Top Subscription Contribution, Total Progress

  Added: Broadcaster Display Name, Broadcaster User ID, Broadcaster User Login, Goal, Is Shared Train, Level, Progress, Shared Train Participants, Top Contributions, Total
  
  Hype Train Ended:
  =================
  Removed: Current Level, From Channel Id, Is Golden Kappa Train, Last Contribution, Top Bits Contribution, Top Other Contribution, Top Subscription Contribution, Total Progress
  
  Added: Broadcaster Display Name, Broadcaster User ID, Broadcaster User Login, Is Shared Train, Level, Shared Train Participants, Top Contributions, Total
  
Improvements:

UI Changes:

Bug Fixes:

Known Issues:

- Button border sliders not working as intended
- Language keys missing for some languages
- Twitch Connection window UI not displaying more than 3 accounts
- Gamepad Trigger can't trigger right analog stick

#### SAMMI 2025.4.0

====================================
   SAMMI 2025.4.0 (December 2025)
====================================

[SAMMI Core]
-------------------------------------

New Features:

- New possibility to have a Twitch Chat Message trigger for "Lead Moderators" only
- New Trigger Pull value "is_lead_moderator" for Twitch Chat Messages to see if a user is a "Lead Moderator"
- Reworked the Twitch: Create Clip command (you now can set the clip title and duration)

Improvements:

UI Changes:

- Reorganized the boxes in the Twitch Chat Message trigger

Bug Fixes:

- Fixed an issue where Moderators would no longer be able to trigger buttons when they only have the "Lead Moderator" role
- Fixed the wrong Icon for Ko-Fi in the About Page

Known Issues:

- Button border sliders not working as intended
- Language keys missing for some languages
- Twitch Connection window UI not displaying more than 3 accounts
- Gamepad Trigger can't trigger right analog stick

#### SAMMI 2025.2.0

====================================
   SAMMI 2025.2.0 (July 2025)
====================================

[SAMMI Core]
-------------------------------------

New Features:

- "Quickbar" added, giving quick access to commonly accessed SAMMI commands such as adding local variables, string variables, and comments. Also adds context-sensitive buttons such as a case button when hovering inside a switch statement, and a button to quickly add a Wait Until Variable Exists command after asynchronous (purple) commands [Digi]
- Added support for every asynchronous (purple) command to instead be synchronous (gray), allowing buttons to automatically wait until data is received [Landie]
- Added synchronous support for extension commands to take advantage of. Visit sammi.solutions/extensions/build and the SAMMI Bridge documentation for more info. [Landie]
- Added "Async is sync" setting option to determine if, when a async command is created, if it should be sync (default is true) [Landie]
- Added new command "Twitch Create EventSub Subscription" [Chrizzz]
- Added new command "Twitch: Get Active EventSub Subscriptions" [Chrizzz]
- Added new command "Twitch: Delete EventSub Subscription" [Chrizzz]
- Added new command "Remap" [Landie]
- Added new command "Lerp" [Landie]
- Added new trigger "Twitch Watch Streak" [Digi]
- Added new trigger "Twitch Power-ups" - This was previously included in "Twitch Automatic Reward Redemption" but was moved by Twitch, so please adjust your triggers accordingly. This will only work when bits are included, so if you test as broadcaster, this will NOT trigger [Chrizzz]
- Added new trigger "Twitch EventSub Status Changed" [Chrizzz] 
- Added new trigger "Twitch Custom EventSub Subscription" - This will fire for all EventSub Subscriptions that are not natively included in SAMMI yet. You can limit it by subscription type for example by using "channel.chat.message" [Chrizzz]

Improvements:

- Bits now use the "channel.bits.use" EventSub instead of "channel.cheer" which adds a lot of new pull values [Chrizzz]
- Moved the "Automatic Reward Redemption" EventSub to V2 (no longer triggers for Power-ups, IMPORTANT, the following values no longer exist: reward_id, unlocked_emote and emotes. Instead you can now use fragments, emote and emote_list) [Chrizzz]
- Updated the Trigger Pull values for 66 commands [Chrizzz]
- Asynchronous (purple) commands are now synchronous (gray) by default [Landie]
- Extension commands are asynchronously colored by default, and if no color is provided. [Landie]
- Command "Reinitialize Default Variables" now, when the field "Button ID" is left empty, will use the current Button ID [Landie]
- Copying Variable Name in the Variable Viewer from currently open button no longer prefixes Button ID [Landie]
- Extension Commands are now colored asynchronously by default if no color is provided [Landie]
- Reworded Timeout Default settings option slightly [Landie]
- Command "Send OBS Request"'s default JSON value hints at the existence of the template dropdown [Landie]
- Renamed command "Twitch: Get Subscription Status" to "Twitch: Get User Subscription Info" [Landie]
- Renamed command "Twitch: Get Subscribers" to "Twitch: Get All Subscribers Info" [Landie]
- Renamed command "Twitch: Modify Channel Information" to "Twitch: Modify Channel Info" [Landie]
- Renamed command "Twitch: Get Team Information" to "Twitch: Get Team Info" [Landie]
- Renamed command "Twitch: Get Channel Point Rewards" to "Twitch: Get All Rewards Info" [Landie]
- Renamed command "Twitch: Get Chatters" to "Twitch: Get All Viewers Info" [Landie]
- Renamed command label "Login Name" to "Channel (default: name)" for "Twitch: Get Latest Poll/Prediction ID" [Landie]
- Renamed command label "Login Name" to "Channel (default: name)" for "Twitch: Get Poll/Prediction Result" [Landie]
- Renamed command label "Login Name" to "Channel (default: name)" for "Twitch: Get User Subscription Info" [Landie]
- Reworked command "Twitch: Get Latest Poll/Prediction ID" internal execution (will not impact buttons!) [Landie]
- Reworked command "Twitch: Get Poll/Prediction Result" internal execution (will not impact buttons!) [Landie]
- Reworked command "Twitch: Get User Info" internal execution (will not impact buttons!) [Landie]
- Reworked command "Twitch: Get Stream Info" internal execution (will not impact buttons!) [Landie]
- Reworked command "Twitch: Get Subscriber Count" internal execution (will not impact buttons!) [Landie]
- Reworked command "Twitch: Get User Subscription Info" internal execution (will not impact buttons!) [Landie]
- Reworked command "HTTP Request" internal execution (will not impact buttons!) [Landie]
- Reworked command "HTTP Upload File" internal execution (will not impact buttons!) [Landie]
- Reworked command "Twitch: Snooze Next Ad" internal execution (will not impact buttons!) [Landie]
- Command "Twitch: Get Game Info" now returns undefined to resolve quicker when no game was provided, no Twitch account was connected, invalid Twitch ID was provided, invalid game name was provided, a parsing error occurred, and an external Twitch API error occurred [Landie]
- Command "Twitch: API Call" now returns undefined to resolve quicker when no Twitch account was connected, no URL was provided, no Method was provided, an invalid Twitch ID was provided, and an external Twitch API error occurred [Landie]
- Command "Twitch: Get User Status" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, a user could not be found, and an external Twitch API error occurred [Landie]
- Command "Twitch: Create Clip" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, and an invalid Twitch ID was provided [Landie]
- Command "Twitch: Create Reward" now returns undefined to resolve quicker when no Twitch account was connected and linked Twitch account was missing scopes [Landie]
- Command "Twitch: Get Ad Schedule" now returns undefined to resolve quicker when no Twitch account was connected, a user could not be found, linked Twitch account was missing scopes, an external Twitch API error occurred, and no data was returned from Twitch [Landie]
- Command "Twitch: Get AutoMod Settings" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch ID was provided, an external Twitch API error occurred, and a parsing error occurred [Landie]
- Command "Twitch: Get Blocked Terms" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch ID was provided, and an external Twitch API error occurred [Landie]
- Command "Twitch: Get Banned Users" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch ID was provided, an external Twitch API error occurred, and a parsing error occurred [Landie]
- Command "Twitch: Get Channel Info" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch ID was provided, an external Twitch API error occurred, and a parsing error occurred [Landie]
- Command "Twitch: Get All Rewards Info" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch ID was provided, an external Twitch API error occurred, and a parsing error occurred [Landie]
- Command "Twitch: Get Channel Teams" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch ID was provided, an external Twitch API error occurred, and a parsing error occurred [Landie]
- Command "Twitch: Get All Viewers Info" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch ID was provided, an external Twitch API error occurred, and a parsing error occurred [Landie]
- Command "Twitch: Get Emotes" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch ID was provided, an external Twitch API error occurred, and a parsing error occurred [Landie]
- Command "Twitch: Get Follower Count" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch ID was provided, an external Twitch API error occurred, and a parsing error occurred [Landie]
- Command "Twitch: Get Latest Followers" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch ID was provided, an external Twitch API error occurred, and a parsing error occurred [Landie]
- Command "Twitch: Get Latest Poll/Prediction ID" now returns undefined to resolve quicker when no Twitch account was connected or provided, linked Twitch account was missing scopes, an invalid Twitch ID was provided, no poll or prediction exists, an external Twitch API error occurred, or a parsing error occurred [Landie]
- Command "Twitch: Get User Info" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch ID was provided, or an external Twitch API or parsing error occurred [Landie]
- Command "Twitch: Get Poll/Prediction Result" now returns undefined to resolve quicker when no Twitch account was connected or provided, linked Twitch account was missing scopes, an invalid Twitch ID was provided, no poll or prediction exists, or an external Twitch API or parsing error occurred [Landie]
- Command "Twitch: Get Random Viewer" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch ID was provided, or an external Twitch API or parsing error occurred [Landie]
- Command "Twitch: Get Shared Chat Session" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch ID was provided, or an external Twitch API or parsing error occurred [Landie]
- Command "Twitch: Get Stream Info" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch channel was provided, or an external Twitch API or parsing error occurred [Landie]
- Command "Twitch: Get All Subscribers Info" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch channel was provided, or an external Twitch API or parsing error occurred [Landie]
- Command "Twitch: Get Subscriber Count" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch channel was provided, or an external Twitch API or parsing error occurred [Landie]
- Command "Twitch: Get User Subscription Info" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch channel was provided, or an external Twitch API or parsing error occurred [Landie]
- Command "Twitch: Get Team Info" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch channel was provided, no team name was provided, or an external Twitch API or parsing error occurred [Landie]
- Command "HTTP Request" now returns undefined to resolve quicker when a request failed [Landie]
- Command "HTTP Upload File" now returns undefined to resolve quicker when a request failed [Landie]
- Command "Twitch: Get Videos" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch channel was provided, or an external Twitch API or parsing error occurred [Landie]
- Command "Twitch: Run Ad (Commercial)" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch channel was provided, an external Twitch API error occurred, or a parsing error occurred [Landie]
- Command "Twitch: Snooze Next Ad" now returns undefined to resolve quicker when no Twitch account was connected, linked Twitch account was missing scopes, an invalid Twitch channel was provided, an external Twitch API error occurred, or a parsing error occurred [Landie]
- Command "Twitch: Get Game Info" now gives error to the user when no game was provided, attempted to be used with no Twitch account connected, an invalid Twitch ID was provided, an invalid game name was provided, or an internal parsing error occurred [Landie]
- Command "Twitch: API Call" now gives error to the user when attempted to be used with no Twitch account connected, no URL was provided, no Method was provided, or an invalid Twitch ID was provided [Landie]
- Command "Twitch: Get User Status" now gives error to the user when attempted to be used with no Twitch account connected or it could not find target user [Landie]
- Command "Twitch: Create Clip" now gives error to the user when attempted to be used with no Twitch account connected or an invalid Twitch ID was provided [Landie]
- Command "Twitch: Get Ad Schedule" now gives error to the user when attempted to be used with no Twitch account connected, it could not find target user, or no data was returned from Twitch [Landie]
- Command "Twitch: Get AutoMod Settings" now gives error to the user when attempted to be used with no Twitch account connected, an invalid Twitch ID was provided, or an internal parsing error occurred [Landie]
- Command "Twitch: Get Blocked Terms" now gives error to the user when attempted to be used with no Twitch account connected or an invalid Twitch ID was provided [Landie]
- Command "Twitch: Get Banned Users" now gives error to the user when attempted to be used with no Twitch account connected, an invalid Twitch ID was provided, or an internal parsing error occurred [Landie]
- Command "Twitch: Get Channel Info" now gives error to the user when attempted to be used with no Twitch account connected, an invalid Twitch ID was provided, or an internal parsing error occurred [Landie]
- Command "Twitch: Get All Rewards Info" now gives error to the user when attempted to be used with no Twitch account connected, an invalid Twitch ID was provided, or an internal parsing error occurred [Landie]
- Command "Twitch: Get Channel Teams" now gives error to the user when attempted to be used with no Twitch account connected, an invalid Twitch ID was provided, or an internal parsing error occurred [Landie]
- Command "Twitch: Get All Viewers Info" now gives error to the user when attempted to be used with no Twitch account connected, an invalid Twitch ID was provided, or an internal parsing error occurred [Landie]
- Command "Twitch: Get Emotes" now gives error to the user when attempted to be used with no Twitch account connected, an invalid Twitch ID was provided, or an internal parsing error occurred [Landie]
- Command "Twitch: Get Follower Count" now gives error to the user when attempted to be used with no Twitch account connected, an invalid Twitch ID was provided, or an internal parsing error occurred [Landie]
- Command "Twitch: Get Latest Followers" now gives error to the user when attempted to be used with no Twitch account connected, an invalid Twitch ID was provided, or an internal parsing error occurred [Landie]
- Command "Twitch: Get Latest Poll/Prediction ID" now gives error to the user when attempted to be used with no Twitch account connected, an invalid Twitch ID was provided, no poll exists, no prediction exists, or an internal parsing error occurred. Now, if empty, uses default linked streamer account instead of failing [Landie]
- Command "Twitch: Get User Info" now gives error to the user when no Twitch account is connected, an invalid Twitch ID or username was provided, missing both ID and username, or when an internal parsing error has occurred [Landie]
- Command "Twitch: Get Poll/Prediction Result" now gives error to the user when no Twitch account is connected, an invalid Twitch ID was provided, no poll or prediction exists, or an internal parsing error has occurred; also now uses the default linked streamer account if empty instead of failing [Landie]
- Command "Twitch: Get Random Viewer" now gives error to the user when no Twitch account is connected, an invalid Twitch ID was provided, or an internal parsing error has occurred [Landie]
- Command "Twitch: Get Shared Chat Session" now gives error to the user when no Twitch account is connected, an invalid Twitch ID was provided, or an internal parsing error has occurred [Landie]
- Command "Twitch: Get Stream Info" now gives error to the user when no Twitch account is connected, an invalid Twitch channel was provided, or an internal parsing error has occurred [Landie]
- Command "Twitch: Get All Subscribers Info" now gives error to the user when no Twitch account is connected, an invalid Twitch channel was provided, or an internal parsing error has occurred [Landie]
- Command "Twitch: Get Subscriber Count" now gives error to the user when no Twitch account is connected, an invalid Twitch channel was provided, or an internal parsing error has occurred [Landie]
- Command "Twitch: Get User Subscription Info" now gives error to the user when no Twitch account is connected, an invalid Twitch channel was provided, or an internal parsing error has occurred [Landie]
- Command "Twitch: Get Team Info" now gives error to the user when no Twitch account is connected, an invalid Twitch channel or no team name was provided, or an internal parsing error has occurred [Landie]
- Command "HTTP Request" now gives error to the user when a request fails, detailing where the error originated from [Landie]
- Command "HTTP Upload File" now gives error to the user when a request fails, detailing where the error originated from [Landie]
- Command "Twitch: Get Videos" now gives error to the user when no Twitch account is connected, an invalid Twitch channel was provided, or an internal parsing error has occurred [Landie]
- Command "Twitch: Run Ad (Commercial)" now gives error to the user when no Twitch account is connected, an invalid Twitch channel was provided, or an internal parsing error has occurred [Landie]
- Command "Twitch: Snooze Next Ad" now gives error to the user when no Twitch account is connected, an invalid Twitch channel was provided, or an internal parsing error has occurred [Landie]
- Added the "Emote List" & "Fragments" trigger pull values to Bits, Power-Ups and Announcements [Chrizzz]
- Added the "Raw Data" trigger pull value, which let's you pull the unmodifed payload from Twitch to all 63 EventSub triggers [Chrizzz]:
   - Twitch Ad Break
   - Twitch Announcement
   - Twitch Automatic Reward Redemption
   - Twitch Bits
   - Twitch Channel Information Updated
   - Twitch Channel Point Redemption
   - Twitch Charity - Donated
   - Twitch Charity - Progressed
   - Twitch Charity - Started
   - Twitch Charity - Stopped
   - Twitch Guest Star - Guest Updated
   - Twitch Guest Star - Session Ended
   - Twitch Guest Star - Session Started
   - Twitch Guest Star - Settings Updated
   - Twitch Hypetrain - Ended
   - Twitch Hypetrain - Progressed
   - Twitch Hypetrain - Started
   - Twitch Moderation - Ban
   - Twitch Moderation - Blocked Term Added
   - Twitch Moderation - Blocked Term Removed
   - Twitch Moderation - Chat Cleared
   - Twitch Moderation - Chat Message Deleted
   - Twitch Moderation - Moderator Added
   - Twitch Moderation - Moderator Removed
   - Twitch Moderation - Emote-Only Mode Off
   - Twitch Moderation - Emote-Only Mode On
   - Twitch Moderation - Followers-Only Mode Off
   - Twitch Moderation - Followers-Only Mode On
   - Twitch Moderation - Completed
   - Twitch Moderation - Raid Created
   - Twitch Moderation - Slow Mode Off
   - Twitch Moderation - Slow Mode On
   - Twitch Moderation - Subscribers-Only Mode Off
   - Twitch Moderation - Subscribers-Only Mode On
   - Twitch Moderation - Timeout
   - Twitch Moderation - Unban
   - Twitch Moderation - Unban / Untimeout
   - Twitch Moderation - Unique-Chat Mode Off
   - Twitch Moderation - Unique-Chat Mode On
   - Twitch Moderation - Unraid
   - Twitch Moderation - Untimeout
   - Twitch Moderation - VIP Added
   - Twitch Moderation - VIP Removed
   - Twitch Moderation - Warning Issued
   - Twitch New Follower
   - Twitch Poll - Archived
   - Twitch Poll - Ended
   - Twitch Poll - Started
   - Twitch Poll - Voted
   - Twitch Power-ups
   - Twitch Prediction - Cancelled
   - Twitch Prediction - Locked
   - Twitch Prediction - Resolved
   - Twitch Prediction - Started
   - Twitch Prediction - Voted
   - Twitch Raid
   - Twitch Shoutout - Created
   - Twitch Shoutout - Received
   - Twitch Stream - Ended
   - Twitch Stream - Started
   - Twitch Subscrition - Normal / Prime
   - Twitch Subscription - Community Gift
   - Twitch Subscription - Gift Sub
- Added more trigger pull values to the Voicemod Trigger [Chrizzz]

UI Changes:

- Asynchronous (purple) commands now have a "Async" checkbox to swap to the new synchronous (gray) command option. [Landie]
- Command "Twitch: Get User Status" field "User Name" input box removed drop down to select own linked accounts [Landie]
- Command "Twitch: Get Stream Info" field "Channel Name" input box removed drop down to select own linked accounts [Landie]
- Command "HTTP Request" field "Body JSON" changed to be draggable [Landie]
- Added community member "mxpuffin"'s extensions link to SAMMI Bridge menu [Landie]

Removed Features:

- Removed "Twitch: Check User Status" from command list as it just pointed to the "Twitch: Get User Status" command, causing a duplicate entry [Landie]

Bug Fixes:

- Command "Twitch: API Call" wasn't properly checking if URL was provided [Landie]
- Command "Twitch: API Call" wasn't properly checking if Request Method was provided [Landie]
- Fixed an internal memory leak when using a promisified HTTP Request [Landie]
- Fixed an oversight with command "Twitch: Get Latest Poll/Prediction ID" not returning default streamer channel when left field empty [Landie]
- Fixed an oversight with command "Twitch: Get Poll/Prediction Result" not returning default streamer channel when left field empty [Landie]
- Fixed an oversight with command "Twitch: Get User Subscription Info" not returning default streamer channel when left field empty [Landie]
- Command 'HTTP: Upload File" was not populating the Content-Type header mimetype properly when text is plain for FormData [Landie]
- Experimental fix to command "Command Line" silently crashing SAMMI [Landie]
- Fixed an issue where "Twitch: Get Ad Schedule", "Twitch: Set Follower Mode" and "Twitch: Snooze Ad" would not work when the account box was left empty while having multiple accounts linked [Chrizzz]
- Fixed a bug where "Twitch: Get Blocked Terms" would only return 20 instead of up to 100 results [Chrizzz]
- Fixed an issue where Extension Commands would not recolor when turned off, or selected. [Landie]
- Fixed an issue where the color of text in the settings menu wasn't consistent [Landie]
- Experimental fix to EventSub subscription timeouts [Landie]
- Experimental fix to socket connections causing crashes on disconnect [Landie]
- Fixed "Edit Commands" Appearing on Global Variables Menu [Digi]

## SAMMI 2025.1.1

Janurary 2025

### SAMMI Core {#Core_2025-1-1}

#### New Features {#Core_2025-1-1_New}

- Added partial gamepad support (currently only XInput) [Landie]
- Added "Gamepad" trigger [Landie]
- Added "HTTP Download File" command [Landie]
- Added "Twitch Channel Information Updated" trigger [Chrizzz]
- Added "is_golden_kappa_train" pull value to Started, Progress, and Ended Hype Train triggers [Landie]
- Added "started_at" pull value to Started, Progress, and Ended Hype Train triggers [Landie]
- Added File Drop into window support [Landie]
- Added ability to drag and drop .sef files into the window to install extensions [Landie]
- Added ability to drag and drop .txt and .json files containing deck data into the main menu window to paste deck data [Landie]
- Added ability to drag and drop .txt and .json files containing button data into a deck editor window to paste button data [Landie]
- Added "Timeout Default" to settings, allowing you to change the default timeout on various commands upon creation [Landie]
- Added "Disable Gamepads" to settings, allowing you to disable the processing of any connected gamepads if desired [Landie]

#### Improvements {#Core_2025-1-1_Improvements}

- Twitch channel point redeems are now automatically refreshed when the trigger menu for a button contains at least one redeem trigger [Landie]
- Rewrote how popup menus are interacted with in the trigger menu internally [Landie]
- Renamed references to "Init/Initial" Variables to "Default" to not confuse with "Initialize" [Landie]
- Renamed command "Reinitialize Button Variables" to "Reinitialize Default Variables" for command accuracy [Landie]
- New Patch Notes! You're Lookin' at it! [Digi]
- Extension Installation is now ~100% faster [Landie]
- Improve button import error handling consistency [Landie]
- Increased default timeout on various commands from 1000ms to 3000ms [Landie]
- Improve deck install error handling consistency [Landie]
- Settings Menu has scroll functionality! [Digi]

#### UI Changes {#Core_2025-1-1_UI}

- Language Button in settings now matches current Aesthetics [Digi]

#### Removed Features {#Core_2025-1-1_Removed}

- Deprecated "File: Start Download" in favor of new "HTTP Download File" command [Landie]

#### Bug Fixes {#Core_2025-1-1_Fixes}

- Fixed a critical issue which allowed Twitch chat to impersonate other User IDs [Landie]
- Fixed an issue where buttons set with legacy switch deck settings were still being sent to deck apps [Landie]
- Fixed an issue where the about menu SAMMI face would sometimes disappear (so important) [Landie]
- Fixed an issue where disconnecting from a Deck App would sometimes not remove it from the global deck_app_connections array [Landie]
- Fixed an issue where getting your LAN IP would fail on newer versions of Windows 11 [Landie]
- Fixed an issue where third-party Twitch chat clients were skipping "Twitch Chat Message" triggers every other same message [Landie]
- Fixed a memory leak when triggering a button via Local API [Landie]
- Fixed a memory leak when triggering an Extension Trigger via bridge [Landie]
- Fixed a memory leak in the triggers menu when repeatedly opening the list [Landie]
- Fixed infinite loop in About window, causing input boxes to get hijacked while offline [Landie]
- Scroll Wheel Fix on certain Windows [Digi]
- Discord and Patreon Buttons work on Main [Digi]
- Grey Windows No longer flash when unfocused [Digi]
- Scroll Bar on Default Var Window No longer obscured [Digi]
- Button to Allow Default Variables in Default Var window Centered [Digi]
- Side Buttons in Settings follow Language as they should. [Digi]
- Fixed a bug with comment templates [Chrizzz]
- Fixed a 2025.1.0 bug with Wait for Timeout [Chrizzz]

<hr>

## SAMMI 2025.1.0

Janurary 2025

### SAMMI Core {#Core_2025-1-0}

#### New Features {#Core_2025-1-0_New}

- Added partial gamepad support (currently only XInput) [Landie]
- Added "Gamepad" trigger [Landie]
- Added "HTTP Download File" command [Landie]
- Added "Twitch Channel Information Updated" trigger [Chrizzz]
- Added "is_golden_kappa_train" pull value to Started, Progress, and Ended Hype Train triggers [Landie]
- Added "started_at" pull value to Started, Progress, and Ended Hype Train triggers [Landie]
- Added File Drop into window support [Landie]
- Added ability to drag and drop .sef files into the window to install extensions [Landie]
- Added ability to drag and drop .txt and .json files containing deck data into the main menu window to paste deck data [Landie]
- Added ability to drag and drop .txt and .json files containing button data into a deck editor window to paste button data [Landie]
- Added "Timeout Default" to settings, allowing you to change the default timeout on various commands upon creation [Landie]
- Added "Disable Gamepads" to settings, allowing you to disable the processing of any connected gamepads if desired [Landie]

#### Improvements {#Core_2025-1-0_Improvements}

- Twitch channel point redeems are now automatically refreshed when the trigger menu for a button contains at least one redeem trigger [Landie]
- Rewrote how popup menus are interacted with in the trigger menu internally [Landie]
- Renamed references to "Init/Initial" Variables to "Default" to not confuse with "Initialize" [Landie]
- Renamed command "Reinitialize Button Variables" to "Reinitialize Default Variables" for command accuracy [Landie]
- New Patch Notes! You're Lookin' at it! [Digi]
- Extension Installation is now ~100% faster [Landie]
- Improve button import error handling consistency [Landie]
- Increased default timeout on various commands from 1000ms to 3000ms [Landie]
- Improve deck install error handling consistency [Landie]
- Settings Menu has scroll functionality! [Digi]

#### UI Changes {#Core_2025-1-0_UI}

- Language Button in settings now matches current Aesthetics [Digi]

#### Removed Features {#Core_2025-1-0_Removed}

- Deprecated "File: Start Download" in favor of new "HTTP Download File" command [Landie]

#### Bug Fixes {#Core_2025-1-0_Fixes}

- Fixed a critical issue which allowed Twitch chat to impersonate other User IDs [Landie]
- Fixed an issue where buttons set with legacy switch deck settings were still being sent to deck apps [Landie]
- Fixed an issue where the about menu SAMMI face would sometimes disappear (so important) [Landie]
- Fixed an issue where disconnecting from a Deck App would sometimes not remove it from the global deck_app_connections array [Landie]
- Fixed an issue where getting your LAN IP would fail on newer versions of Windows 11 [Landie]
- Fixed an issue where third-party Twitch chat clients were skipping "Twitch Chat Message" triggers every other same message [Landie]
- Fixed a memory leak when triggering a button via Local API [Landie]
- Fixed a memory leak when triggering an Extension Trigger via bridge [Landie]
- Fixed a memory leak in the triggers menu when repeatedly opening the list [Landie]
- Fixed infinite loop in About window, causing input boxes to get hijacked while offline [Landie]
- Scroll Wheel Fix on certain Windows [Digi]
- Discord and Patreon Buttons work on Main [Digi]
- Grey Windows No longer flash when unfocused [Digi]
- Scroll Bar on Default Var Window No longer obscured [Digi]
- Button to Allow Default Variables in Default Var window Centered [Digi]
- Side Buttons in Settings follow Language as they should. [Digi]

<hr>

## SAMMI 2024.4.0

October 2024

### SAMMI Core {#Core_2024-4-0}

#### New Features {#Core_2024-4-0_New}

- Set up a new Eventsub Subscription for automatic reward redemptions like powerups and default channel point rewards. [Chrizzz]
- Handle Whispers with a new Eventsub Subscription: You can now receive Whispers on your Streamer account. [Chrizzz]
- Added a new command: "Twitch: Get Channel Teams" [Chrizzz]
- Keep track with new global variables: "global.twitch_default_chat_account" & "global.twitch_default_channel" [Chrizzz]
- Introduced a new command: "Twitch: Get Shared Chat Session" [Chrizzz]
- Retrieve team data with new command: "Twitch: Get Team Information" [Chrizzz]
- Added even more Trigger Pull values for Twitch Chat Messages (e.g., "Is Mod," "Room ID," "Reply Parent Display Name," etc.) [Chrizzz]

#### Improvements {#Core_2024-4-0_Improvements}

- Added the version info to the title of SAMMI [Landie]
- Increased the YouTube icon size by 4 pixels!!! [Digi]
- Updated Init Variables Window [Digi]
- Updated the info boxes [Digi]

#### Bug Fixes {#Core_2024-4-0_Fixes}

- Fixed Hide Icon Crash and Modified Button Visual Bug [Digi]
- Fixed Command Editor moving to mouse when closing using X button [Digi]

<hr>

## SAMMI 2024.3.1

September 2024

### SAMMI Core {#Core_2024-3-1}

#### Bug Fixes {#Core_2024-3-1_Fixes}

- Fixed Crash when changing Channel Point colour in Twitch Menu [Digi]
- Fixed a bug with "Twitch: Modify Channel Information [Chrizzz]

### SAMMI Local API {#API_2024-3-1}

#### New Features {#API_2024-3-1_New}

- Added "editButton" endpoint [Landie]

<hr>

## SAMMI 2024.3.0

August 2024

### SAMMI Core {#Core_2024-3-0}

#### New Features {#Core_2024-3-0_New}

- Added a new moderation trigger for warnings [Chrizzz]
- Added a new "Twitch: Warn Chat User" command [Chrizzz]
- Added a new "File: Start Download" command [Chrizzz]
- Added a new "Twitch: Get Random Viewer" command [Chrizzz]
- Added compatibility for the new Elgato Streamdeck Integration [Landie]
- Added a new Hotkey section in the settings menu [Digi]
- Added a button to hide icons in the deck editor (only for the current session) [Digi]
- Added 'Hide Icons' Switch on Deck Editor [Digi]
- Added Hotkey/Shortcut Menu in settings (or Ctrl+H) [Digi]

#### Improvements {#Core_2024-3-0_Improvements}

- Updated the design of the button settings menu [Digi]
- Updated the slider design [Digi]
- Internal Window Subsystem overhaul [Digi]
- Modernized Button Settings Menu [Digi]
- Changed [?] boxes [Digi]

#### Bug Fixes {#Core_2024-3-0_Fixes}

- Made create source compatible with OBS 30.2 for text_gdi and slideshow sources [Chrizzz]
- Fixed the message of the day function [Landie]
- Clickthrough Fix [Digi]

<hr>

## SAMMI 2024.2.2

June 2024

### SAMMI Core {#Core_2024-2-2}

#### New Features {#Core_2024-2-2_New}

- Implemented a message of the day (motd) system to communicate important, or critical messages in different languages on startup [Landie]

#### Improvements {#Core_2024-2-2_Improvements}

- Updated YouTube endpoints to point towards new server [Landie]

#### Bug Fixes {#Core_2024-2-2_Fixes}

- Fixed a click through issue with the settings [Digi]
- Fixed a bug that would rename all filter boxes in active command editor to the one that was renamed (ws5) [Landie]
- Fixed a bug where GET requests would send an empty body [Chrizzz & Landie]

<hr>

## SAMMI 2024.2.1

May 2024

### SAMMI Core {#Core_2024-2-1}

#### Bug Fixes {#Core_2024-2-1_Fixes}

- Fixed various click through issues [Digi]
- Attempted to fix an issue where decks could get duplicated when the button or deck id got lost (now only shows a popup and does not save the button / deck) [Chrizzz]
- Fixed a bug with CSV: Math not finding the CSV [Chrizzz]
- Fixed an EventSub bug where it would not automatically reconnect [Chrizzz]

<hr>

## SAMMI 2024.2.0

April 2024

### SAMMI Core {#Core_2024-2-0}

#### New Features {#Core_2024-2-0_New}

- New command: "Set Hidden Variable" - Sets a variable value with hidding the actual value in the command (text gets replaced with "*" character), the value will still be visible in the variable viewer [Chrizzz]
- New command: "Set Filepath Variable" - Sets a variable value by selecting a local file (while automatically replacing "\" with "/") [Chrizzz]
- New option "Prevent Full Crash" - By enabling this option in the settings menu, SAMMI will not crash on errors so that you can check the current variable values in the variable viewer, but it still provides an error message and stops the button. Please note that this should only be enabled for debugging purposes. [Chrizzz + Christinna]
- New function in the variable viewer to only display buttons which contain variables [Digi]
- Added a new global array for "youtube_accounts" [Chrizzz]
- Added a lot of new moderation triggers to EventSub [Chrizzz]:
  - Emote-Only Mode On
  - Emote-Only Mode Off
  - Followers-Only Mode On
  - Followers-Only Mode Off
  - Slow Mode On
  - Slow Mode Off
  - Subscribers-Only On
  - Subscribers-Only Off
  - Ban User
  - Unban User
  - Timeout User
  - Untimeout User
  - Unique-Chat Mode On
  - Unique-Chat Mode Off
  - Blocked Term Added
  - Blocked Term Removed
  - VIP Added
  - VIP Removed

#### Improvements {#Core_2024-2-0_Improvements}

- Renamed the "File: Append Text" command to "File: Write Text" and added the option to either append text (turned on by default) or write text into an empty file [Chrizzz]
- Moved some beta commands out of beta [Chrizzz]
- Updated the "About" page [Chrizzz]
- Added timestamp templates to the Date / Time commands [Chrizzz]
- Template drop down for "Source Change Settings" [Chrizzz & Landie]
- Modified the deck app menu to better reflect official and third party applications [Chrizzz]
- Renamed a few moderation triggers for clearer understanding [Chrizzz]:
  - Ban => Ban / Timeout
  - Unban => Unban / Untimeout
  - Outgoing Raid Completed => Raid Completed
- UI Rework for some triggers (Bits, Raids, YouTube Triggers) [Digi]
- Settings menu rework [Digi]

#### Bug Fixes {#Core_2024-2-0_Fixes}

- Fixed various payloads and trigger pull commands for Adbreak, Announcements, Channel Point Redemptions, Hype Train, Polls, Predictions and Whispers [Chrizzz]
- Fixed a bug with trigger button when having "Enable Queue" enabled [Chrizzz]
- Fixed Deck App Triggers not working [Chrizzz]
- Fixed Gift Sub Triggers not working correctly [Chrizzz]
- Fixed UI for Community Subs [Digi]

<hr>

## SAMMI 2024.1.1

March 2024

### SAMMI Core {#Core_2024-1-1}

#### Bug Fixes {#Core_2024-1-1_Fixes}

- Resolved Twitch linking issues (Twitch bug) causing 502 errors by removing unnecessary scopes. [Christina]
- Addressed SAMMI crashes when launched with invalid JSON variables. A popup now alerts you to correct the issue. [Christina]
- Fixed Eventsub failing to reconnect in certain scenarios. [Christina]
- Made links in the About Page clickable and fixed user profile images turning black on hover. [Christina]
- Implemented several Eventsub event parsing improvements. [Christina]
- Resolved occasional crashes when saving decks or buttons. [Christina]
- Fixed a rare crash when minimizing and then maximizing SAMMI. [Christina]
- Addressed crashes happening when attempting to connect to Twitch Chat without a linked Twitch account. [Christina]
- Addressed a potential crash when an active button's action queue was empty. [Christina]
- Fixed the issue where a Deck App Client Name was not displayed following authentication failure. [Christina]
- Resolved crashes related to joining a Twitch Chat channel before establishing a connection. [Christina]
- Fixed crashes occurring when using the Get Latest Poll/Prediction ID command with an undefined array or attempting to access a non-existent prediction outcome. [Christina]
- Other optimizations and minor bug fixes. [Christina]

<hr>

## SAMMI 2024.1.0

March 2024

### SAMMI Core {#Core_2024-1-0}

#### New Features {#Core_2024-1-0_New}

- New command: "Twitch: Get Ad Schedule" - Retrieves your current Ad Schedule [Chrizzz]
- New command: "Twitch: Snooze Next Ad" - Delays the next automatic mid-roll ad by 5 minutes if available [Chrizzz]
- New command: "Twitch: Block User (beta)" - Blocks a user completely from viewing your channel and removes their follow [Chrizzz]
- New command: "Twitch: Unblock User (beta)" - Unblocks a user [Chrizzz]
- New command: "Twitch: Send API Chat Message (beta)" - Sends a chat message via the new API endpoint (also let's you select from which account you want to send the message) [Chrizzz]
- New Deck App commands usable outside Developer mode: Wait for Input, Wait for Choice,  Wait for Multichoice, Send JSON. Available in Deck Hopper. [Christina]
- New Language Added: Portuguese [JzTurrini]
- Added Previous and Next deck options to Deck App: Switch Deck command (previously Panel: Switch Deck command) [Christina]
- Button color can now be set to transparent (available in Deck Hopper) [Christina]
- You can disable alerts for pending HTTP requests at the deck view's bottom right by adding to settings.ini: httpPendingAlert="false" [Landie]
- Default value for "Wait for Timeout" command can now be changed in settings.ini: waitTimeout="2000" (2000 is the default time, needs SAMMI restart) [Chrizzz]
- New user information on Analytics and Data Collection with an opt-out option in Settings [Christina]

#### Improvements {#Core_2024-1-0_Improvements}

- SAMMI Panel removed; Deck Hopper now recommended and included in all new SAMMI downloads. Web SAMMI Panel still accessible, but not maintained [Christina]
- Renamed Panel commands to Deck App commands, now in a separate section in commands dropdown [Christina]
- Renamed SAMMI Panel Connected/Disconnected triggers to Deck App Connected/Disconnected (existing triggers don't need changes) [Christina]
- Replaced Pubsub with Eventsub for Twitch events [Christina]
  - The following triggers have been added:
    - IMPORTANT: Please revoke and relink all your Twitch accounts in Twitch Connections to add all the new event scopes
    - Twitch Announcement
    - Twitch Charity - Campaign start, progress, stop, donate
    - Twitch Guest Star - Session start, guest update, session end, settings update
    - Twitch Shoutout Receive
    - Twitch Stream - Stream started, Stream ended
    - Twitch Moderation - moderator add, moderator remove
  - The following triggers are not currently available:
    - Twitch Moderation - timeout, untimeout, emote only, emote only off, followers only, followers only off, subscribers only, subscribers only off, slow mode, slow mode off, low trust users
  - The following triggers have changed:
    - Twitch Moderation Outgoing Raid - now triggers on Raid execution, rather than creation
    - Twitch Subscriber - new pull values: name_color, badge_list, system_message, emote_list
    - Twitch Community Sub - new pull values: id, cumulative_total
    - Twitch Hype Train - the only available events are Started, Progressed, Ended. New pull values: last_contribution, top_bits_contribution, top_subscription_contribution, top_other_contribution
    - Twitch Whispers - only available when coming from your default chat account that's marked as 'Join chat under this name' in Twitch Connections, listening to sent whispers is no longer available
    - Twitch Channel Points - removed pull values: image, new pull values: reward_description, redeemed_at, status
    - Twitch Bits - removed pull values: total_amount, new pull values: display_name
    - Twitch Poll - removed pull values: vote_total_bits, new pull values: channel_points_voting
    - Twitch Prediction - removed pull values: vote_total_points, outcome_amount
    - Twitch Shoutout - renamed to Twitch Shoutout Create, removed pull values: picture_url, recent_categories, name_color, new pull values: moderator_user_id, moderator_user_name, moderator_display_name, 
    viewer_count, started_at, cooldown_ends_at, target_cooldown_ends_at
  - You now need to select which Twitch account you wish to receive Twitch events from in Twitch Connections Window
  - You no longer need to check what events to listen to in Twitch Connections, you're automatically subscribed to all available events
- Reworked all trigger pull values to reflect the changes above [Chrizzz]
- Renamed some trigger names to match the trigger pull values and reflect the actual functions better [Chrizzz] 
- Added 'client_name trigger' pull value to button triggers from deck apps for client identification [Christina]
- Added 'custom_reward_id' trigger pull value to Twitch Chat Message which allows you to see if it's a regular chat messag or channel points redeem one [Christina]
- If Trigger Pull is used for FromButton and it's undefined, it now also checks button_id which is used for SAMMI internal extension triggers [Chrizzz]
- Default setting: no yellow alerts for received Twitch events in SAMMI to reduce spam. Enable in settings.ini with twitch_event_alerts="1" [Christina]
- When Twitch Connections window is closed, the connections refresh only if changes were made [Christina]
- Twitch connections now auto-connects by default [Landie]
- Added a warning if the port used for linking Twitch accounts is already in use due to another SAMMI instance running [Christina]
- Changed the way the main Twitch account is detected for Twitch commands (now defaults to the listen to events account) [Chrizzz]
- Reworked Twitch scopes and added all currently available scopes [Chrizzz] 
- Twitch Chat connection upgraded to secure websocket, fixing connection issues [Christina]
- Localized text for various alerts [Christina]
- Init variables (up to 5000 characters) and global variables now support true/false boolean values [Christina]
- Added 'Respect Boolean' option in Parse Array/Object command for more accurate JSON parsing (warning: parsing long strings with the option enabled is significantly slower) [Christina]
- Global variable updates: streamdeck_port -> bridge_port, panel_port -> deck_app_port, panel_connected -> deck_app_connections (array of all connected deck apps) [Christina]
- Updated settings.ini keys: streamdeck_port -> bridge_port, panel_port -> deck_app_port [Christina]
- LAN IP now shown in yellow alert when copied via SAMMI-Bridge-Copy LAN IP [Christina]

#### UI Changes {#Core_2024-1-0_UI}

- Reworked Twitch Connections window, showing follower and subscriber counts [Digi_Bunny & Christina]
- Added "Former Team Members" section in SAMMI Core about Page [Chrizzz]
- Reworked About Page [Digi_Bunny]
- Renamed Side menu and Settings menu in SAMMI Panel to Deck App [Christina]
- Changed helper popup message background in Settings for better visual appeal [Christina]

#### Removed Features {#Core_2024-1-0_Removed}

- Removed global variable: Architecture [Christina]
- Discontinued Pubsub connection, its global variable, and indicator light [Christina]
- Removed Twitch: Open Whisper command (ineffective, no changes required) [Christina]
- Removed obsolete Switch Deck button function and deck navigation menu in the button settings. Please use "Deck App: Switch Deck" command instead [Chrizzz]

#### Bug Fixes {#Core_2024-1-0_Fixes}

- Various OBS issues resolved [Christina]
- Various minor memory leaks resolved [Christina]
- Fixed crash on closing Twitch Connections window [Christina]
- Experimental fix for SAMMI hogging Bridge, Deck App, and Local API ports on close/crash (please report any issues) [Christina]
- Correct deck app connection name now displayed in alerts [Christina]
- Fixed a bug causing SAMMI to try connecting to Twitch Chat without linked accounts, preventing 'No Twitch chat default account found' alert [Christina]
- Resolved issue with button_id and instance_id being undefined in Trigger Button command when using delay [Chrizzz]
- Fixed Follower alert bug where alerts didn't trigger if the same viewer followed two different linked Twitch accounts in one session [Christina]
- Fix memory leak introduced in some SAMMI functions [Christina]
- Array values inside Variable Viewer accurately display boolean values [Christina]
- 'Copy Variable Value' button in Variable Viewer now correctly copies arrays [Christina]
- Modify Button command now correctly handles group modifications [Christina]

### SAMMI Bridge {#Bridge_2024-1-0}

#### New Features {#Bridge_2024-1-0_New}

- Added the following Twitch test triggers: Whisper (checkbox under Chat), Shoutout Received, Ad Break, Stream Started/Ended, Charity [Christina]

#### Improvements {#Bridge_2024-1-0_Improvements}

- Adjusted all existing Twitch test triggers to their new Eventsub ones [Christina]

#### Bug Fixes {#Bridge_2024-1-0_Fixes}

- Fixed SAMMI.httpRequest command sometimes not working when empty body was sent [Christina]

### SAMMI Panel {#Panel_2024-1-0}

- SAMMI Panel.exe has been removed from all new installs as it's no longer maintained. SAMMI Panel for Web remains available.

<hr>

## SAMMI 2023.3.1

December 2023

### SAMMI Core {#Core_2023-3-1}

#### New Features {#Core_2023-3-1_New}

- Added new Command: "Get Button Color" - Fetches the button color [Chrizzz]
- Added new Command: "Get Button Text" - Fetches the text of a button  [Chrizzz]
- Added new DEV mode command: "Get Instance ID" - Fetches the instance ID of the current button execution [Chrizzz]
- For hotkey button triggers, Trigger Pull Data command now returns the hotkey and its modifiers that triggered the button [Christina]
- Added Pulsoid Extension Triggers which let you filter the Heartrate directly inside the trigger [Chrizzz]
- Added instance_id and button_id to extension trigger pull values [Chrizzz]
- Added 'Edit' button in the Variable Viewer (when inside a button). This enables opening the Edit Commands Window for that specific button [Christina]
- Local API now accepts `all` as variable name for `getVariable` request, allowing you to grab the whole button object [Christina]

#### Improvements {#Core_2023-3-1_Improvements}

- Updated the "Send OBS Request" command to add all missing requests as templates. There are now some templates for commands already in SAMMI Core. This gives the ability to recieve more verbose information for already existing OBS commands. [Landie]
- If the default Bridge port is not available (e.g. SAMMI crashed and Windows assumes the port is still in use), SAMMI will use a backup port instead (no user action required) [Christina]
- Optimized Panel protocol; connect and disconnect messages now accurately display the Panel Name [Christina]
- "Twitch Extra Edit Reward" Login name can be left empty and it will default to your Streamer Account [Chrizzz]
- The following commands have been upgraded to natively handle objects/arrays (eliminating the need for the Stringify Object/Array command): [Christina]
  - Set Local Variable, Set Button Variable, Set Button instance Variable, Set Global Variable
  - Set Object Variable
  - Array Insert, Array Replace
  - Note: This implementation was intricate; please report any inconsistencies
  - IMPORTANT: The Bridge and Local API commands are not yet upgraded to support this feature
- Improved OBS protocol to account for changes introduced in OBS 30.0, such as correctly setting `connected` variable when OBS is ready to accept requests, or retrying requests when OBS is too busy to respond [Christina]
- Changed how Deck thumbnails are created - they should now be automatically created by simply entering the deck [Christina]

#### Removed Features {#Core_2023-3-1_Removed}

- Removed support for outdated SAMMI Deck and LioranBoard 2 Stream Deck (including the APK) [Christina]
  - Please proceed to use SAMMI Panel, or one of the other 3rd party alternatives (Deck Hopper, DeckMate)
- Removed SAMMI Deck Connected/Disconnected trigger [Christina]
- Removed global variables `deck_connected` and `deck_version` [Christina]

#### Bug Fixes {#Core_2023-3-1_Fixes}

- Fixed follower alerts not triggering by adding Eventsub [Christina]
  - Due to SAMMI using Eventsub for Follower Alerts now, you can only have one Twitch account listening to Follower Alerts 
    - Navigate to SAMMI Core > Twitch Accounts > Check "New Follows" under "Listen For" section only for one account > Disconnect and Connect to Twitch again
- Button IDs now get properly duplicated when using Duplicate Deck, with correct payload being sent to SAMMI Panel [Christina]
- Resolved an issue in Mix It Up: Get Commands command, where now all commands are returned (increased limit to 1000) [Christina]
- Addressed a minor memory leak when saving a button [Christina]
- Fixed a memory leak during Panel connection [Christina]
- Fixed a bug with "Twitch Extra Edit Reward" where Cooldowns and Limits weren't updating correctly [Chrizzz]
- Resolved a critical issue in the "Array: Pull" and "Array: Remove" commands, which previously led to the destruction of internal structures when used on arrays that had already been deleted. This might have also been a factor in deck/button corruption [Christina].
  - IMPORTANT: Users who have been utilizing arrays by reference (displayed as numbers in variable viewers) will experience a significant change, as such usage was not originally intended.
- Fixed a bug where an extension file would be deleted from bridge/extensions/installed folder if it was selected to be installed again [Christina]


### SAMMI Bridge {#Bridge_2023-3-1}

#### Improvements {#Bridge_2023-3-1_Improvements}

- If connection to SAMMI fails, Bridge attempts to use a backup port instead (e.g. SAMMI was not able to establish a websocket server on the default port, and is using a backup port) [Christina]
- SAMMI.getVariable now accepts `all` as variable name, allowing you to grab the whole button object [Christina]

<hr>

## SAMMI 2023.3.0

### SAMMI Core {#Core_2023-3-0}

#### New Features {#Core_2023-3-0_New}

- Added new Command: "Twitch: Reply to Message" - Reply to Twitch messages directly instead of just sending chat messages [Chrizzz]
- New Integration: Pulsoid - This integration sends your heartrate to SAMMI as long as you use any pulsoid device (will be available soon) [Chrizzz]
- Added new "Alert Log" function - You can activate it in the settings menu for SAMMI to document all yellow alerts in a logfile (alert.log) [Chrizzz]
- Added the deck names to the variable viewer for all persistent buttons to easily find which deck your buttons belong to [Chrizzz & Silverlink]
- Added a "RefreshBrowserSource" template to the "Send OBS Request" templates for OBSWS5 [Chrizzz]
- Added "fullFPS" key you can set to "1" in settings.ini, to keep full FPS when SAMMI is not in focus [Christina]

#### Improvements {#Core_2023-3-0_Improvements}

- Rewrote the "Twitch: Get Latest Followers" and "Twitch: Get Follower Count" command to use the new API endpoint to make them work again [Chrizzz]
- Renamed the "error_log.txt" file to "error.log" [Chrizzz]
- Whenever SAMMI shuts down or crashes, all active socket connections (e.g. Bridge, Panel, Twitch) are now forcibly closed. This ensures SAMMI doesn't occupy ports unnecessarily, which sometimes needed a complete system reboot. [Christina]
- When the "Trigger Button" command is used, the "Trigger Pull Data" command inside the button which got triggered can now fetch the Instance ID of the originating button. This allows you to set variables in the originating button even if it's not persistent. [Christina]

#### UI Changes {#Core_2023-3-0_UI}

- Removed beta tags in the settings menu [Chrizzz]

#### Bug Fixes {#Core_2023-3-0_Fixes}

- Fixed Local API Set Variable endpoint where setting a variable to a number did not properly work [Christina]
- Fixed some command error alerts missing information [Christina]
- Fixed various crashes related to sockets, checkboxes, closing Twitch connection window, Twitch API command errors, installing extensions and more [Christina]

### SAMMI Bridge {#Bridge_2023-3-0}

#### New Features {#Bridge_2023-3-0_New}

- Added SAMMI.loadIni() function to load text/number from ini file directly from Bridge [Christina]
- Added SAMMI.saveIni() function to save text/number to ini file directly from Bridge [Christina]
- Added SAMMI.httpRequest() to make an API call directly from SAMMI (to avoid browser CORS errors) [Christina]
- Added SAMMI.openURL() to open a URL in a default browser directly from SAMMI (rather than opening it in OBS if Bridge is docked) [Christina]
- Added SAMMI.editButton() to quickly navigate to the selected button's edit commands screen window in SAMMI Core directly from Bridge. Highly experimental. [Christina]

<hr>

## SAMMI 2023.2.2

### SAMMI Core {#Core_2023-2-2}

#### New Features {#Core_2023-2-2_New}

- Introduced comment templates [Christina]
  - Allows for the generation of a custom comment template, settings its own name name and color
  - These custom comment templates can be seen by other users when they import your buttons/decks into their SAMMI, even without the template themselves (provided they're using the latest SAMMI version)
- Added a new global variable - global.Extensions. This contains all extensions and their versions installed in Bridge (when Bridge is connected to SAMMI) [Christina]
- Extension Development: Support for dynamic extension command dropdowns has been added [Christina]
- Added two new official SAMMI extensions and their triggers: 
  - Crowd Control [Chrizzz]
  - Voicemod [Chrizzz]
- Added Mix It Up integration with two new commands: "Mix It Up: Get All Commands" and "Mix It Up: Run Command" [Christina]
- Added new Command: "String Capitalize" - Makes the first letter of a string uppercase [Chrizzz]
- Added new Command: "Twitch: Get Blocked Terms" - Gets an array of blocked terms from a twitch channel [Chrizzz]
- Added new Command: "Twitch: Add Blocked Term" - Adds a new blocked term [Chrizzz]
- Added new Command: "Twitch: Remove Blocked Term" - Removes a blocked term [Chrizzz]
- Added new Command: "Send JSON To Extension" - Allows you to send payload to Bridge without needing to use an Extension Command [Christina]
- Added New Command: "String Substitute Variables" - Replaces variables in a template string with the supplied placeholder names in an object [Christina]
- New translation - Russian [Solo_mag]

#### Improvements {#Core_2023-2-2_Improvements}

- Deprecated the old "Twitch: Get Channel Info" command (existing commands will still work) and added a new version of it which accepts the username instead of the userid [Chrizzz]
- Added a new scope for managing blocked terms (please relink your Twitch account to use the new blocked term commands) [Chrizzz]
- Added a check for duplicated Button IDs [Sebas]
- Set Button Variable command now allows you to set the variable to an object or an array natively, without the need to stringify and parse it again [Christina]
- When importing a button/deck, the original button ID is now preserved unless there's an existing one already [Christina]
- When importing a button/deck, you now get an alert if SAMMI detects a command from a higher version of SAMMI [Christina]
- Execute Program command newly accepts parameters and you can choose the display mode (e.g. show, hide, minimize, maximize) [Christina]
- Updated translations:
     - English [Sebas]
     - Spanish [Sebas]

#### UI Changes {#Core_2023-2-2_UI}

- Added Integrations menu that lets you download all official SAMMI extensions [Christina]

#### Removed Features {#Core_2023-2-2_Removed}

- The backup menu button is no longer available [Christina]
  - To create a backup of SAMMI, you can simply compress and copy the entire SAMMI folder

#### Bug Fixes {#Core_2023-2-2_Fixes}

- Resolved an issue where commands were not processed in the right order when a very small delay was set, e.g. 5 ms [Christina] 
- Fixed a bug with false detection of mouse double clicks within deck editor [Christina]
- Fixed a crash that would sometimes happen due to excessive Command Line command usage [Christina]
- Fixed several crashes associated with OBSWS, Twitch and general websocket connections [Christina]
- A check has been introduced to verify if an image is correctly copied into the Image folder when setting it as button image [Christina]
- Command 'String to Number' now supports numbers exceeding 32 bytes without causing a crash [Christina]
- Disabled interaction with commands outside the commands surface [Sebas]
- Date/Time commands: `twitch` is in UTC now [Sebas]
- HTTP Upload File command no longer crashes if the file does not exist [Christina]
- When importing corrupted decks/buttons, SAMMI automatically removes the corrupted portion now [Christina]
- SAMMI no longer crashes when you run a button containing a command from a higher version of SAMMI [Christina]
- Fixed a bug that would crash SAMMI when an empty menu was loaded + improved performance of menus [Sebas]
- Fixed bugs that would break certain translations [Sebas]
- Fixed an issue with the Twitch: Modify Channel Information and the Twitch: Get Game Info command when using special characters in the game name [Chrizzz]
- Extension files are now properly removed from the `bridge/extensions/installed` folder and moved to `bridge/extensions/uninstalled` folder when an extension is uninstalled [Christina]
- Deck: Get Status command now returns 0 if the deck does not exist in the first place [Christina]

### SAMMI Bridge {#Bridge_2023-2-2}

#### New Features {#Bridge_2023-2-2_New}

- 'Extensions' tab has been introduced [Christina]
  - This tab displays all installed extensions in a table format with their versions, including an option to download or update directly linked to the source of the download.
  - Extension developers can include their entries here: https://github.com/SAMMISolutions/SAMMI-Bridge/tree/main/extensions
- Shoutout Twitch test trigger has been added [Christina]
- Added username fields for Twitch follower, subscriber, bits, and channel points. The user id is fetched if a name is provided, otherwise, a name is selected randomly. [Christina]

#### Improvements {#Bridge_2023-2-2_Improvements}

- The 'Status' tab has been rebranded to 'Settings' tab, and can no longer be moved or hidden [Christina]
- The current Bridge version is now visible in the Settings tab [Christina]
- All test trigger alerts from Bridge now carry the [test trigger] tag. [Christina]
- The Bridge code has undergone complete refactoring [Christina]
  - The code is now minified and runs in strict mode (not mandated in extension code). An unminified bridge for extension development can be downloaded from SAMMI Bridge repository

#### UI Changes {#Bridge_2023-2-2_UI}

- Official tabs such as Settings, Extensions, Twitch, and YouTube Triggers now have a specific icon [Christina]
- Official SAMMI Extensions bear a check mark icon, indicating their development by the SAMMI team [Christina]
- A tab can be hidden now by dragging it up and dropping on an 'X' mark [Christina]
- Various visual elements have been refined for an enhanced user experience, including larger input fields in Twitch/YouTube triggers [Christina]

#### Removed Features {#Bridge_2023-2-2_Removed}

- Twitch Test Host Trigger has been removed [Christina]

#### Bug Fixes {#Bridge_2023-2-2_Fixes}

- Twitch test subscriber trigger now correctly returns 'sub' context for 1 month subscribers and 'resub' context for 2 months+ subscribers [Christina]

<hr>

## SAMMI 2023.2.1

### SAMMI Core {#Core_2023-2-1}

#### Improvements {#Core_2023-2-1_Improvements}

- Updated translations:
  - French [MisterK]
  - English (UK) [wolbee]
  - Spanish [Sebas]
  - German [Chrizzz]
- SAMMI now detects when it is running on Wine and displays a warning that non-Windows platforms are not supported [Christina]
- The Local API server is now enabled by default in all new SAMMI versions to prevent confusion when using SAMMI Voice with the option previously disabled by default [Christina]

#### Bug Fixes {#Core_2023-2-1_Fixes}

- Variables inside [] brackets are now correctly treated as variables, not text [Chrizzz & Sebas]
- Saving a variable with "undefined" is now allowed in some commands [Sebas]
- Resolved a crash on SAMMI launch for Wine users [Christina]
- The LAN IP is now correctly copied to the clipboard when using "Get LAN IP" on non-English Windows [Christina]
- Resolved various OBS WebSocket crashes and error messages related to input volume or filter enabled status [Christina]
- Resolved a bug that concatenated the previous command line result with the latest result (e.g., 'echo Hello' followed by 'echo World' occasionally resulted in 'HelloWorld') [Christina]
- The Twitch Low Trust trigger now returns the correct trigger number [Christina]
- Resolved other uncommon crashes, such as those occurring when navigating menus or using the "Get User Info" command [Christina]
- Fixed GUI issues in the Variable and YouTube window [Silverlink]

#### Known Bugs {#Core_2023-2-1_Bugs}

- Special characters in SAMMI folder path (like “ö”) might cause some features to malfunction

### SAMMI Voice {#Voice_2023-2-1}

#### New Features {#Voice_2023-2-1_New}

- Added a new SAMMI Core command, "Voice: Toggle Status," to toggle the status of SAMMI Voice [Chrizzz]
- Added the "Confidence Level" setting, allowing users to set a minimum accuracy threshold for voice recognition [Chrizzz]
- Added the "Create Recognition Logfile" setting to display all recognized sentences with their confidence levels [Chrizzz]
- Added the "Auto import Voice Triggers" setting for automatically importing voice triggers from SAMMI Core [Chrizzz]

#### Improvements {#Voice_2023-2-1_Improvements}

- Added an error log file for improved debugging capabilities [Chrizzz]
- Added support for Japanese characters [Chrizzz]
- Implemented automatic filtering of duplicate entries [Chrizzz]
- Improved trigger organization by implementing alphabetical auto-sorting on startup  [Chrizzz]
- Updated the settings INI file format to ensure compatibility with SAMMI Core [Chrizzz]

#### Bug Fixes {#Voice_2023-2-1_Fixes}

- Fixed an issue where an error would occur if the trigger lines contained only a space character [Chrizzz]

### SAMMI Panel {#Panel_2023-2-1}

#### New Features {#Panel_2023-2-1_New}

- Introduced Auto-Connection [Roadie]
- Added new triggers "SAMMI Panel Connected" and "SAMMI Panel Disconnected" [Christina]
- Added a new global variable "panel_connected" to check if SAMMI Core is connected to SAMMI Panel [Christina]

#### Improvements {#Panel_2023-2-1_Improvements}

- Improved text fit for buttons [Roadie]
- Improved button placement and spacing to take up full window [Roadie & Sebas]

#### Bug Fixes {#Panel_2023-2-1_Fixes}

- "Release Press" now triggers when the button is dragged away, not just on finger release [Roadie]
- "Disconnect Button" now properly closes the connection with SAMMI [Roadie & Christina]
- Text now breaks only on line breaks saved within SAMMI, preventing inappropriate line breaks [Roadie]
- The alert now displays 'SAMMI Panel Connected/Disconnected' when SAMMI Panel is connected or disconnected [Christina]

### SAMMI Updater {#Updater_2023-2-1}

#### New Features {#Updater_2023-2-1_New}

- When extension reinstallation
fails during the SAMMI Bridge update, a popup message displays the failed extensions (not included in the updated bridge file), and a backup bridge file is created in the bridge/backup folder to prevent data loss [Christina]
- Added a button to SAMMI Core Settings to manually open SAMMI Updater, allowing users to check for new versions of SAMMI components (SAMMI only checks for new SAMMI Core versions) [Christina]

#### Improvements {#Updater_2023-2-1_Improvements}

- To accommodate users who have not migrated from the Transmitter folder, SAMMI Updater checks both the bridge and transmitter folders for extension files when SAMMI Bridge is being updated. If extensions are missing from the bridge folder but present in the transmitter folder, they are copied to the bridge folder [Christina]

#### Bug Fixes {#Updater_2023-2-1_Fixes}

- Extension files using LF (line feed) are now correctly reinstalled [Christina]
- The updater no longer silently ignores extensions that fail to reinstall [Christina]

<hr>

## SAMMI 2023.2.0

#### New Features {#SAMMI_2023-2-0_New}

- Revamped SAMMI.dll replaces DLLExtension.dll [Roadie]
  - This helps us add even more features later on
  - DLLExtension.dll can be safely removed from SAMMI folder (SAMMI will automatically delete the file)
- New SAMMI Panel to replace SAMMI Deck, web and app version both available (currently in beta) [Roadie]
  - Web app can be found at https://panel.sammi.solutions/
- New SAMMI Panel protocol has been added, Bridge will be updated for the same, more efficient protocol as well (no action required) [Christina]
- New application SAMMI Voice which lets you control SAMMI with voice commands [Chrizzz]
- SAMMI Voice button trigger added [Christina]
- SAMMI now has a new standalone updater called SAMMI Updater [Christina]
  - To check for updates, go to SAMMI Core settings and click on the 'Check for updates' button. If there are any updates available, a popup will appear asking if you want to update now and launch SAMMI Updater. SAMMI Updater will update all SAMMI components and relaunch SAMMI.
  - For advanced usage and better control over your versions, you can launch SAMMI Updater separately, which allows you to update, download, or downgrade individual components.
- New Command Line Command that saves output in a variable (no need for |clip anymore) [Christina]
  - Since the execution of the command takes some time, it is necessary to Wait for the command to complete to get the returned output
  - The old Command Line command has been deprecated
- Deck Disabled/Deck Enabled button triggers added - activate buttons when a deck is enabled/disabled (trigger pull info has deck id, deck name, and status) [Christina]
- Non-persistent button variables can now be set with extensions [Christina]
  - Each Extension Command now includes instanceId in its payload
  - New command: Set Button Instance Variable (needs instanceId & developer mode enabled to see in list)
  - SAMMI.setVariable helper function tweaked to accept a 4th argument, instanceId
  - Use the new command and helper function to set non-persistent button variables if the button instance sending the Extension Command is still active
- New Command: Twitch: Set Unique Chat Mode (enables / disables unique chat mode) [Chrizzz]
- New Command: Twitch: Get Videos (can be used to fetch videos, archives, highlights, uploads and clips from a channel) [Chrizzz]
- New Command: Twitch: Get User Status (can be used to check if a user is a follower / subscriber / vip / mod, just returns true / false) [Chrizzz]
- New Command: Twitch: Get AutoMod Settings (can be used to fetch an object with your current AutoMod settings) [Chrizzz]
- New Command: Twitch: Set AutoMod (changes your current auto mod level from 0 (deactivated) up to 4 (very aggressive)) [Chrizzz]
- New Command: Twitch: Get Subscribers (Gets a list of the channels subscribers) [Chrizzz]
- New Command: Date/Time Duration - Lets you show a duration as different units (for example: transforms `610 secs` into `10 min, 10 secs`) [Sebas]
- New Command: Panel: Switch Deck - Lets you switch your current Panel deck (in beta, doesn't work on SAMMI Deck) [Christina]
- Added 4 new scopes that are required for the new commands, so please make sure to relink your Twitch accounts if you want to use the new features [Chrizzz]
- Added 2 new global variables (global.streamdeck_port & global.panel_port) [Chrizzz]
- Made the variables global.api_port & global.api_pw_enabled also be available with the API server beeing disabled [Chrizzz]
- Added more extension sites to the list (can be accessed in SAMMI by clicking on bridge) [Chrizzz]
- If only 1 streamer account and at least 1 bot account are linked, the API commands will now default to the streamer account instead of the chat account when left empty [Chrizzz & Silverlink]
- Button Label and Button ID can be edited from the command window [Sebas]
- Triggers can be duplicated [Sebas]
- Updated Translations:
  - English Template [Sebas]
  - Spanish [Sebas]
  - French [MisterK]
  - Italian [AlfaTelevision]
  - German [Chrizzz]
  - English (UK) [wolbee]
  - Dutch [Silverlink]

#### Improvements {#SAMMI_2023-2-0_Improvements}

- Better error message when SAMMI can't install extension due to lack of permissions [Christina]
- Error message now shows the deck name where the button is placed when a button crashes [Christina]
- HTTP Upload File command now supports extra FormData fields (needed for some APIs, only in developer mode) [Christina]
- Buffer: Save creates folder if it doesn't exist, instead of just erroring out and not saving the file [Christina]
- No more annoying popups for new SAMMI users about empty decks [Christina]
- Improved edit command window button labels and removed unnecessary alerts (like "No Changes Detected") [Christina]
- Bridge now automatically reloads when an extension is uninstalled [Christina]
- Months and days don't need to have the first letter capitalizated in Date/Time commands now [Sebas]
- Code optimalizations [Silverlink]
- Additional modifications to the new DLL to improve several internal functions, including the elimination of the use of the clipboard in some of these functions [Christina]
- Missing text in translations default file now returns the key name instead of "Missing Text". [Sebas]
- String Split to Array now creates a new array if it doesn't exists [Sebas] 

#### UI Changes {#SAMMI_2023-2-0_UI}

- Variable Window has been updated to the new style [Silverlink]
  - New Colors for variable types.
  - Added Legend Window for variable types
  - Added ability to add hover over to the new style of buttons
  - Fixed a bug in the new style of buttons when certain stuff were met they weren't triggering.
  - Fixed a bug when copying the variables values of Objects and Arrays not copying properly.
  - Added many new icons
- Active Buttonw Window has been updated to the new style [Silverlink]
- Settings window has been reworked [Christina]
- Added SAMMI Voice to Sidebar [Silverlink]

#### Removed Features {#SAMMI_2023-2-0_Removed}

- Twitch host and unhost triggers removed since Twitch ditched them [Christina]
- Bits option in Twitch: Create Poll command taken out as Twitch no longer supports it [Christina]
- Ports (Bridge & Deck, Panel) are no longer editable within Settings window to avoid confusion. Only advanced users should modify them - the values can still be manually changed in the settings.ini file. [Christina]
  - ini key to set Local API port has changed from server_port ⇒ api_server_port
- No Updater Window within SAMMI anymore, updating is now handled SAMMMI Updater.exe [Christina]
- Old Get Chatters command (replaced by the new Get Chatters command) has been fully deprecated and displays an alert now if you try to execute it [Christina]

#### Bug Fixes {#SAMMI_2023-2-0_Fixes}

- trigger_name pull value now present for all Extension Triggers from Bridge [Christina]
- Twitch Chat /timeout command doesn't need reason anymore (fix for old slash commands, use Twitch: Timeout User for future needs) [Christina]
- Set Button/Object Variable command fixed - it wouldn't set the variable or it would crash SAMMI if /$$/ was used in some cases [Christina]
- Fixed a bug in the variable window where CTRL + N / CTRL + Enter could lead to problems [Chrizzz]
- Fixed a crash when userId is not correctly fetched [Sebas]
- Fixed a crash that will hung SAMMI if String Replace All was used to replace a string with a string that contains itself [Sebas]
- Resolved an issue where a pop-up would appear, preventing users from saving the button if they had used the Array Random command and left the Save Variable box unfilled, as it is an optional field [Christina]
- Fixed a bug with the twitch token in Date/Time commands that would return local time instead of UTC [Sebas]
- Fixed a bug with OBS Event Pull where 2 Events had the wrong values [Chrizzz]
- SAMMI Bridge now mimics the Twitch payload by returning the bits and subscriber amount as strings when using Trigger Pull Data command [Christina]
- OBS default subscription value was changed from 524543 to 526335 to add MediaInputsEvents [Roadie]
- Fixed a crash in Command Edit Screen when the command to draw was undefined (possibly from downgrading to older versions) [Christina]
- Fixed some Twitch command error alerts being misformatted [Christina]
- Duplicated channel point redeems did not retain "skip rewards queue" toggle. [Sebas]
- Date/Time Diff now rounds the result if the unit is seconds [Sebas]
- Fixed a bug that would hang SAMMI when leaving empty the separator in String Split to Array. [Sebas]

#### Known Bugs {#SAMMI_2023-2-0_Bugs}

- Special characters in SAMMI folder path (like "ö") might cause some features to malfunction

<hr>

## SAMMI 2023.1.1

#### New Features {#SAMMI_2023-1-1_New}

- New Command: Source Toggle Visibility [Sebas]
- New Command: Filter Toggle Visibility [Sebas]
- New Command: Discord: Send Message [Chrizzz]
- New Command: File: Folder Exists [Chrizzz]
- 3 new global variables:
  - api_port (int) - (only when the API server is enabled) [Chrizzz]
  - api_pw_enabled - (bool) - (only when the API server is enabled) [Chrizzz]
  - main_directory_slash - (string) - (same as global.main_directory but with forward slashes) [Chrizzz]
- Updated Translation:
  - Italian [AlfaTelevision]

#### Improvements {#SAMMI_2023-1-1_Improvements}

- Moved the Twitch commands above the YouTube commands in the command list / search [Chrizzz]
- Moved the Twitch: Send Chat Message command to the top of the Twitch commands [Chrizzz]
- SAMMI now checks for any empty Variable/Array/Object/Buffer name boxes in your commands and does not allow you to save the button if these values are mandatory [Christina]
- Stringify Object command now stringifies your whole button if you leave the Object Name box empty or set it to 'local' for the current button, or put in the button ID you want to stringify. This allows you to save all the button variables with a single command. [Christina]

#### UI Changes {#SAMMI_2023-1-1_UI}

- SAMMI can now remember its last window position and size between restarts. You can enable the beta feature in the Settings. (It does not remember which monitor you run SAMMI on as that's something Windows needs to do) [Christina (majority) + Silverlink]
- If you hover over a command name in a command box within the Edit Commands window, it will now show its full name. While hovering, you can also press F1 to automatically open documentation for the selected command. [Christina] 

#### Bug Fixes {#SAMMI_2023-1-1_Fixes}

- Fixed a bug in Twitch: Modify Channel Information where using special characters like ? in the title would make the command fail [Chrizzz]
- The following commands no longer save their responses into an empty named variable if the optional Save Variable As box name is not filled out: Send OBS Request, Twitch: API Call, Create Clip, HTTP Request, HTTP Upload File. [Christina]
- OBSWS5 related bug fixes, such as when source filter is removed or source name is changed in OBS [Christina]
- Fixed a crash that would sometimes happen when pressing Check for Updates button [Christina]
- Fixed alert when a Twitch command failed [Sebas]
- Fixed broken alerts when a value was missing [Sebas]
- Fixed `s` token in Date/Time commands [Sebas]
- Fixed a bug that would corrupt deck files [Sebas]
- Fixed a memory leak that happened in some cases when using OBS Request command [Christina] 
- Fixed Twitch: API Call command not saving the response in the correct button in some cases [Christina] 
- Fixed Bridge not correctly mimicking Twitch payload when testing Twitch triggers. It now sends channel and from_channel_id as a string, name_color without #, user_id as a string and first_time as "1" or "0". [Christina]

#### Known Bugs {#SAMMI_2023-1-1_Bugs}

Having special characters in SAMMI folder path (such as "ö") may cause some features not correctly working

<hr>

## SAMMI 2023.1.0

#### New Features {#SAMMI_2023-1-0_New}

- Added new Twitch API commands (some of them will need you to relink your Twitch Account), they will automatically use your default chat account if the channel box name is left empty:
	- Twitch: Add Moderator - Adds a new moderator to the channel [Chrizzz]
	- Twitch: Add VIP - Adds a new VIP to the channel [Chrizzz]
	- Twitch: Ban User - Bans a user from the channel [Chrizzz]
	- Twitch: Cancel Raid - Cancels the current raid [Chrizzz]
	- Twitch: Get Banned Users - Get a list of the last 100 banned users from a channel [Chrizzz]
	- Twitch: Get Channel Point Rewards - Get a list of the existing channel point rewards of a channel [Chrizzz]
	- Twitch: Get Chat Settings - Gets the current chat settings of a channel, for example Emote Mode, Subscriber Mode, Follower Mode, ... [Chrizzz]
	- Twitch: Get Emotes - Gets the custom emotes from a specific channel [Chrizzz]
	- Twitch: Get Latest Followers - Get a list of the last 100 followers from a channel [Chrizzz]
	- Twitch: Get Mods - Get a list of the mods for a channel [Chrizzz]
	- Twitch: Get User Color - Get the hexcolor code for a specific user color [Chrizzz]
	- Twitch: Get VIPs - Get a list of the VIPs of a channel [Chrizzz]
	- Twitch: Modify Channel Information - Updates the channel info for a channel, for example the stream title, tags, game, ... [Chrizzz]
	- Twitch: Remove Moderator - Removes a moderator from the channel [Chrizzz]
	- Twitch: Remove VIP - Removes a VIP from the channel [Chrizzz]
	- Twitch: Set Emote Mode - Enables the emote only mode for a channel [Chrizzz]
	- Twitch: Set Follower Mode - Enables the follower only mode for a channel [Chrizzz]
	- Twitch: Set Slow Mode - Enables the slow mode for a channel [Chrizzz]
	- Twitch: Set Subscriber Mode - Enables the subscriber only mode for a channel [Chrizzz]
	- Twitch: Set User Color - Changes the color of the user in chat [Chrizzz]
	- Twitch: Shoutout - Does a shoutout to a specific user, currently in beta on Twitch, so changes might be made in the future. Also works with /shoutout in the chat [Chrizzz]
	- Twitch: Start Raid - Starts a raid [Chrizzz]
	- Twitch: Timeout User - Timeouts a user for a specific time [Chrizzz]
	- Twitch: Unban User - Unbans / Untimeouts a user [Chrizzz]
- The following Twitch Chat slash commands are now automatically converted to use the new Twitch API commands instead [Christina]: 
	- /announce, /w, /timeout, /untimeout, /vip, /unvip, /ban, /unban, /mod, /unmod, /slow, /slowoff, /followers, /followersoff, /subscribers, /subscribersoff, /emoteonly, /emoteonlyoff, /raid, /unraid, /clear.
	- You don't have to change your existing Twitch Chat commands that use them inside SAMMI, as they will still work even after Twitch officially deprecates them. If you're using any other slash commands in your Twitch Chat commands NOT listed above, you need to migrate them to use the new Twitch API commands before February 18, 2023. 
- Added a new command Reinitialize Button Variables, which works the same as right clicking on the button - Edit Init Variables and pressing Reinitialize button. [Christina]

#### Improvements {#SAMMI_2023-1-0_Improvements}

- Added 3 new Twitch scopes (Manage Raids, Manage Bans and Manage Shoutouts) [Chrizzz]
- Twitch: Send Chat Message will now automatically split messages that are longer than 500 characters into multiple messages (if possible it will split it on a space character after 480 characters) [Chrizzz]
- Modified the following commands:
	- Twitch: API Call - Now automatically uses the default chat account if the channel box is left empty [Chrizzz]
	- Twitch: Create API Header - Now automatically uses the default chat account if the channel box is left empty [Chrizzz] 
	- Twitch: Get Chatters - Now automatically uses the default chat account if the channel box is left empty and also works for non linked channels [Chrizzz] 
	- Twitch: Run Ad (Commercial) - Now automatically uses the default chat account if the channel box is left empty [Chrizzz]
	- Twitch: Set Shield mode - Now automatically uses the default chat account if the channel box is left empty [Chrizzz]
- Added automatic wrapping to Patch Notes Text [Christina]
- OBS Websocket 5 is now default connection in the OBS Connection dropdown menu [Christina]
- You will get an alert now when trying to execute a button from Edit Commands Window in a disabled deck [Christina] 
- You will get an alert now when trying to send a YouTube message that exceeds the maximum length of 200 characters [Christina] 
- Updated languages:
	- Dutch [Marble127]
	- German [Chrizzz]

#### UI Changes {#SAMMI_2023-1-0_UI}

- Scope Window has now 3 columns instead of 2 [Chrizzz]

#### Bug Fixes {#SAMMI_2023-1-0_Fixes}

- Fixed a bug where the Twitch: Send Whisper command would not work correctly [Chrizzz]
- Fixed a bug where the File: Read command would stop reading a file after encountering an empty line [Chrizzz]
- Twitch Shoutout trigger now correctly pulls the user picture URL [Christina]
- Fixed button pasting off the grid [Christina]
- Fixed a crash when using CTRL+V to paste a button without clicking anywhere in the deck first [Christina]
- Fixed more OBS Websocket 5 related crashes and bugs, such as when a scene item is removed [Christina]
- Fixed a crash and possible button corruption that happened when Save/Run button was pressed while the mouse pointer was inside the command delay box [Christina]
- Fixed incorrect Twitch keyword in Date/Time commands [Sebas]
- Fixed a crash when you tried to copy a variable with null value from the variable viewer [Christina]

<hr>

## SAMMI 2022.5.4

#### New Features {#SAMMI_2022-5-4_New}

- Added new command: "Twitch: Run Ad (Commercial)" - lets you run an ad with a length of your choice, the response object provides info about the actual length and cooldown [Chrizzz]
- Added new command: "Twitch: Create API Header" - simple command to create a header for an Twitch API Call [Chrizzz]
- Added new command: "Twitch: Create API Call" - easy command that lets you create Twitch API calls even easier [Chrizzz]
- Added new command: "Twitch: Toogle Shieldmode" - easy command to enable / disable shield mode [Chrizzz]
- Reworked the command: "Twitch: Get Chatters" - Depracated the old command, the new command now uses the Twitch API and has a different output format (the old command will still work the same way if you have it in your decks) [Chrizzz]
- Changed the username / channelname box in all Twitch commands. You can now select your account names out of the accounts linked in SAMMI (manual inputs are still possible) [Chrizzz]
- Added custom Comment command colors, you can use a color picker now to select the Comment box color [Christina]
- Added new options to YouTube Get Live Stats command [Christina]
   - Brodcast ID = your current broadcast ID
   - Live Chat URL = your current live chat URL (so you can use it as OBS Browser Source)

#### Improvements {#SAMMI_2022-5-4_Improvements}

- String: Trim default height has been adjusted. [Sebas]
- Reworked "Twitch: Send Announcement" command (now works with different announcement colors) [Chrizzz]
- Reworked "Twitch: Send Whisper" now uses the new promises in the source code [Chrizzz]
- Improved Updater to have fewer 'Hash provided for file X is wrong' errors when updating [Christina]
- Updated languages:
    - French [MisterK]
    - Spanish [Sebas]
- Updated English Template [Sebas]
- Added new scope for shieldmode [Chrizzz]

#### Bug Fixes {#SAMMI_2022-5-4_Fixes}

- Fixed the message box warning if SAMMI is in a program files or system location [Chrizzz]
- Fixed more OBSws 5 related bugs [Christina]
- OBSWS 5 should now rarely crash your SAMMI anymore, instead you will get a yellow notification message 
  that there was an error and SAMMI will continue running [Christina]
    - This will automatically submit an error log to SAMMI developers, containing the error and the OBS packet that crashed SAMMI
    - If you wish to opt out from automatic error log submissions, you can do so in Settings 
- Fixed HTTP Upload command (developer mode only) no longer working in 2022.5.3 and crashing SAMMI [Christina]
- Fixed extension command colors alternating when using custom colors if two or more commands were placed right after each another [Christina]
- Fixed SAMMI sometimes not opening and just hanging in the system tray after updating [Christina]
- Fixed an occasional crash when editing properties of a source in OBS [Sebas]
- Fixed an occasional crash when changing the name of a source in OBS [Sebas]
- Fixed variable viewer copying Undefined instead of undefined to the clipboard [Sebas]
- Fixed Unix Timestamp returning randomly numbers with a decimal [Sebas]
- Fixed Date/Time changing 12hs to 00hs when using 0-23 or 0-24 hours [Sebas]
- Fixed Date/Time timestamps that were 1 day behind when used as outputFormat [Sebas]
- Fixed Date/Time Unix Timestamp returning UTC and Local in different commands (now it always returns UTC) [Sebas]
- Fixed Date/Time commands for DLS (aka Summer Time) [Sebas]
- Fixed wrong requestType on SetSceneItemIndex template [Sebas]

<hr>

## SAMMI 2022.5.3:

#### New Features {#SAMMI_2022-5-3_New}

- Added YouTube Ad Break command [Christina]
  - allows you to insert a cuepoint into a live broadcast which might trigger an ad break
- Added Username to Twitch Chat and Twitch Channel Points triggers [Christina]
  - You can now trigger a button only when a specified user sends a chat message or redeems a channel point reward
  - Leave blank or * to accept all users
  - Must be an exact match, but is case insensitive
  - Does not accept partial names with wildcards, such as w* for any names beginning with w
- New Language: Dutch [Marble127]

#### Improvements {#SAMMI_2022-5-3_Improvements}

- Added more characters for the Nunito font to SAMMI, including Cyrillic. [Silverlink]
- Added Triggering Button ID to "Trigger Pull Data" when triggering a button from another button. [Silverlink]
- Added Extra information when linking twitch account depending on what button you have pressed. [Silverlink]
  - SAMMI will now save if you have pressed Streamer, Bot or Custom scopes button.
- Keyboard keys detection has been reworked so now it correctly assigns special symbols in Keyboard commands and Hoykey Trigger. If you previously used any special characters (comma, quotes, brackets, etc.) in one of the mentioned commands/trigger, they will have to be readded after updating. [Sebas]
  - Special symbols are not shown in the dropdown until they are used the first time, but they still work if you press the key in your keyboard.
  - These keys shouldn't be used if you plan to share your button, as they can change in a different keyboard.
 
#### UI Changes {#SAMMI_2022-5-3_UI}

- Re-enabled Bot scopes buttons for when linking your twitch account(s)
  - For now they have the same scopes as streamer scopes (This will be changed in the future)

#### Bug Fixes {#SAMMI_2022-5-3_Fixes}

- Buffer: Hash SHA1 command now functions properly [Christina]
- Send OBS request now parses true/false correctly [Roadie]
- Improper usage of buffer commands no longer causes SAMMI to crash [Christina]
  - instead you will get a yellow alert (i.e. "Buffer does not exist", "Trying to read outside the buffer", etc.)

#### Known Bugs {#SAMMI_2022-5-3_Bugs}

- DST (aka Summer Time) is not taken into account in Date/Time. A workaround is to substract 1 until it's fixed.

<hr>

## SAMMI 2022.5.2 

#### Improvements {#SAMMI_2022-5-2_Improvements}

- Added alerts in Object to INI command when it fails. [Sebas]
- The settings.ini file is now protected and can't be edited with commands to avoid malicious commands in shared buttons/decks. [Sebas]
- Improved how the erros are detected whenever your decks in SAMMI are loaded [Christina]
  - If SAMMI detects your deck file has been corrupted, it will now create a new 'decks_data_corrupted.json' file to prevent it
    from being overridden, and allows you to manually repair it or share it with our dev team, while continuing to work in SAMMI.

#### Bug Fixes {#SAMMI_2022-5-2_Fixes}

- Fixed a crash when using INI to Object in an empty INI file. [Sebas]
- Fixed a bug that won't delete keys and sections when using Object to INI. [Sebas]
- General WS5 stability [Roadie]
- Fixed the color for the "Save Variable As" box in the "CSV: Get Size Command" [Chrizzz]
- Fixed a bug where disabling Enhanced Protection Mode in Settings would not stick [Christina]
- Fixed a crash when selecting non existing image for deck background [Christina]
- Fixed a crash when a custom Bridge code supplies an incorrect extension type when communicating with SAMMI [Christina]
- Fixed a crash when a local API request tries to access a variable in a non existing object or array [Christina]

#### Known Bugs {#SAMMI_2022-5-2_Bugs}

- DST (aka Summer Time) is not taken into account in Date/Time. A workaround is to substract 1 until it's fixed.
- Some Twitch commands are using Bot Scopes instead of Streamer Scopes, so we've disabled Bot Scopes temporarily.
  - Meanwhile, please revoke your Bot token and use Streamer Scopes for all accounts.

<hr>

## SAMMI 2022.5.1 

#### New Features {#SAMMI_2022-5-1_New}

- When creating an extension command from Bridge, extension boxes can now be also decks, passwords and other types. [Christina]
- Added the "sqrt" operation to commands like Set Local Variable to get the square root of a number [wolbee]

#### Improvements {#SAMMI_2022-5-1_Improvements}

- When creating an extension command from Bridge, you can now choose whether you want it to send its data to Bridge (which is how it normally works) 
or send it as an extension trigger within SAMMI instead (without going through Bridge) when the user uses the Extension command.  [Christina]
  - Extremely helpful if you have one central button acting as a function and want to provide your users with a friendly interface to trigger it from within SAMMI.   
  - Works the same as Send Extension Triggers, except you can use custom boxes.
- When checking for updates, you will no longer get a yellow alert that your Bridge file doesn't match its cloud counterpart, 
as this is expected as soon as any extensions are installed. [Christina]
 
#### UI Changes {#SAMMI_2022-5-1_UI}

- "Search" label is not shown anymore in Hotkey Trigger dropdown. [Sebas]
- Send OBS Request command now has a button to open the OBS websocket docs page [wolbee]
  - it works off the protocol for the OBS Connection specified in the command.
  - if the OBS Connection box contains a variable, it will default to ws5 docs.

#### Removed Features {#SAMMI_2022-5-1_Removed}

- Removed some more unnecessary alerts for regular non error disconnections for Bridge, SAMMI Deck etc. [Christina]
- Removed a check for email scope when a Twitch: Get User Info command is run. [Silverlink]

#### Bug Fixes {#SAMMI_2022-5-1_Fixes}

- Fixed a crash when you pressed Add New Deck menu button [Christina]
- Fixed a crash that sometimes happened on save/run button [Christina]
- Fixed a crash that sometimes happened when saving a deck while the button was already running [Christina]
- Fixed a crash for File Read Line command when a variable was used inside the Line box [Christina]
- Fixed runtime errors. It will still crash, but will display a proper error message now [Christina]
- Fixed a bug where the wrong user ID was being pulled for Twitch Chat message if the message was a reply to another message [Christina]
- Fixed a bug when Pubsub would not connect at all for any other accounts if the first account in the Twitch Connections list was listening to 0 topics [Christina]
- Fixed a bug where some Twitch commands crashed when used with an account linked as a bot or without the required scopes [Christina]
- Fixed a crash that happens when the parent object/array is deleted while using a wait until variable exists/is command [Christina]
- Improved internal WS5 stability [Roadie]
- Fixed a bug that sometimes would incorrectly assign timezones in Date/Time commands and make some commands to crash [Sebas]
- Fixed a visual bug that will shown incorrect hotkeys in Hotkey Triggers [Sebas]
- Fixed a bug where using sin/cos/tan/log10 on an array would overwrite the array [wolbee]

#### Known Bugs {#SAMMI_2022-5-1_Bugs}

- DST (aka Summer Time) is not taken into account in Date/Time. A workaround is to substract 1 until we fix it.
- Some Twitch commands are using Bot Scopes instead of Streamer Scopes, so we've disabled Bot Scopes temporarily.
  - Meanwhile, please revoke your Bot token and use Streamer Scopes for all accounts.

<hr>

## SAMMI 2022.5.0

#### New Features {#SAMMI_2022-5-0_New}

- Command: Deck: Change Status - allows you to enable, disable or toggle a deck status [Christina]
- Command: Deck: Get Status - allows you to get the current status of a deck (enabled/disabled) [Christina]
- Command: Twitch: Delete Chat Message - allows you to delete a chat messages by its ID (retrieved from Trigger Pull Data command) [Christina]
- Command: Twitch: Edit All Rewards - allows you to enable/disable or pause/unpause all channel point rewards at once [Christina]
- Command: HTTP Upload File (developer only due to its complexity) - allows you to upload a file to any server that requries formData object in the body (for example Imgur) [Christina]
- Command: Twitch: Send Whisper - Allows to send a whisper over the Twitch API [Chrizzz]
- Command: TXT: Append Text - Append text to a simple TXT file [Chrizzz]
- Command: File: Read Line - Reads a specific line from a file of your choices [Chrizzz]
- Command: File: Random Line - Reads a random line from a file of your choices (can also save the line number) [Chrizzz]
- Command: File: Read all - Reads all lines from a file of your choices (can be saved either as array or string) [Chrizzz]
- Command: OBS Event Pull - Similiar to Trigger Pull but for WS5 Events [Chrizzz]
- Command: Array: Get Value - Same as Array: Pull but without removing the item [Chrizzz]
- Command: Get Chatters - Returns an object with your chatters username split in categories (viewer, mod, vip, etc) [Sebas]
- Command: String Trim - Deletes spaces at the start and end of a string and extra characters [Sebas]
- Added global variables: SAMMI Core version, SAMMI Bridge Version, SAMMI Deck Version, Array with OBS connection names [Chrizzz]
- Added Options for Trigger Pull: Extension Triggers (Trigger Name, Trigger Type) [Chrizzz]
- Added Shortcuts in the Button Menu: CTRL + S => Save Button, CTRL + R => Run Button, CTRL + N / CTRL + Enter => Add a new Line at the bottom
- Added Twitch Moderation Trigger: Low Trust User (part of moderation topics) - triggers for any new messages from low trust users, useful for immediately banning them [Christina]
- Added Twitch Trigger: Delete Chat Message - trigger for any delete chat message actions [Christina]
- Added Twitch Trigger: Shoutout (you must listen to the new topic in your Twitch Connections tab) - triggers for new Twitch /shoutout [username] chat command [Christina]
- Bridge: Ping Bridge - you can now send a ping to your Bridge from SAMMI, it will respond with the current browser it's running in and you will see a popup in your Bridge as well (only works with the newest Bridge) [Christina]
- New Language: Italian [Bucefalo]
- New local API and webhooks are available in SAMMI (major rework of the early access webhook feature) [Christina]
  - you can now communicate with SAMMI via HTTP requests and command line using CURL 
  - to enable the API server, select open API server in SAMMI Settings and optionally set a password
  - includes /api endpoint for GET and POST requests (similar to Bridge ones), /webhook endpoint for sending webhook triggers to SAMMI
  - added new Webhook button trigger
  - please consult the API Reference on SAMMI Website

#### Improvements {#SAMMI_2022-5-0_Improvements}

- Lots of internal source code improvements for better readability, efficiency and hopefully less bugs [Dev team]
- If downloading new languages fails, you are now prompted to open a direct download link instead and manually replace them [Christina]
- You can now pull message ID for Twitch Chat messages (required for deleting them) [Christina]
- Twitch Reward commands now display Reward Names when saved instead of their IDs (they still only accept IDs, this does not change) [Christina]
- Completely reworked how enabling/disabling decks works, it should be faster, more reliable and less bug-prone now [Christina]
- Check if SAMMI is located in a program files locations and output a warning [Chrizzz]
- Changed Command Names (INI: ..., CSV: ..., TXT: ..., File: ..., Buffer: ...) also renamed CSV: Delete to CSV: Unload [Chrizzz]
- Reworked the file path for 22 file commands (now works with both, the relative path and the full path, also adds the file type automatically) [Chrizzz]
- Added "all" as default option to "Delete Variable" (deletes all local variables in the button) and "Trigger Pull" (Grabs all infos and saves them into an object), this was also possible by leaving the box empty but only a few people used it [Chrizzz]
- Send OBS Requests now has a dropdown with templates for all OBSws5 requests [Sebas, with special thanks to Landie]
- Updated translations [Sebas and translators]
- Added Crash Datetime to the crashes [Sebas]
- Reworked the search function [Chrizzz]:
  - Now works with substrings => "INI" Number would find "INI: Save Number" and "INI: Load Number")
  - LEFT / ESC => Previous Layer
  - RIGHT / TAB / ENTER => Next Layer or if the search was used, it takes the command at pos 0 and uses it
  - UP / DOWN to scroll up & down 
- Reworked INI: Save / Load Text and INI: INI to Object / Object to work with the same replacements [Chrizzz]
- Added Copy ID to Deck menu when you right click (useful for extension makers using the new Deck commands)
- Changed how users get their Twitch Auth Tokens. We now have 2 default flavors called Streamer and Bot. Streamer has almost all scopes that are available except the scopes we don't deem necessary like Stream Key. We don't need that! Bot just has the minimum requirements to listen to certain events and do moderator related stuff. There is also advanced scopes available in dev mode and that the classic scope selector but we don't advice users to use it. [Silverlink]
- Faces are now randomized in the about screen [Silverlink]
- Bridge and extensions [Christina]: 
  - Added [extension_version] you can use in your .sef files. In the near future, Bridge will contain an automatic Version Checker for all installed extensions, so we recommend adding this section to all your extensions now (this will not break installing the extensions in any old SAMMI versions).
  - Added OBSWS5 library to Bridge, you can now use `OBSWebSocket` variable to connect to OBSWS 4 or `OBSWebSocket5` variable to connect to OBSWS 5, both are supported 
  - Added 2 new functions to control deck enable/disable status: getDeckStatus(deckID) and changeDeckStatus(deckID, status = 0, 1, or 2 for toggle)
 
#### UI Changes {#SAMMI_2022-5-0_UI}

- Reworked OBS Connections, Twitch Connections, YouTube Connection and Settings tab [Silverlink]

#### Removed Features {#SAMMI_2022-5-0_Removed}

- Unnecessary Connection alerts for OBS, Twitch, Bridge (there will be only error alerts now) [Christina]
- Deprecated Command: OBS Custom Packet - please do not use this command anymore as it will not properly function [Christina]

#### Bug Fixes {#SAMMI_2022-5-0_Fixes}

- Fixed a bug where a second SAMMI would not automatically reconnect to Bridge/SAMMI Deck if you closed the first SAMMI currently connected to it without completely restarting the second SAMMI first [Christina]
- Fixed a memory leak when saving/running buttons [Christina]
- Fixed a bug where you could not select the last row in a new deck [Christina]
- Fixed a bug where SAMMI would not connect to Twitch when linking an account for the first time [Christina]
- Fixed a bug where SAMMI would not request channel points automatically when linking an affiliate account for the first time [Christina]
- Fixed SAMMI spamming Bridge with lots of unnecessary packets in some cases [Christina]
- Fixed a bug where SAMMI ignored the 'sammi_version' key when installing an extension and would not check for minimum version [Christina]
- Fixed Check Settings button (in Source/Filter change settings command) only showing the first 4 values [Christina]
- Fixed OBS Request command not correctly working with batches for OBSWS 5 [Christina]
- Fixed Channel Point Names not immediately refreshing inside commands after editing them inside SAMMI [Christina]
- Fixed a crash when trying to send an empty alert to SAMMI via Bridge [Christina]
- Fixed a crash when Bridge requests a variable in an undefined object [Christina]
- Fixed an occasional crash that happened on OBS connection [Christina]
- Fixed a crash that sometimes happened when OBS Source or Filter State changed [Christina]
- Fixed a Pubsub crash on anonymous resub gift events [Christina]
- Fixed a Pubsub crash on poll events as Twitch sometimes sends incorrect payload for poll choices [Christina]
- Fixed button crashes when some boxes were not filled out in OBS Motion commands. They now default to 0 instead. [Christina]
- Fixed a crash that would happen when minimizing and maximing SAMMI in quick succession [Christina]
- Fixed a crash when trying to reinstall a non-existing extension [Christina]
- Fixed a crash when trying to load non-supported button image [Christina]
- Fixed a bug when Modify Flag would not be cleared if the button was modified, deleted and recreated [Christina]
- Fixed a bug where some error alert messages coming from OBS were displaying weird characters [Christina]
- Fixed a crash when selecting an empty or non existing file for Bridge [Christina]
- Fixed OBSws5_request Change crop, change position and change scale no longer need all sections to be filled in. [Roadie]
- Add source: Will assume current scene if "scene" is left blank [Roadie]
- Fixed OBSws5_events memory leak [Roadie]
- Fixed an ocasional crash when adding new obs connections [Sebas]
- Fixed a crash when using Check Settings with a variable in the OBS box [Sebas]
- Fixed a crash when the Twitch Channel ID is empty [Sebas]
- Fixed a bug with the hour 12 AM in the Date/Time commands [Sebas]
- Fixed some commands that weren't able to save data inside an Array [Sebas]
- Fully refactored ws5_events to assist with bug fixing. [Roadie]
- Removed the creation of a file with new translations that would reduce fps [Sebas]
- Fixed a crash when using ALT+TAB while moving a deck [Chrizzz]
- Twitch Connections window now doesnt stick to your mouse pointer if you click no to the confirm close window [Roadie]

#### Known Bugs {#SAMMI_2022-5-0_Bugs}

- In certain countries in DST (aka Summer Time), Date/Time commands can add your current timezone to your current time. A workaround is to substract your timezone until we fix it.

<hr>

## SAMMI 2022.4.4

#### New Features {#SAMMI_2022-4-4_New}

- Added JSON checker for when Send OBS Request Command is executed. [Christina]
  - If the JSON is not formatted correctly, you now get an alert, and the request is not sent.
- Added more variables to OBS global variables.
  - port and type [Christina]
  - ip [Chrizzz]
- Added client_language as a global variable [Chrizzz]

#### Improvements {#SAMMI_2022-4-4_Improvements}

- Added 2 new Twitch Scopes (No commands yet, but can be done via HTTP Requests) [Silverlink]
  - Charity Scope
  - Goals Scope
- Optimized Bridge to send default parameters to SAMMI when executing SAMMI methods with empty parameters to prevent SAMMI crashing [Christina]
- When exporting or importing a deck, the lb_version key is now replaced with sammi_version key [Christina]
- SAMMI now automatically fetches data for all OBS connections. [Christinna]
  - the Fetch OBS Data checkbox has been removed from OBS Connections, which should fix several OBS-related crashes.

#### Removed Features {#SAMMI_2022-4-4_Removed}

- Removed 2 Twitch Scopes [Silverlink]
  - Twitch Stream Key (SAMMI does not need the Twitch Stream Key to operate so we removed this)
  - Edit Follows (This is deprecated by Twitch and does nothing anymore)

#### Bug Fixes {#SAMMI_2022-4-4_Fixes}

- AM and PM now work correctly in Date/Time commands [Sebas]
- MMM and MMMM tokens now work again [Sebas]
- Daylight Savings Time is now correctly calculated in Date/Time commands [Sebas]
- Fixed "Divide by Zero" crash when minimizing SAMMI window in some cases [Silverlink]
- Fixed "Can't create a surface with either a width or height with a value less than or equal to zero" error [Silverlink]
- Fixed Twitch connection not getting properly removed when token is alread expired [Christina]
- Fixed crashes when users try to access non existing structure in OBS Request response or save the response into non existing objects/arrays. [Christina]
  - It will now show yellow alert messages instead.
- Fixed OBS Set Scene Transition Settings command crash [Christina]
- Fixed several OBSws5 related bugs, including: [Roadie]
  - Source Delte crashes
  - Source Filter removed crashes
  - New scenes and sources not being added to Pull Source Value list, and crashing if the list was open when the scene was made
  - Opening the source dropdown menu after creating/moving sources
- Fixed a crash when Undo was used in some cases in OBS [Christina]
- Fixed a crash when user tried to insert or delete a value in global array from Bridge [Christina]
- Fixed duplicate messages for OBS Connected/Disconnected alerts [Christina]
- Fixed a crash where SAMMI would try to auto-connect to OBS when there were no OBS connections [Sebas]
- Fixed Send OBS Request command having the default wrong JSON payload in some cases [Christina]
- Fixed Send OBS Request command crash when OBS returns no data in its response due to incorrect user input [Christina]
- Fixed a crash when decks are being dragged around while alt tabbing at the same time [Christina]
- Fixed a crash when user attempts to open About Page without being connected to internet [Christina]
- Fixed a crash when trying to uninstall an extension without a bridge connected [Sebas]
- Fixed crashes when Twitch, OBS and YouTube json settings files are either empty or corrupted. [Christina]
  - It now creates default settings and properly alerts the user instead.
- Fixed a bug where, after deleting an OBS connection, the global variable would not be deleted [Christina]
- Fixed SAMMI displaying moderator as 'Unknown' in some Pubsub moderation alerts [Christina]
- Fixed an ocassional crash when saving a deck [Sebas]
- Fixed a crash when an extension sends incorrect data to trigger [Sebas]
- Fixed a crash when a button was incorrectly saved in previous version [Sebas]
- Fixed an About Window Tags bug [Silverlink]

<hr>

## SAMMI 2022.4.3

#### New Features {#SAMMI_2022-4-3_New}

- Added Reload Bridge button to the Bridge menu [Christina]
- Added a super secret early-access feature - our Patrons can request access [Christina]
- New Language: French [MisterK]

#### Improvements {#SAMMI_2022-4-3_Improvements}

- Significantly improved how error logs are sent to us and processed - please fill out the comment describing what you were doing when SAMMI crashed as it really helps us narrow it down [Christina]
- Bridge Verify button label in the Update Window changed to Reinstall if Bridge versions match, since in this case it just downloads a clean version of Bridge and reinstalls all extensions [Christina]
- New translations added [Sebas + translators]

#### Removed Features {#SAMMI_2022-4-3_Removed}

- Twitch Connected/Disconnected Triggers [Christina]

#### UI Changes {#SAMMI_2022-4-3_UI}

- Fixed YouTube Connections layout [Sebas]
- Remade many buttons and text layout to allow French translation [Sebas]

#### Bug Fixes {#SAMMI_2022-4-3_Fixes}

- lots of ws5-related bugs have been fixed in this update [various]
  - SceneItemRemoved crash
  - SceneItemCreated crash
  - "obsws5_event line 71"
  - "obsws5_event line 355"
  - OBS Pull Source Value now works again for ws5 users
- Fixed SAMMI Core crashing when it's resized sometimes [Christina]
- Fixed a bug where the most recent Patch Notes wouldn't show [Christina]
- Fixed Twitch token revoke crash [Christina]
- Fixed Pubsub connection issues - it no longer freezes for users with higher ping and the connection is made asynchronously now instead [Christina]
  - pubsub_timeout in settings.ini can be deleted if you previously set it up
- Fixed YouTube Test Triggers for Chat in Bridge having is_member and is_verified pull values swapped [Christina]
- Fixed encrypted decks not saving enabled/disabled state [Christina]
  - if you're toggling this on an encrypted deck, it might slighly lag as it needs to decrypt and encrypt it again
- Fixed crash that sometimes occured on Edit Channel Points command (untested) [Christina]
- Fixed a crash after an OBS Connection was renamed and not found in some cases (untested) [Christina]
- Fixed a crash when version window was closed while an update was downloading [Christina]
- Fixed an occasional crash when SAMMI fails to connect to OBS [Christina]
- Fixed a bug where Source Toggle Mute would cause ws5 connection to drop [wolbee]
- Fixed an occasional crash when opening a menu [Sebas]
- Fixed an occasional crash when opening a dropdown [Sebas]
- Fixed a crash when updating from LB2CE to SAMMI [Sebas]
- Fixed a crash when opening the About window and the language package was not updated [Sebas]
- Fixed incorrect value when using X token as an input format in Date/Time Math [Sebas]
- You can now submit your extensions at sammi.solutions/extensions again [Christina]
- Fixed OBSWS connection freeze [Christina]
- Fixed a high ping crash for Pubsub [Christina] 

#### Known Bugs {#SAMMI_2022-4-3_Bugs}

- For Date/Time commands, using the X token for the input format doesn't take into account Daylight Savings Time

<hr>

## SAMMI 2022.4.2

#### Improvements {#SAMMI_2022-4-2_Improvements}

- Made it so that Patrons are only loaded once at the start of SAMMI instead each time you opened the about page [Silverlink]
- Made the requests section of HTTP Request have a dropdown for the most common types of request [wolbee]
  - Other request types can be manually written in, if needed, and all previous commands should still work without any changes needed.
- Change default timeout to 1000 in wait commands [Sebas]

#### UI Changes {#SAMMI_2022-4-2_UI}

- Fixed the weird background on the copy / delete buttons in the variable viewer [Silverlink]
- Changed SAMMI Core font in about page to Nunito [Silverlink]
- Gave some buttons some more room for text [Sebas]
- Added translations to the about window [Sebas + translators]

#### Bug Fixes {#SAMMI_2022-4-2_Fixes}

- Fixed Right-Click -> Delete button not working [Sebas]
- Rewrote obsws5_event to address a multitude of crashes [Roadie]
- Fixed visibility toggle crash on data_behavior [Roadie]
- Fixed crash with missing requestId on ws5 [Roadie]
- Fixed the whole "patch notes not deleting, verify update loop" thing [Roadie]
- Fixed a few instances of "missing text" [Sebas + translators]
- Fixed a few commands sharing an error message [Sebas]
- Stopped you being able to name a button Global [wolbee]
- Fixed a crash on start when SAMMI is scaled [Sebas]
- Fixed a bug with menus [Sebas]
- Fixed a crash when command is incorrectly saved [Sebas]
- Fixed a crash on start when SAMMI was already running [Sebas]
- Fixed a visual bug that didn't update copy and delete button when running a button from edit button window [Sebas]

<hr>

## SAMMI 2022.4.1

Important note for users who had Pubsub connection issues:
- This update includes a temporary workaround until a "more elegant solution" can be found. If you had Pubsub connection issues, please make yourself known in the Discord, and one of the dev team will instruct you on how to fix it.

#### New Features {#SAMMI_2022-4-1_New}

- About page, featuring information on the developers, Patrons, and more. [Dev team]

#### Improvements {#SAMMI_2022-4-1_Improvements}

- Error logs now contain an identifier to help distinguish between repeated reports from the same person or from different people. [Christinna]
  - No personally identifiable information is sent in the report, so reports cannot be linked back to a specific user.
- Shortened the version matching alert. [Sebas]
- Updates to language files. [Translators]

#### UI Changes {#SAMMI_2022-4-1_UI}

- Changed SAMMI Background color to #122c52 matching the rest. [Silverlink]
- Changed Bridge Icon. [Christinna]
- The copy buttons in the Variable Viewer now share a background. [wolbee]

#### Bug Fixes {#SAMMI_2022-4-1_Fixes}

- Fixed a double pop-up when updating languages for SAMMI Core. [Christinna]
- Fixed a bug that reloaded decks from within the edit button screen. [Christinna]
- Array Filter and CSV Math should no longer crash when used with strings. [Sebas]
- Revoking your Twitch token should no longer crash. [Roadie]
- Fixed a crash when creating a reward after duping another with Reward ID swap enabled. [Sebas]
- Checking the version should no longer freeze clicking. [Christinna]
- Fixed the Verify update loop. [Christinna]
- Fixed a bug when trying to install an extension when no files are found. [Christinna]
- Fixed a bug when trying to load a backup if no file was selected. [Christinna]
- Fixed a Pubsub crash on moderator action trigger. [Christinna]
- Fixed a crash on InputVolumeChange OBS trigger. [Roadie]
- Fixed a bug when saving decks. [Christinna]
- Fixed a crash on Source Filter name changes. [Roadie]
- Fixed a bug where the SourceID Menu wasn't working as intended. [Roadie and Sebas]
- Fixed a crash on Source Scale change. [Roadie]
- Fixed an bug when copying variables returned undefined. [Christinna]
- Fixed Ctrl + Z and Ctrl + Shift + Z not always working in deck view. [Christinna]
- Fixed Pubsub connection issue (see note at top). [Christinna]
- Fixed a crash when deck size was left blank. [Christinna]

#### Known Bugs {#SAMMI_2022-4-1_Bugs}

- Button menu option to 'Delete Button' doesn't work currently. Use the keyboard 'Delete' key instead.
- Extension commands for filter boxes do not correctly show source filters.

<hr>

## SAMMI 2022.4.0

#### New Features {#SAMMI_2022-4-0_New}

- Added automatic update checker (you can disable it in the Settings menu), will remind you again in 2 days 
  if there's a new version and you clicked no the last time [Christina]
- Added case-insensitive checkbox in string commands: Replace, Replace All, Position and Count [Sebas]
- Added command to send Twitch Announcements (only default announcements for now, colours coming soon) [Silverlink]
- Added the following shortcuts to the Main Window: [Christina]
  - CTRL+N to create a new deck
  - CTRL+TAB to open/close variable window
- Added the following shortcuts to the Deck Editor Window: [Christina]
  - Double tap on an empty area to create a new button (triple tap to create a new button and enter the edit command screen immediately)
  - CTRL+TAB to open/close variable window
  - CTRL+C to copy a button
  - CTRL+V to paste a button
  - DELETE to delete a button
  - SHIFT+CTRL+Z or CTRL+Y to redo an action
  - CTRL+S to save and exit deck
- Added the following shortcuts to the Command Editor Window: [Christina]
  - CTRL+TAB to open/close variable window to the variables of the button that's currently being edited
- Added new features to the Command Editor Window: [Christina]
  - Save Button - quickly save a button (and the whole deck you're currently editing) without having to exit the command screen window
  - Run Button - quickly save and run a button without having to exit the command screen window
  - Save and Close - save and close a button you're currently editing
  - Cancel - cancel any changes made before pressing Save or Run Button and close a button
- Added CTRL+Left and CTRL+Right to move one word left or right in text boxes [Roadie]
- Added From Channel ID trigger pull value to Trigger Pull command for all Twitch Pubsub and Twitch Chat triggers. 
  This allows you to see which Twitch channel the trigger came from. [Christina]
- Added native Pubsub connection, Transmitter is not required anymore for Twitch connection [Christina]
- Added options to download extensions from 3 external sites (Official Repo, Christinna's Repo and StreamUP.tips) [Silverlink]
- Added the ability for SAMMI to reopen automatically after a crash [wolbee]
- Added the option to save the result of a String Digits Only command as a number instead of a string [wolbee]
- Added "Array Filter" Command - Lets you filter values in an array that fulfil some condition [Sebas]
- Added "Array Map" Command - Lets you make math with every value in the array [Sebas]
- Added "Concat Operator" - Lets you concatenate two values (strings or numbers) [Sebas]
- Added "CSV Column Exists" Command - Checks if a column exists. Returns -1 if it doesn't exist or the column number. [Sebas]
- Added "CSV Math" Command - Lets you find the sum, mean, max and min of a column or row. [Sebas]
- Added "Dev Mode Only" Commands - Set Global Variable, Custom Packet [Christina]
- Added "Object to Array" Command - Lets you convert an object into an array in two different ways: keys or values. [Sebas]
- Added "Date/Time Math" Command - Lets you add or subtract seconds/minutes/hours/days/months/years to a date/time in many different formats. [Sebas]
- Added "Date/Time Diff" Command - Lets you calculate the difference in seconds/minutes/hours/days/months/years between two dates/times in many different formats. [Sebas]
- Added "File: INI to Object" Command - Lets you save all the content of an INI file into an object of objects (each section is an object). [Sebas]
- Added "File: Object to INI" Command - Lets you save all the content of a properly formatted object into an INI file. [Sebas]
- Double clicking on an empty area in a deck will create a new button, triple clicking will create a new button and enter the edit command window [Christina]
- Added localization system to allow SAMMI Core translations [Sebas]
 - Fixed typos in English language [Cyanidesugar]
 - Spanish Translation [Sebas]
 - German Translation [Chrizzz]
- If SAMMI crashes, you can now automatically submit your error log to our developers and leave a comment as well (only available for non button errors) [Christina]
- Added ability for SAMMI to automatically close variable wrapping ("$/") when you open it (by typing "/$") [wolbee]
  - will only work if there is nothing to the right of the cursor, or if the next character is a space
- Can now copy the variable value in Variable Window [Christina]
- Added specific buttons for copying the Variable Value or Variable Path [Silverlink]
- Added a global premade variable deck_connected to check whether SAMMI Deck is connected [Christina]
- Added the following triggers: [Christina]
  - SAMMI Deck Connected - Triggers anytime SAMMI Deck connects 
  - SAMMI Deck Disconnected - Triggers anytime SAMMI Deck disconnects
  - Third Party Connected - Triggers anytime a third party app (i.e. not the official SAMMI Bridge or Deck) connects
  - Third Party Disconnected - Triggers anytime a third party app (i.e. not the official SAMMI Bridge or Deck) disconnects
- Added a check to reduce number of crashes due to email scope missing when doing a Twitch: Get User Info command [wolbee]
- Added Install all Extensions from folder option to Bridge menu - after selecting any file in the selected directory, 
  it will install all the files in the directory. You can decide whether you want to force install them all 
  (will replace the Brigde code + your deck if they're already installed, and ignore any requirements not met, such as minimum SAMMI version
  or Transmitter being connected) or whether you want to decide for each file [Christina]
- Added a super secret shadows setting - put shadows="0.000000" into your settings file to remove shadows in SAMMI [wolbee]
- Added new SAMMI Core icon [Silverlink]
- Added Swap Rewards ID checkbox in the Channel Points Window to swap the ids in all the commands if you dupe a reward [Sebas]

#### Improvements {#SAMMI_2022-4-0_Improvements}

- Optimized how SAMMI detects double clicking in the first place [Christina]
- Button Settings will no longer allow Queue and Overlap to be checked together. Functionally they conflict with each other [Roadie]
- Create Reward for Twitch now has an option to have the reward enabled or disabled upon creation [Roadie]
- Dropdown list icons to a right arrow, to indicate the open to the right [wolbee]
- Dropdown menu buttons icons to a down arrow, to make them more obvious [wolbee]
- Image paths textboxes to only show the image name. No more confusion when sharing decks with images [Silverlink]
- Left clicking on an empty area in a deck does not show a menu anymore, only when right clicked [Christina]
- Renamed Fetch OBS Data command to Send OBS Request command (serves both for fetching OBS data and sending custom packets to OBS) [Christina]
- Removed Set Global Variable and Custom Packet commands (Previously made buttons with these commands will still work) [Christina]
- "Get Date/Time" Command now lets you get the date/time in a lot of new formats (old commands will still work) [Sebas]
- Increased maximum character limit for extension trigger message text box to 500 characters [Christina]
- Button IDs inside Variable Window are now sorted alphabetically, Variable names can be sorted either by type or alphabetically [Christina]
- Premade variable transmitter_connected has been replaced by bridge_connected. 
  transmitter_connected still exists as a premade variable to maintain backwards compatibility, however it will not be displayed in the variable window anymore. 
  Going forward, we recommend using bridge_connected variable instead. [Christina]
- Modified some trigger names (backwards compatibility maintained, no need to change anything in your buttons) [Sebas + Christina]
  lioranboard Shutdown -> SAMMI Shutdown
  lioranboard Deck Reload -> SAMMI Deck Reload
  lioranboard Reset -> SAMMI Reset
  lioranboard Crash -> SAMMI Crash
  Transmitter/Streamdeck Connected -> SAMMI Bridge Connected
  Transmitter/Streamdeck Disconnected -> SAMMI Bridge Disconnected
  - Note: Streamdeck triggers never worked to begin with, they're separate triggers now in SAMMI
- You will receive a yellow notification message in SAMMI Core if any app (Bridge, Deck, Third Party) tried to connect to SAMMI but could not authenticate [Christina]
- Windows inside SAMMI (like Settings and Button Appearance) can now be moved by dragging anywhere on the top bar, not just the tab [wolbee]
- Transmitter has been revamped and changed to Bridge [Christina]
  - the old Transmitter will NOT work with SAMMI anymore, you must update to Bridge
  - the folder name has also changed from Transmitter to Bridge
  - For extension devs: 
    - old extensions are still fully backwards compatible with SAMMI
    - use .sef instead of .lb2 extension for any new SAMMI extensions
    - Twitch user data is no longer stored in LBVars global variable anymore, you must use SAMMI.getTwitchList() to retrieve information such as Twitch user token 
    - old functions LB.X() still work, however using SAMMI.X() instead is preferred now
    - for further info see https://github.com/SAMMISolutions/SAMMI-Bridge 
- Extension file extension .lb2 has been replaced with .sef (SAMMI Extension File), however SAMMI still accepts both .lb2 and .sef files when installing an extension [Christina]
- Shadows are now more consistent across the program [wolbee]
- Improved command alerts (yellow error messages) to show button id, command name and command position. [Sebas]
- Allow Stream Deck option was completely removed from Settings and is enabled by default now [Christina]
- Made by default that all scopes are selected when authorizing your Twitch account [Silverlink]
  - New Open Twitch Beta scopes are also added but are deselected by default, they may not function or not do anything yet. [Silverlink]

#### UI Changes {#SAMMI_2022-4-0_UI}

- Added a white selected area when clicked on a grid with no buttons in it [Christina]
- Lots of UI improvements for consistency and to allow translations [Sebas]

#### Bug Fixes {#SAMMI_2022-4-0_Fixes}

- Fixed a bug where single tapping on a button/deck, moving the mouse and single tapping again on another button/deck would open the button/deck 
  if done in quick succession. Now it only opens it if double clicked on the same button/deck. [Christina]
- Fixed a bug where pressing Run while leaving a Delay field empty caused a crash [wolbee]
- Fixed a bug where creating a new source caused an OBSws error alert [wolbee (with help from TheBurge, devin, and Roadie]
- Extension commands for scene and source boxes are now saving their values from the dropdown menu [Christina]
- CSV Set/Get Box commands now escape stringfied objects/arrays [Sebas]
- Extension files can now be both LF and CRLF [Christina]
- Adding required_extension key in your extension file with a stringified array correctly checks for installed extensions now [Christina]
- Fixed YouTube Subscriber event triggering multiple times in a row [Christina]
- Fixed YouTube showing -1 viewers when live in YouTube settings menu [Christina]
- Fixed Bridge generating broken tabs if Extension names have certain invalid characters in them

#### Known Bugs: {#SAMMI_2022-4-0_Bugs}

- Extension commands for filter boxes do not correctly show source filters

<hr>

## LioranBoard 2 2022.3.2 CE

#### New Features {#LB2CE_2022-3-2_New}

- Added the option to disable Enhanced Protection Mode, allowing LioranBoard to modify/delete any file. [Christina]

#### Improvements {#LB2CE_2022-3-2_Improvements}

- Removed the ability to see your Stream Deck password as plaintext if you disabled the Stream Deck. [Christina]

#### UI Changes {#LB2CE_2022-3-2_UI}

- Updates to the Update Viewer Window [wolbee]
  - Download button now shows if a component is missing
  - Buttons now show "Revert", and Column header shows "Previous", if Latest Version is not ticked
  - Changed status icons
	- green means version numbers match (may still need to Verify though)
	- yellow means update/revert available
	- red means missing

#### Bug Fixes {#LB2CE_2022-3-2_Fixes}

- Fixed a bug where the Release Commands warning was cowering behind the Open Docs button. [wolbee]
- Fixed a bug where Revoke Token needed to be clicked twice in order to work. [Christina]

<hr>

## LioranBoard 2 2022.3.1 CE

#### Important Security Patch {#LB2CE_2022-3-1_Important}

- Disabled file saving/modification/deletion from folders outside of your main LB directory.
	- The LB Dev team discovered that previous versions of LioranBoard 2 allowed any files on your computer
	to be modified, even if they were outside of the main LB directory. This meant that previously, anyone
	could delete/modify your decks, or any important files on your PC, with a single command.

#### New Features {#LB2CE_2022-3-1_New}

- Added new Trigger Pull Data value outcome_amount for predictions (returns the amount of outcomes) [Christina]
- Added two new Twitch Moderation Triggers: deny unban request, approve unban request [Christina]

#### Improvements {#LB2CE_2022-3-1_Improvements}

- Ctrl + Left/Right navigate properly in text boxes [Roadie]
- Updated the alert system to allow for multi-line alerts, including from the Alert Message command [wolbee]
- Delete Key now works when held [Roadie]
- Spelling fixes [Roadie, wolbee & cyanidesugar]
- New Transmitter V6.1 is available [Christina]:
	- Fixed non-existent usernames when testing Twitch triggers
	- If you input custom username in Twitch Chat Message test trigger, it will automatically retrieve user ID to match it
	- Added Twitch Poll, Prediction and Hype Train test triggers (thanks goes to Chrizzz for providing me with example Hype Train payloads)
	- Added YouTube test triggers
	- Changed favicon to our new CE butterfly [wolbee]
	- Note: Twitch test triggers will ONLY work if you're using this new Transmitter with LB version 2022.3.1 or higher
- Changed how YouTube retrieves access tokens, and patched a potential security issue to prevent any other programs from accessing it and potentially depleting the project quota [Christina]

#### UI Changes {#LB2CE_2022-3-1_UI}

- none

#### Bug Fixes {#LB2CE_2022-3-1_Fixes}

- Fixed high CPU usage bug [Roadie]
- Fixed new extension install bug when using Transmitter V6.X [Christina]
- Get Variable Type now returns "button" if given a button ID instead of a variable [Christina]
- Using Ctrl-Z in a delay box no longer crashes the Receiver [Roadie]
- Updater fixed to check latest and previous forks for most current and second most current release [Roadie]
- Fixed the size of the Wait Until Variable Is command [wolbee]
- Fixed Trigger Pull Data for polls incorrectly returning poll name for poll_id pull value instead of poll ID [Christina]
- Fixed LioranBoard crashing after receiving Twitch deny/approve unban request trigger [Christina]
- Fixed misbehaving text in the Init Variables window when Persistent Variables are off [wolbee]
- Fixed a bug where a button wouldn't get pasted if it went off the grid - you will now be prompted
whether you want LB to resize it and paste it anyway [Christina]

<hr>

## LioranBoard 2 2022.3.0 CE

#### New Features {#LB2CE_2022-3-0_New}

- Delete key works in text boxes [Roadie]
- Added option to select a secondary Twitch Client ID [Silverlink] - this is an optional setting for now, but will be required in the future, which will require you to relink Twitch accounts and re-duplicate channel points made with LioranBoard
- Transmitter updated to V6. You can keep using V5 if you do not use the new secondary Twitch Client ID [Christina]
- Added the option to reveal Transmitter in File Explorer [Christina]

#### Improvements {#LB2CE_2022-3-0_Improvements}

- Automatic Updating works again and is safe to use (only for version 2022.3.0 and up). Huge thanks goes to [Roadie]
- Changed Get HTTP Request to HTTP Request, since it supports other methods too [Christina]
- Changed version formatting to 2022.X.X [LB2 dev team]
- Twitch Scam Train renamed to Twitch Hype Train [Christina]
- Get Twitch Connection command now accepts empty box for Account login name, which will default to the main Twitch account if left empty [Christina]
- Confirmation message for copying multiple commands [wolbee]
- Cleaner Trigger Pull Data dropdown [Sebas]
- Cleaner and additional OBS Triggers [Sebas]
- Due to Twitch Prediction outcomes changing from 2 to 10, the following has changed [Christina]:
	The old Twitch: Create Prediction command was renamed to Twitch: Create Prediction 2 Outcomes (all your previously made commands will still work)
	Added new Twitch: Create Prediction command that accepts an array of outcomes (max 10)
	Get Latest Poll/Prediction command can now retrieve Prediction Outcome 1-10 ID
	Trigger Pull Data command can now retrieve Outcome 1-10 Info
- Made commands that have default JSON code in text boxes taller so the code can be seen [wolbee]

#### UI Changes {#LB2CE_2022-3-0_UI}

- Changed the LB2 icon [LB2 dev team]
- Added default channel to the Channel label in the Twitch Chat Message command, to show which channel the message will be sent to if the channel name is left empty [Christina]
- Text/Label modifications, including clearer descriptions, spelling checks etc. [Christina]
- Changed input box names to better reflect what should be put into them: [Christinna]
	Save Variable As => save the result into a new or existing variable
	Added ms, s, db etc. to relevant boxes 
- Added donation, Discord and documentation buttons [Christina & wolbee]
- Changed copy command icon to the regular copy icon (originally scissors) [Silverlink]
- Changed move command icon to something more recognisable [wolbee]

#### Bug Fixes {#LB2CE_2022-3-0_Fixes}

- Fixed a bug that stopped you from resizing the text box and changing extension box color when sending extension commands from Transmitter [Christina]
- Fixed a bug with overlappable, non-persistent, non-queuable buttons not working if triggered with the Trigger Button command. [Christina] 
- Fixed a bug where the Command Line command would not show under Windows commands [Christina]
- Fixed a bug that defaulted Fetch OBS Data and Custom Packet to OBSws5 syntax [wolbee]
- Fixed YouTube crash for Member renewal events [Christina]
- Fixed clipboard clearing on LioranBoard start up (only works for text, images still get cleared) [Christina]
- Fixed Get Variable Type command returning undefined for any button variables (which are all objects) [Christina]
- Fixed ini files not properly getting .ini appended when the file name is 3 letters long [Christina]
