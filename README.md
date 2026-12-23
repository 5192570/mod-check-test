# Mod check test

**Only for testing. Do not use this as a mod.**

It tries out how [Tessel](https://github.com/GloriousEggroll/tessel-desktop) mods are checked by tessel-mods before they
are added. The content is swapped between three small mods. None of them changes anything you can see:

1. One that needs a newer tessel-mods than there is. It must be refused.
2. One tested only with another version of tessel-dock. It gives a warning, but can be added.
3. One that styles something that does not exist. The check names it.

Not made or endorsed by the Tessel project.
