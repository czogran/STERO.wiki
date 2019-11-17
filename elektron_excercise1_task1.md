## 2.1 TASK DESCRIPTION
Linear interpolation of points using ONLY fixed velocities.
A movement is inicialized in point (0,0,0) [x,y,theta] and next control points are counted realing on (assumtion) that previous movement action was perfectly executed.

## ALGHORITHM DESCRIPTION
A program counts time which robot needs to overcome a distance and next publishes approperiate engine setup, goes sleep for this time and after wake up it stops a robot.
<br/>There is an error conected with that robot isn't starting in ended time and also needs some time for stopping.
<br/>Example of setting up forward movement.

    #stopping robot
    #it should wait a while to stop completly, then new velocity is given
    velocity_publisher.publish(stop_msg)
    rospy.sleep(0.1)
   
    #forward  movement of robot 
    vel_msg.linear.x=velocity_x
    vel_msg.angular.z=0
   
    velocity_publisher.publish(vel_msg)

    sleep_x=distance/velocity_x
