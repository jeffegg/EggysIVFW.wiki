# Notes
Please note support for this new FW updater requires at least Eggy's FW v0.2.4 or later(earlier versions were missing some code) or Pentair's original FW.
# Python pacakges needed
tabulate => pip install tabulate

# Features
1) Allow selection of UART port
2) Read and download of official FW release versions from GIT Hub directly.
3) Enumerate all valve (Eggy's FW or Pentair's FW)
4) Allows selection of valves found or enter a custom, address, UUID and FW type.
5) Verification and recovery of each 64 byte block when downloading. Works well in noisy environment with Pentair Valve's shouting.
6) Significant improvement of FW update time (around 1 minute vs 7)

## Usage

```python
import main
fwu = main.FWUpdater()
fwu.fw_updater()
# Follow the instructions on screen
```
<img width="612" alt="image" src="https://github.com/jeffegg/EggysIVFW/assets/1361872/f79ca32f-e28a-4f83-98e2-2987ba4b199c">

