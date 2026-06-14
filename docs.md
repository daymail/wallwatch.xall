WALLWATCH VISUAL ENGINE MAN PAGE v1.0.0
=============================================
This module acts as a bridge daemon watcher targeting global systems wallpaper
and theme settings files context configuration layout tracking matrices.

OPERATIONAL GUIDELINES:
  1. Ensure that the background socket connection handshake is active.
  2. Edit your local active configuration file using properties values like:
     options = { border_type = "rounded", theme = "dark" }

PLUGIN OPTIONS:
>theme
  1. auto(bool) - set auto scheme generation. If true, a cli tool that generates a palette must be present.
>border_type
  - 

Keybind actions:
- contains an action and it's paired info + [command] and it's default key
edit - toggle palette editor. [:editor] <e>

Editor:
Use tab to cycle through live view changes
