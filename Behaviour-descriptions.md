**Behaviours**

**1.ElectLeader**

**PRE-CONDITION:** 

Robot is connected to a network

**POST-CONDITION:** 

Failure if no timely reply from another robot.
Otherwise this robot and another robot have formed a pair.

**DESCRIPTION**

Robot broadcasts a message to determine if there is another robot alive in the room.
If another robot replies, the two robots exchange messages to make a pair first robot, second robot.

A handshake is made between the two robots. Each robot sends a message of its existence to the other robot. The robot that is closest to the table is elected the leader. The other robot that is not the leader moves away from the table and the leader. The second robot sends a <em>movedAway</em> messsage to the leader confirming that the way has been cleared for the leader to move to the table. Upon receiving the <em>movedAway</em> message from the other robot, the leader aligns itself to the table. After the leader has aligned itself to the table, a message is sent to the other robot confirming its status. When the other robot receives this message, it aligns itself to the opposite side. 


**2. RunAway**

**PRE-CONDITION:** 

Robot is anywhere in the room

**POST-CONDITION:** 

Robot has made a U-turn and moved away for t seconds.

**DESCRIPTION** 
Robot makes a U-turn and moves away in that direction for t seconds avoiding obstacles

**3.GetOutOfTheWay**

**PRE-CONDITION:** 
- Robot is the second robot of a pair

**POST-CONDITION:** 
- Robot is away from the table.

**DESCRIPTION** 
Robot looks for the table and moves away from it if it is close to the table.
The robot checks the direction of the object. Once the direction of the object if found, the robot turns and walks away from the object.


**4. AlignToOtherSideOfTable**

**PRE-CONDITION:** 
 - Both robots are on the same side of the table
 - each robot finds the other robot when it scans for objects. Each robot stores whether the other robot was seen on the left, right or centre.

**POST-CONDITION:**  
 - The leader and the other robot are on opposite sides of the table.

**Description**

The two robots look around until they find the table. Once the table is found, each robot calculates its distance to the table. The robot closest to the table becomes the leader. Once the leader has been selected, the robot that is not the leader looks around for the position of the leader by looking left, right and spinning around.
The other robot waits for the READY TO MOVE signal from the leader to move to the other side of the table. The leader sends the READY TO MOVE signal when it has aligned close to the edge of the table. Upon receiving this message, the other robot navigates to the opposite side of the leader to the other side of the table. 

**5. LookForTable** : There are no pre-conditions for this behaviour. The post-conditions are
- the robot has stopped.
- the robot is either facing the table or has not found the table within the set time limit.

If the previous behaviour was successful, the robot can approach the table. The robot aims at the nearest corner of the table so that it will be well positioned later to assess which side of the table is the longest by simply looking left and right.

**6. GoToTable** : The pre-condition is that the table is in the field of view of the robot. The post-condition is the corner of the table is in the central bottom region of the field of view. That is, the robot is close to a corner of the table.

After determining which side adjacent to the corner is the longest, the robot performs a walk sideways (like a crab) to position itself at the middle of the longest side of the table.

**7. PositionToCentreOfTableSide** : The pre-condition is that the robot is standing close to a corner of the table. The post-condition is that the robot is standing close to the middle of the long side of the table. The robot is now in a position to put its arms under the table and lift it.

**8. Recentre to middle of table**

Pre-condition: Robot is aligned at the longer edge of the table.

Post-Condition: Robot is aligned in the centre of the longer edge of the table.

**9. GoToOppositeSideOfTable** : The pre-conditions are
- the table is in the eld of view of the robot.
- Robot 1 is positioned at a long side of the table.

The post-condition is Robot 2 is positioned opposite to Robot 1 across the table. Robot 2 can detect whether Robot 1 stands behind the table by checking whether the image blob of the table is connected. When Robot 2 arrives at its target position opposite to Robot 1, it sends a signal to Robot 1. Once the signal is received, Robot 1 can initiate the simultaneous movement of the two robots. The MoveTable behaviour is essentially the same for Robot 1 and Robot 2 apart from the signalling part as Robot 1 orchestrates the motion.

**10. MoveTable** : The pre-condition is that the robot is standing at the long side of the table opposite to the other robot. The post-condition is the table has been moved sideways by a predened distance. The behaviour MoveTable relies on the repeated iteration of five other behaviours. These behaviours are PositionToCentreOfTableSide, PrepareToMoveTable, LiftTable, SmallStepSideWays and LandTable. A synchronised version of the behaviours of Section 3.1 is used in this scenario. 

**11. PrepareToMoveTable** : The pre-condition is that the robots are positioned at the centre of the opposite long sides of the table. The post-condition is the protocol handshake has been completed. In particular, both
robots have sent and received a ReadyToLift message.

**12.Behaviour GoToTheLiftingPoint**:

**PRE-CONDITION:** 

Robot is at the corner of the table

**POST-CONDITION:**  

Robot is in the middle of the longest side of the table.

**Description**
Turning its head, the robot measures the two sides adjacent to the corner.

