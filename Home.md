# Social Crowd Simulation

Simulate realistic pedestrian crowds with social forces, group behavior, gaze control, and motion matching animation.

![Collision Avoidance](images/collision_avoidance.gif)

[MIG2024 Paper](https://dl.acm.org/doi/10.1145/3677388.3696337) | [Computers & Graphics 2025](https://www.sciencedirect.com/science/article/pii/S009784932500127X)

## Key features

- Steer agents toward goals with a social force model
- Avoid collisions through urgent avoidance and anticipated collision prediction
- Form natural groups with cohesion, repulsion, and alignment forces
- Direct agent gaze with a realistic attention model
- Animate agents with [motion matching](https://github.com/JLPM22/MotionMatching)
- Customize each pipeline layer independently through interfaces

> [!NOTE]
> Requires **Unity 2021.2+** with **Universal Render Pipeline (URP)**.

## Getting Started

| # | Page | Type | |
|:-:|------|------|-|
| 1 | [Installation](Installation) | How-to | Install the package via Package Manager |
| 2 | [Quick Start](Quick-Start) | Tutorial | Create your first crowd simulation in 10 minutes |
| 3 | [Editor Window](Editor-Window) | Reference | Scene Setup, Auto Setup, and Create Player panels |
| 4 | [Environment Setup](Environment-Setup) | How-to | Add walls and obstacles |

## Reference

| Page | Type | |
|------|------|-|
| [Pipeline](Pipeline) | Explanation | 5-layer architecture and how to swap layers |
| [Agent Manager](Agent-Manager) | Reference | Force weights, motion matching, and debug gizmos |
