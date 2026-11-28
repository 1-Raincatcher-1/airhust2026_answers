catkin_make 报错，说 geometry_msgs 没在 package.xml 里声明
    
    package.xml补geometry_msgs、std_msgs
roslaunch drone_bringup mission.launch 报 Cannot locate node of type [flight_node]

    `CMakeLists.txt` 里根本没有`flight_node` 的编译规则，只有 `example_listener`
    加上add_executable(flight_node src/flight_node.cpp)
    target_link_libraries(flight_node ${catkin_LIBRARIES})
又报找不到 drone_backend
    
    source install/setup.zsh   让 catkin 找得到 drone_backend
最后修改一下源代码里面的问题，实现起飞到1.5m然后在障碍内0.5m内降落

     rate(1.0) → rate(20.0) //1.0是1000ms，超时了                                                   
     订阅 /drone → /drone/sensor/obstacle_distance //不订阅收不到消息                              
     position.z = 0.0 → 1.5  //让飞机飞起来
     
     distance < 0.0 → < 0.5  //让飞机能停下来                                                  
     publish(fakepoint) → publish(setpoint) //能够发出有效的位置信息
     ros::Time() → ros::Time::now() //设置了时间才能让飞机不断更新数据

