# Quick Start

Create a crowd simulation scene in 10 minutes.

> [!TIP]
> Watch the [video tutorial](https://youtu.be/U8zkxdCCsnY) or open the demo scene at `Sample/SocialCrowdSimulationDemo.unity`.

## What you build

In this tutorial, you create agent prefabs, define a crowd, place paths, and run the simulation. By the end, agents walk along paths, avoid each other, and navigate around obstacles.

## Prerequisites

- Social Crowd Simulation package installed ([Installation](Installation))
- An open Unity scene

## Step 1: Create agent prefabs

1. Open **CollisionAvoidance > Social Crowd Simulation > Auto Setup**.
2. Drag one or more Humanoid models into the drop zone. The package saves agent prefabs to `Assets/Resources/<ModelName>/Agent.prefab`.

![Auto Setup](images/auto-setup-window.png)

> [!NOTE]
> The package loads default animation and mesh assets from `Sample/QuickStart/ForPrefabCreator/`. To use custom assets, expand **Advanced Settings**.

## Step 2: Define the crowd

1. Select **Create > SocialCrowdSimulation > Agent List**. A new AgentList asset appears in the Project window.
2. Add entries for individual agents or groups.

![Agent List](images/AgentList.png)

> [!NOTE]
> **Individual** agents walk alone at a configurable speed range. **Group** agents (2–3 per group) walk together — assign a unique **Group Name** to each group.

## Step 3: Set up the scene

1. Open **CollisionAvoidance > Social Crowd Simulation > Scene Setup**.
2. Click **Create AvatarCreator**. An **AvatarCreator** GameObject appears in the Hierarchy with `AgentManager` and `AvatarCreatorQuickGraph` components.

## Step 4: Configure paths and spawn agents

1. Drag a PathGraph from `Sample/QuickStart/ForAvatarCreator/` into the scene.
2. Select the **AvatarCreator** GameObject in the Hierarchy.
3. Assign your **AgentsList** asset to the **AgentsList** field in the Inspector.
4. Assign the **PathGraph** to the **QuickGraph** field.
5. Set **SpawnRadius** and **SpawnMethod** (OnNode or OnEdge).
6. Open **Window > AI > Navigation** and click **Bake**. A blue NavMesh overlay appears in the Scene view.
7. Click **Instantiate Avatars**. Agent GameObjects appear at path nodes in the Hierarchy.

> [!WARNING]
> Bake the NavMesh before clicking **Instantiate Avatars**. Agents require a NavMesh to navigate.

## Step 5: Run the simulation

1. Click **Play**. Agents walk along paths, avoid each other, and navigate around obstacles.

![Simulation Running](images/collision_avoidance.gif)

## Next steps

- [Editor Window](Editor-Window) — explore all editor tools
- [Environment Setup](Environment-Setup) — add walls and obstacles
- [Pipeline](Pipeline) — understand the 5-layer architecture
