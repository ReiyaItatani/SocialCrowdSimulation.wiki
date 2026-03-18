# Editor Window

Reference for the Social Crowd Simulation editor window and its three panels.

To open, select **CollisionAvoidance > Social Crowd Simulation**.

![Editor Window](images/editor-window-overview.png)

## Prerequisites

- Social Crowd Simulation package installed ([Installation](Installation))

## Scene Setup panel

Creates an **AvatarCreator** GameObject in the scene and adds required tags.

Click **Create AvatarCreator** to create the GameObject. The following tags are added automatically:

| Tag | Purpose |
|-----|---------|
| `Agent` | Identifies agent GameObjects |
| `Group` | Identifies group-member agents |
| `Wall` | Marks wall colliders for avoidance |
| `Object` | General object tag |
| `Obstacle` | Marks obstacle colliders for avoidance |

> [!IMPORTANT]
> Run **Create AvatarCreator** once per scene before spawning agents.

## Auto Setup panel

Converts Humanoid models into fully configured agent prefabs.

![Auto Setup](images/auto-setup-window.png)

### Drop zone

Drag one or more Humanoid models into the drop zone. The package saves each agent prefab to `Assets/Resources/<ModelName>/Agent.prefab`.

### Advanced Settings

The package loads default assets from `Sample/QuickStart/ForPrefabCreator/`. Expand **Advanced Settings** to override:

| Asset | Description |
|-------|-------------|
| Motion Matching Data | Animation database for motion matching |
| Animator Controller | State machine for animation control |
| FOV Mesh | Mesh used for field-of-view detection |
| Avatar Mask | Upper body animation mask |
| SmartPhone Mesh | Phone prop model for phone-use animations |
| Audio Clips | Voice lines for the agent |

### Validation

> [!WARNING]
> The model must have an **Animator** component with a **Humanoid** rig. The status banner shows green when the model is ready and yellow when assets are missing.

## Create Player panel

Adds a first-person controllable player to the scene.

### Fields

| Field | Description |
|-------|-------------|
| **Motion Matching Data** | Assign `Sample/QuickStart/ForPlayerCreator/MotionMatchingData.asset` |
| **Humanoid Avatar** | Assign any Humanoid model |

Click **Create Player** to add the player to the scene.

### Controls

| Key | Action |
|-----|--------|
| **WASD** | Move |

## Next steps

- [Quick Start](Quick-Start) — step-by-step prefab and scene creation
- [Agent Manager](Agent-Manager) — tune force weights and debug gizmos
