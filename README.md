# XbTube settings

Remote settings for [XbTube](https://github.com/slanginbeans/xbtube), the
YouTube app for modded Xbox 360 consoles. The app reads `remote-config.json`
from this repository at every start, so it can follow YouTube's changes
(which client identities and versions it accepts) without a rebuild.

- Same format as the console's `config.json`. Only the keys present change
  anything; the console's own `config.json` still wins.
- Keep it valid JSON: an invalid file is ignored (the app logs
  "remote settings ignored").
- Nothing private belongs here: this repository is public.
