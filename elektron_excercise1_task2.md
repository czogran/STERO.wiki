## 2.2 TASK DESCRIPTION
Linear interpolation of points using odometry data.
A movement is inicialized in point (0,0,0) [x,y,theta] and next control points are counted realing on robot's odomentry sensor (turning robot till the given angle and moving forward till going to minimum distance from the given point).

## ALGHORITHM DESCRIPTION
</br>A script is working in this way:
It releasing a path given on `chatter` topic with ROS path message (user sends this message on this topic).
A whole idea of controlling robot goes about switching between ROS subscribers.
It means that it unregisters from one and starts listen for another one
on the same topic but with different callback function.
Each callback function is in charge of a different phase of movement.
</br>There are three separate phases of movement:
* In first it turns in dirrection of a given point. 
(points are given in relative way[- 1 , 1 , 0] it means that it moves one unit in x axis and on on y axis)
* In second phase it goes to this point
* And in third it turns a given angle

</br>When a message comes it runs in "loop":
* Talker inicialize odom listener and starts function `move_beginner`
* Which starts listner for `beginning turn` (`turn function` is a callback)
* When turn ends it calls `forward` function
* Which goes to `last_turn`
* After turning to given position there is a try to get new pose from path.
When it is accomplished with succes it goes back to `move_beginner`.

</br> Example of forward function:
</br>


    def forward(data):
       global distance
       global distance_moved
       global previous_position
       global current_position
       global odom_subscriber
       global angle_moved
       global vel_msg
    
    
       current_position=data.pose.pose.position
       diff_x=current_position.x-previous_position.x
       diff_y=current_position.y-previous_position.y
       distance_moved +=math.sqrt(pow(diff_x,2)+pow(diff_y,2))
       previous_position=current_position
    
       velocity_publisher.publish(vel_msg)
    
       print("\nforward data")
       print("distance: %f" % distance)
       print("distance moved: %f" % distance_moved)
   
    
       if(distance_moved>=distance):
           print("end of forward movement")
       
           velocity_publisher.publish(Twist())
        
           odom_subscriber.unregister()
           rospy.sleep(0.2)
           velocity_publisher.publish(Twist())
           angle_moved=0
           odom_subscriber=rospy.Subscriber('/elektron/mobile_base_controller/odom',Odometry, last_turn)
           if(end_turn<0):
              vel_msg=Twist(Vector3(0, 0, 0),Vector3(0,0,-velocity_theta))
              velocity_publisher.publish(Twist(Vector3(0, 0, 0),Vector3(0,0,-velocity_theta)))
           else:
              vel_msg=Twist(Vector3(0, 0, 0),Vector3(0,0,velocity_theta))
              velocity_publisher.publish(Twist(Vector3(0, 0, 0),Vector3(0,0,velocity_theta)))