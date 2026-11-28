短练习1：

  1.当满足以下四个条件时，返回true：

    fabs(实际x - 目标x) < error_max
    fabs(实际y - 目标y) < error_max
    fabs(实际z - 目标z) < error_max
    fabs(当前yaw - 目标yaw) < 0.1
  2.
  
local_pos.pose.pose.position.x/y/z 在spinOnce()时候更新，由.h中1定义的函数local_pos_cb更新

  3.

会进到.cpp最后执行以下命令：  

    mavros_setpoint_pos_pub.publish(setpoint_raw);
    ros::spinOnce();
    rate.sleep();
然后进入下一轮循环，接着执行case 2，条件符合后才会进入case 3

短练习2：

首先要先在.h里面创建一个新的函数，比如mission_pos_cruise

    bool mission_vel_cruise(float x, float y, float z, float target_yaw, float error_max)

我会填写哪些（关键）字段：

    const float k_p   = 0.6f;   // 比例系数 [1/s]
    const float v_max = 0.5f;   // 合速度上限 [m/s]

怎样从位置算出速度

    // 误差：目标 - 当前
    float ex = (x + init_position_x_take_off) - local_pos.pose.pose.position.x;
    float ey = (y + init_position_y_take_off) - local_pos.pose.pose.position.y;
    float ez = (z + init_position_z_take_off) - local_pos.pose.pose.position.z;
怎样限速

    // 比例控制：
    float vx = k_p * ex;
    float vy = k_p * ey;
     // 按合速度限幅（保持方向），不要分别限 vx、vy
    float norm = sqrtf(vx * vx + vy * vy);
    if (norm > v_max)
    {
      vx = vx / norm * v_max;
      vy = vy / norm * v_max;
    }

    // 加 1+2+4 忽略位置；不加 8/16/32 使用速度；
    setpoint_raw.type_mask = 1 + 2 + 4 + 64 + 128 + 256 + 2048;
    setpoint_raw.coordinate_frame = 1;
    setpoint_raw.velocity.x = vx;
    setpoint_raw.velocity.y = vy;
    setpoint_raw.velocity.z = vz;
    setpoint_raw.yaw = target_yaw;

判断到没到：

    if (fabs(ex) < error_max && fabs(ey) < error_max && fabs(ez) < error_max &&
        fabs(yaw - target_yaw) < 0.1)
怎样停下来：

      //速度置0，返回true继续计算
     {
      setpoint_raw.velocity.x = 0.0f;
      setpoint_raw.velocity.y = 0.0f;
      setpoint_raw.velocity.z = 0.0f;
      return true;
    }
这些计算应该在case2中调用

如果速度只算一次，会怎样：

    飞机会冲过目标点后继续沿原方向飞，速度就会是常量，没有任何纠错能力。

正式任务：

选择了什么方法
      
    离散航点法。圆周上第 k 个点：θ_k = θ0 + s·2πk/N，坐标 x = r·cosθ、y = r·sinθ。
      
    理由：完成判断最可靠（数航点即可），每个点能停稳抗风扰，出问题能立刻定位卡在第几个点。
      （还有相对容易doge）


改了哪些位置

      `template.h` 加 `mission_circle_once()` 把"算点 + 判完成"封装成一个动作函数
      `circle.cpp` 的 `case 2`改为飞圆周起点 ， 绕圈前的定位 
      `circle.cpp` 的 `case 3`改为调用绕圈函数 
      `CMakeLists.txt` 加 `add_executable(circle ...)` 生成第二个可执行文件 
      `template.yaml` 加 5 个参数 ，现场可改，不用重编 

怎样确认数据就绪

     1. **飞控连接**：等待 `current_state.connected == true`，否则 MAVROS 没连上，一切白搭；
    2. **位置数据**：`local_pos_cb` 里用 `flag_init_position` + `z != 0` 判断"已离地"，

 怎样判断绕圈完成

    每到达一个航点 `circle_k++`；当 `circle_k >= circle_n` 时算一圈完成，
    `circle_laps_done++` 并把 `circle_k` 归零；再比较 `circle_laps_done >= circle_laps` 决定是否结束。

调试中遇到的一个问题

    Cannot locate node of type [circle]	
    "CMakeLists 加了 add_executable 但没重新 source devel，rosrun 找不到新编的可执行文件。"



    
            
