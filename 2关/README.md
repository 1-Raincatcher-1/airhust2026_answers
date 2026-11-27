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













            
