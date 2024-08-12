## SLAM

- Created odom - baselink TF `ros2 run robot_localization ekf_node —ros-args —params-file src/f1tenth/f1tenth_description/config/ekf.yaml`
- Link lidar and baselink in TF tree `ros2 run tf2_ros static_transform_publisher 0 0 0 0 0 0 f1tenthbase_link f1tenthhokuyo_10lx_lidar_link`
- Launch SLAM stuff `ros2 launch slam_toolbox online_async_launch.py slam_params_file:=./src/f1tenth/f1tenth_description/config/slam_toolbox.yaml use_sim_time:=true`