# Agent Manager

Configure force weights, goal parameters, motion matching, and debug gizmos for all agents.

Select the **AvatarCreator** GameObject to view the Agent Manager in the Inspector.

![Agent Manager](images/AgentManager.png)

## Prerequisites

- AvatarCreator created via [Scene Setup](Editor-Window#scene-setup-panel)

## Force weights

The decision layer (L4) combines 6 forces into the agent's desired direction:

```
DesiredDirection = normalize(
    ToGoal       * w₁  +
    Avoidance    * w₂  +
    Anticipated  * w₃  +
    Group        * w₄  +
    Wall         * w₅  +
    Obstacle     * w₆
)
```

> [!NOTE]
> L4 normalizes the sum of all weighted forces to produce the final desired direction. See [Pipeline > L4](Pipeline#l4-decision) for the full I/O diagram.

| Weight | Default | Force | Description |
|--------|---------|-------|-------------|
| `toGoalWeight` | 1.5 | **ToGoal** | Steers the agent toward its current goal position |
| `avoidNeighborWeight` | 0.5 | **Avoidance** | Evades agents in the immediate avoidance area |
| `avoidanceWeight` | 2.3 | **Anticipated Collision** | Avoids predicted future collisions with neighbors |
| `groupForceWeight` | 0.5 | **Group** | Maintains group formation (cohesion + repulsion + alignment) |
| `wallRepForceWeight` | 0.3 | **Wall** | Repels the agent from `Wall`-tagged objects |
| `avoidObstacleWeight` | 1.0 | **Obstacle** | Steers the agent away from `Obstacle`-tagged objects |

> [!TIP]
> You can adjust force weights during Play mode to see changes in real time.

For detailed force descriptions, see the papers: [MIG2024](https://dl.acm.org/doi/10.1145/3677388.3696337) / [Computers & Graphics 2025](https://www.sciencedirect.com/science/article/pii/S009784932500127X).

## Goal parameters

| Parameter | Default | Range |
|-----------|---------|-------|
| `goalRadius` | 2.0 | 0.1–5.0 |
| `slowingRadius` | 3.0 | 0.1–5.0 |

## Motion matching parameters

| Parameter | Default |
|-----------|---------|
| `MaxDistanceMMAndCharacterController` | 0.1 |
| `PositionAdjustmentHalflife` | 0.1 |
| `PosMaximumAdjustmentRatio` | 0.1 |

## Debug gizmos

> [!TIP]
> Enable gizmos during Play mode to visualize force vectors and motion matching data in the Scene view.

### Path controller

| Toggle | Description |
|--------|-------------|
| `ShowAvoidanceForce` | Urgent avoidance vector |
| `ShowAnticipatedCollisionAvoidance` | Anticipated collision vector |
| `ShowGoalDirection` | Goal direction |
| `ShowCurrentDirection` | Current movement direction |
| `ShowGroupForce` | Group force vector |
| `ShowWallForce` | Wall repulsion vector |
| `ShowObstacleAvoidanceForce` | Obstacle avoidance vector |

### Motion matching

| Toggle | Description |
|--------|-------------|
| `DebugSkeleton` | Skeleton visualization |
| `DebugCurrent` | Current pose |
| `DebugPose` | Target pose |
| `DebugTrajectory` | Predicted trajectory |
| `DebugContacts` | Contact points |

## Save and load settings

Export or import all Agent Manager parameters as a JSON file using the **Save** and **Load** buttons in the Inspector.

## Next steps

- [Pipeline](Pipeline) — understand how each force maps to a pipeline layer
- [Environment Setup](Environment-Setup) — add walls and obstacles that respond to force weights
