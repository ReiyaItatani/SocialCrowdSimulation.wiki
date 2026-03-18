# Environment Setup

Add walls and obstacles that agents detect and avoid.

## Prerequisites

- Scene Setup completed ([Editor Window > Scene Setup](Editor-Window#scene-setup-panel))

## Add a wall

1. Create a **Cube** in the scene (or drag one from `Sample/QuickStart/ForSetUpEnvironment/`).
2. Select the GameObject and set the tag to **Wall** in the Inspector.
3. Click **Add Component** and add the **NormalVector** component. Agents now detect and steer away from this wall at runtime.

## Add an obstacle

1. Create any 3D object in the scene (or drag one from `Sample/QuickStart/ForSetUpEnvironment/`).
2. Set the tag to **Obstacle**.
3. Click **Add Component** and add the **NormalVector** component. Agents avoid this obstacle at runtime.

> [!TIP]
> Sample wall and obstacle prefabs with correct tags and components are available in `Sample/QuickStart/ForSetUpEnvironment/`.

> [!NOTE]
> The **NormalVector** component computes surface normals that the avoidance system uses to calculate repulsion direction.

## Required tags

The following tags are auto-created when you run **Scene Setup > Create AvatarCreator**:

`Agent` · `Group` · `Wall` · `Object` · `Obstacle`

If a tag is missing, run **Scene Setup** again from the [Editor Window](Editor-Window#scene-setup-panel).

## Next steps

- [Pipeline](Pipeline) — understand how wall and obstacle forces work in L4 (Decision)
- [Agent Manager](Agent-Manager) — adjust `wallRepForceWeight` and `avoidObstacleWeight`
