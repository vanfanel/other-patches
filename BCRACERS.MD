Patches that improve games on different platforms.

# BC Racers (MS-DOS) – Enhanced Controls Patch V5

This patch improves keyboard and gamepad controls, allowing the entire game to be played with a modern digital controller without requiring a keyboard during gameplay.

### Keyboard improvements

- UP: Accelerate.
- DOWN: Brake.
- LEFT / RIGHT: Steer.
- CTRL: Attack.
- SPACE: Turbo.
- P: Pause (unchanged).

### Gamepad improvements

- Extended joystick support from two to four buttons.
- Button 1: Brake.
- Button 2: Accelerate.
- Button 3: Turbo.
- Button 4: Attack.
- Fully digital left/right steering.
- Steering independent of the original joystick calibration settings.
- UP and DOWN are no longer used for acceleration and braking.

### Menu and interface improvements

- Navigate menus using the gamepad.
- Select characters using LEFT and RIGHT.
- Confirm menu options and character selection using the acceleration button.
- Cancel character selection using the brake button.
- Continue through the RESULTS and SEASON RESULTS screens using the acceleration button.
- Prevent held buttons from accidentally skipping screens or confirming multiple selections.
- Original keyboard navigation remains available.

### MiSTer Z486 configuration

- Joystick Type: **4 Buttons**
- Joystick Axes: **Count 0+256**

Optionally, map START to the P key through MiSTer's button/key remapping feature to pause and resume the game directly from the controller.

### Installation

Apply the IPS patch to the original BCRACERS.EXE with SHA256SUM:
`8a2c0fcc40ca7bcfa6467d29ee411372910cd0bd79ece0862a80a0e0aad4371e`
No changes to `SETUP.EXE`, configuration files or the MiSTer core itself are required.
