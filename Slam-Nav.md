前提：1.完成了xacro文件的创建

## SLAM功能包的使用

gmapping 功能包：基于激光雷达
Rao-Blackwellized 粒子滤波算法
二维栅格地图
需要机器人提供里程计信息

OpenSlam开源算法
输出地图话题：nav_msgs/OccupancyGrid


![slam](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9naXRlZS5jb20vSVQtY3V0ZS9QaWNiZWQvcmF3L21hc3Rlci9pbWcvaW1hZ2UtMjAyMDA1MTgwOTQxNTE5NjcucG5n?x-oss-process=image/format,png)

保存RVIZ地图：`rosrun map_server map_saver -f example_gmapping `

加载地图:在map文件夹下打开终端：`rosrun map_server map_server example_gmapping .yaml`