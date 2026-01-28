# Scene Loop Blueprint

Home Assistant automation blueprint for cycling through multiple scenes.

## Features

### Simple Version (scenes_loop_simple.yaml)
- Control infinite loop via virtual switch
- Play multiple scenes in selected order
- Unified transition and delay settings
- Time condition support (start/end time, weekdays)
- Additional global conditions support

### Detailed Version (scenes_loop_detail.yaml)
- Control infinite loop via virtual switch
- Up to 10 configurable scenes
- Individual transition and hold time per scene
- Time condition support (start/end time, weekdays)
- Additional global conditions support

## Installation

### Method 1: Manual Installation
1. Copy the YAML file to Home Assistant's `/config/blueprints/automation/woowtech` directory
2. Reload blueprints or restart Home Assistant

### Method 2: Import via URL
In Home Assistant UI:
1. Go to Settings → Automations & Scenes → Blueprints
2. Click "Import Blueprint"
3. Enter the blueprint URL
   - Simple Version:
     ```
     https://github.com/WOOWTECH/HA_blueprint_scenes_loop/blob/main/scenes_loop_simple.yaml
     ```
   - Detailed Version:
     ```
     https://github.com/WOOWTECH/HA_blueprint_scenes_loop/blob/main/scenes_loop_detail.yaml
     ```

## Configuration

### Required Settings

| Parameter | Description |
|-----------|-------------|
| Virtual Switch | Select an input_boolean as the control switch. Turn on to start loop, turn off to stop. |

### Simple Version Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| Scene List | Select scenes to cycle through, executed in selection order | None |
| Delay (seconds) | Wait time between scenes | 0 |
| Transition (seconds) | Scene fade in/out duration | 0 |

### Detailed Version Parameters

Each scene slot (1-10) includes:

| Parameter | Description | Default |
|-----------|-------------|---------|
| Scene | Select the scene entity to execute | None |
| Transition (seconds) | Fade in/out duration for this scene | 5 |
| Hold Time (seconds) | Duration to maintain this scene | 60 |

### Time Conditions (Optional)

| Parameter | Description | Default |
|-----------|-------------|---------|
| Start Time | Automation effective start time | 00:00:00 |
| End Time | Automation effective end time | 23:59:59 |
| Active Days | Select active weekdays | All |

### Additional Global Conditions (Optional)

Add any condition type, such as:
- State conditions
- Numeric state conditions
- Template conditions
- Device conditions

All conditions must be met for the loop to execute.

## Usage Examples

### Scenario 1: Ambient Lighting Loop
Use the simple version to select multiple lighting scenes with appropriate delays to create dynamic ambiance.

### Scenario 2: Showroom Scene Rotation
Use the detailed version to set different hold times and transitions for each scene, suitable for commercial displays.

## Notes

1. Ensure an input_boolean helper is created as the control switch
2. Loop automatically stops when the switch is turned off
3. Automation mode is `restart` - re-triggering will restart the loop

## Author

WOOW TECH CO., LTD.
