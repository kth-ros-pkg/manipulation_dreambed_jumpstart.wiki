## Important
The manipulation dreambed doesn't run verification on the simulator, it's assumed that the results from the portfolio methods are correct. Hence, before testing your methods on a real robot, please make sure that they work as expected.

---

## Programming guidelines
Any new method that is going to be integrated into the dreambed needs to inherit from one or more of the following abstract class definitions:

* [ArmPlanner](https://github.com/kth-ros-pkg/manipulation_dreambed/blob/master/src/manipulation_dreambed/MethodTypes.py#L125)
* [ArmController](https://github.com/kth-ros-pkg/manipulation_dreambed/blob/master/src/manipulation_dreambed/MethodTypes.py#L146)
* [GraspPlanner](https://github.com/kth-ros-pkg/manipulation_dreambed/blob/master/src/manipulation_dreambed/MethodTypes.py#L170)
* [GraspController](https://github.com/kth-ros-pkg/manipulation_dreambed/blob/master/src/manipulation_dreambed/MethodTypes.py#L188)



All the abstract classes presented above follow a general set of guidelines for portfolio methods, by inheriting from the class [PortfolioMethod](https://github.com/kth-ros-pkg/manipulation_dreambed/blob/master/src/manipulation_dreambed/MethodTypes.py#L10), that contains the following abstract methods:

```python
getName(self)
getParameters(self, role, paramPrefix)
getConditionals(self, role, paramPrefix)
getForbiddenConfigurations(self, role, paramPrefix)
initialize(self)
allocateResources(self, roles=None)
releaseResources(self, roles=None)
destroy(self)
getRoles(self)
hasResourceConflict(self, activeRoles)
supportsBatchProcessing(self, roleSequence)
executeBatch(self, context, batchInput, parameters, getWorldStateFn)
```

---

### Examples

The [kmr_dream_portfolio] ROS package can serve as a good example on how to integrate new methods into the dreambed. In the file ```src/kmr_dream_portfolio/kth/hfts_grasping.py```, we can find implementations of:

* An ArmPlanner, called [BiRRTMotionPlanner](https://github.com/kth-ros-pkg/kmr_dream_portfolio/blob/master/src/kmr_dream_portfolio/kth/hfts_grasping.py#L86)
* A GrasPlanner, called [HFTSGraspPlanner](https://github.com/kth-ros-pkg/kmr_dream_portfolio/blob/master/src/kmr_dream_portfolio/kth/hfts_grasping.py#L164)
* A combination of GraspPlanner, GraspController, ArmPlanner, and ArmController, called [IntegratedHFTSPlanner](https://github.com/kth-ros-pkg/kmr_dream_portfolio/blob/master/src/kmr_dream_portfolio/kth/hfts_grasping.py#L235)

---

## Parameter files

Any new portfolio of methods should provide the following files:

### Portfolio methods signatures (YAML)

In this file, the signature of all the planners and controllers should be listed and described. The file should have the following header:

```yaml
paths: $ROS_PACKAGE_PATH(example_dreambed)/src/
portfolio:
```
After the 'portfolio' tag, each of the methods should be described, as follows:

```yaml
- package: example_dream_portfolio.kth
  module: example_grasping
  class: ___Planner
  types: ___Planner
  parameters: {node_name: _____}
```


### Scene description (YAML)
In this file, the world frame, pose of the robot model, its initial configuration, and the objects that will appear in the scene are defined.

The header of the file should have this structure:

```yaml
robot: !Robot
    pose: !Pose {orientation: !ndarray '[0.0, 0.0, 0.0, 1.0]', position: !ndarray '[0.0, 0.0, 0.0]', frame: world}
    name: robot_model_name
    configuration: {joint1: 0.0, joint2: 0.0, joint3: 0.0, joint4: 0.0, finger_joint1: 0.0, finger_joint2: 0.0}
    grasped_object: None
```

If you want to add some objects to the scene, it should be done as:

```yaml
objects:
    -   !Object
        name: object1
        object_class: object_class1
        pose: !Pose {orientation: !ndarray '[0.0, 0.0, 0.0, 0.0]', position: !ndarray '[0.0, 0.0, 0.0]', frame: world}
    -   !Object
        name: object2
        object_class: object_class2
        pose: !Pose {orientation: !ndarray '[0.0, 0.0, 0.0, 0.0]', position: !ndarray '[0.0, 0.0, 0.0]', frame: world}
worldFrame: world
```

### Tasks definition (YAML)
The actions that will be executed by the portfolio methods need to be defined in this file. The format you should follow is:

```yaml
!Task
actions:
- !MoveArmAction
  constraints: {}
  goal: !GraspReference {graspActionName: grasp_example}
  name: moveExample
- !GraspAction
  constraints: {}
  name: grasp_example
  objectName: example_model
```



### Example files

A correct implementation of the above is contained in the [kmr_dream_portfolio] package:

* [Portfolio methods signatures](https://github.com/kth-ros-pkg/kmr_dream_portfolio/blob/master/data/kth_portfolio.yaml)
* [Scene description](https://github.com/kth-ros-pkg/kmr_dream_portfolio/blob/master/data/test_scene.yaml)
* [Tasks definition](https://github.com/kth-ros-pkg/kmr_dream_portfolio/blob/master/data/test_task.yaml)

