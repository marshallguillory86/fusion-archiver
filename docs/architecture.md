# Architecture

Fusion's API exists only inside Fusion, so the program has two parts.

- **`FusionArchiver/archiver_core.py`** is plain Python with no Fusion import. It holds the settings, the rules that sort designs from imported models, file names and paths, the resume state, the inventory and the main loop. It reaches documents only through the `Source` and `OpenedDoc` protocols.
- **`FusionArchiver/FusionArchiver.py`** is the thin adapter. It shows the settings dialog and the progress window, and implements those protocols with Fusion's API.

A run writes the exported files, `inventory.csv`, `state.json` and a log into the output folder the person chose. Nothing is sent anywhere.

The tests run the core directly, and run the adapter against a stub of Fusion's API.
