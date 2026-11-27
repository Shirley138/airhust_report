第一关学习记录：ROS 基础通信与起飞避障

## 一、阶段一：编译问题的排查过程

### 问题 1：catkin_package 'geometry_msgs' ‘std_msgs’未声明（环境/依赖问题）
- 现象：catkin_make 报 `geometry_msgs has been find_package()-ed but is not listed as a build dependency in the package.xml`
- 原因：CMakeLists.txt 里用了 geometry_msgs和std_msgs但 package.xml 没登记这个依赖
- 修改：通过cd，ls，cat，nano命令【package.xml 里补了
  <build_depend>geometry_msgs</build_depend>
  <build_depend>std_msgs</build_depend>

  <exec_depend>geometry_msgs</exec_depend>
  <exec_depend>std_msgs</exec_depend>依赖声明
】
- 我的理解：【package.xml里有包的描述（名称，版本，作者）和依赖声明（依赖了哪些其他功能包（代码包和消息包），代码包里包含了可执行程序和源码，消息包里有消息定义，消息类型写法[包名/消息名]】

### 问题 2：找不到 drone_backend/DroneState.h（依赖问题）
- 现象：【代码需要的后端头文件找不到】
- 原因：CMakeLists 没有 find_package(drone_backend)，头文件搜索路径里没有它
- 修改：【1.source install/setup.zsh把install/里所有包的路径，头文件位置，cmake配置文件注册到当前终端环境里2.两处加drone_backend3.编译】
- 我的理解：【1.后端是预编译好的包，要先 source install/setup.zsh 才能被识别2.-  find_package(catkin REQUIRED COMPONENTS ... drone_backend) 
这是“我要用这个包，请把它提供给我的路径加到搜索列表里，-  catkin_package(CATKIN_DEPENDS ... drone_backend) 
这是“我这个包对外声明：我会依赖这些包”3.每次修改完之后必须重新catkin_make不然跑的就还是旧的版本】

### 问题 3：roslaunch 找不到 flight_node
- 现象：launch 里 type="flight_node"，但 CMakeLists 里只注册了 example_listener
- 修改：【加了add_executable(flight_node src/flight_node.cpp)生成哪个程序，源代码是谁
target_link_libraries(flight_node ${catkin_LIBRARIES})链接库
】
- 我的理解：【可执行程序必须在 CMakeLists 里 add_executable 才算存在】

## 二、阶段二：6 处代码修改

1. 循环频率：rate(1.0) → rate(10.0)原因：【心跳 500ms就是一秒至少发两次消息，不然就会判失联】
2. 订阅话题："/drone" → 原因：【和3.1给出的话题不一致】
3. 起飞高度：z = 0.0 → z=1.5。原因：【讲义 2A 要求 1.5m】
4. 降落条件：distance < 0.0 → <0.5原因：【讲义 2B 要求 0.5m】
5. 时间戳：ros::Time() → ros::Time::now()原因：【时间 0 被判非法】
6. 发布对象：publish(fakepoint) → setpoint原因：【发的是空对象】
1.rate 那里：500ms 心跳，频率至少填多少？ 500ms = 0.5s，最低频率 2Hz；写 10Hz 是稳妥的，指令发送更平滑。
2.障碍物这里我也要 sub 订阅吗？ 必须订阅。不订阅，拿不到传感器距离，避障逻辑根本没法触发。
3.z=1.5 让无人机飞起来 给无人机目标高度 1.5m，无人机自动起飞到这个高度悬停。
4.if (distance<0.5) 为什么会停不下来？ 你现在逻辑：距离近了 z=0，想降落。 坑：一旦降落、距离变大，下一轮循环又会把 z 强制变回 1.5，无人机又起飞！反复横跳。 👉 改进思路：可以加一个标志变量，触发降落之后就不再起飞。
5.stamp 填什么？ ros::Time::now()，当前 ROS 时间戳，后端校验指令时效性。
6.publish 到底在发什么？ 发一个PoseStamped消息：包含坐标系、时间戳、目标坐标 (x,y,z)，就是给无人机的目标位置指令。

## 三、实际运行过程
- 终端 1（后端）执行的命令：./run.sim.sh先开启后端
- 终端 2（我的节点）执行的命令：roslaunch drone_bringup mission.launch

- 最终现象：✅ 指令链路已建立
[INFO] [1795332210.077825349]: [状态] 高度=0.17 距离=2.00 链路=正常
[INFO] [1795332211.077981256]: [状态] 高度=0.47 距离=2.00 链路=正常
[INFO] [1795332212.097837511]: [状态] 高度=0.77 距离=2.00 链路=正常
[INFO] [1795332213.098008098]: [状态] 高度=1.07 距离=2.00 链路=正常
[INFO] [1795332214.117689853]: [状态] 高度=1.38 距离=2.00 链路=正常
[INFO] [1795332214.517888160]: 🛫 已到达 1.50 m
[INFO] [1795332215.117860810]: [状态] 高度=1.50 距离=1.93 链路=正常
[INFO] [1795332216.137930691]: [状态] 高度=1.50 距离=1.76 链路=正常
[INFO] [1795332217.138125797]: [状态] 高度=1.50 距离=1.59 链路=正常
[INFO] [1795332218.157900089]: [状态] 高度=1.50 距离=1.42 链路=正常
[INFO] [1795332219.177707699]: [状态] 高度=1.50 距离=1.25 链路=正常
[INFO] [1795332220.177818244]: [状态] 高度=1.50 距离=1.08 链路=正常
[INFO] [1795332221.178187745]: [状态] 高度=1.50 距离=0.91 链路=正常
[INFO] [1795332222.197824322]: [状态] 高度=1.50 距离=0.74 链路=正常
[INFO] [1795332223.197986644]: [状态] 高度=1.50 距离=0.57 链路=正常
[INFO] [1795332223.685554414]: 🚧 障碍接近（0.47 m）
[INFO] [1795332223.819510305]: 🛬 收到降落指令，开始下降
[INFO] [1795332224.199486847]: [状态] 高度=1.31 距离=0.40 链路=正常
[INFO] [1795332225.217831595]: [状态] 高度=0.80 距离=0.33 链路=正常
[INFO] [1795332226.237709056]: [状态] 高度=0.29 距离=0.33 链路=正常
[INFO] [1795332226.817836059]: ✅ 成功降落（高度 0.00 m）



## 四、我学到的知识
- ROS 的通信机制：发布订阅和服务器客户端，话题通信不同步有缓冲区，服务通信同步，发布和订阅通过话题topic来传递消息，服务端和客户端由服务service来传递消息
话题通信
Publisher 启动，向 Master 注册
Subscriber 启动，向 Master 注册
Master 返回发布该话题的 Publisher 列表给 Subscriber。
Subscriber 联系 Publisher，请求建立连接。
Publisher 返回连接信息。
Subscriber 与 Publisher 建立连接，之后消息直接传输。
服务通信
Service Server 向 Master 注册服务名和 XMLRPC URI。
Client 向 Master 查询服务提供者。
Master 返回 Server 的 URI。
Client 通过 TCPROS 直接连接 Server，发送请求。
Server 处理并返回响应。

- 话题方向：【后端发状态给我，我发 setpoint 给后端】

- catkin 工作空间与包的关系：工作空间ws里有src代码空间，build编译空间，devel开发空间，install安装空间，工作空间下有多个功能包，包里包含配置文件，源码，和资源文件

-新了解内容：
-git工作时分为四个区域
工作区：你正在编辑的文件
暂存区：准备提交的改动
本地仓库：已经提交的历史记录
远程仓库：GitHub/GitLab 上的仓库
git clone https://github.com/user/repo.git my-project #远程克隆仓库到指定目录

-回调函数就相当于 “收到消息自动触发的函数”。

先配置用户名和邮箱
git status                 # 查看当前状态
git add .                  # 添加当前目录所有改动
git commit -m "说明"       # 提交

1.类::类名 ：A::B，B 是 A 里面定义的东西
2.对象.函数() ：调用这个对象自带功能
3.对象->成员：指针拿里面的数据（和 C 一样）
4.const &：只读引用，回调参数固定写法，记住格式就行
5.ConstPtr：ROS 消息只读指针，收到消息用它
6.<< 在 ROS 打印里：拼接输出内容，不是移位
example_listener
1. #include <ros/ros.h>：引入ROS核心库，里面包含节点初始化、订阅、发布、打印、时间等基础功能声明。
2. #include <drone_backend/DroneState.h>：引入后端自定义消息头文件，定义了/drone/state话题数据包的结构，包含armed、mode、altitude等字段。
3. 回调函数onState：被ROS自动触发，当/drone/state话题收到新消息时，ROS把消息传入msg，函数内部打印无人机状态。
4. ros::init：初始化ROS，向roscore注册节点名字example_listener。
5. ros::NodeHandle nh：节点句柄，是节点和ROS系统通信的接口，订阅、发布消息都依靠它。
6. nh.subscribe：订阅话题/drone/state，消息队列长度10；消息来不及处理时先入队，队列满了之后新来的消息丢弃；收到消息自动交给onState回调。
7. ros::spin()：持续监听订阅的话题，等待消息触发回调，阻塞运行，直到节点终止。
ros::spin () 
前面所有步骤，只是配置、登记，没有循环监听。 ros::spin() 的作用： ROS 在这里开启无限循环，不停检查订阅的话题有没有新消息。
有新消息 → 自动调用你之前登记好的 onState
没有消息 → 原地等待，不占用 CPU
直到你按 Ctrl+C，spin 才会退出，走到 return 0，程序结束
❗ 如果删掉 ros::spin () 会发生什么？ 代码一路跑完：init → 建 nh → 订阅 → 打印 ready → 直接 return 退出！ 程序一瞬间就结束了，根本没有机会收到任何消息，回调函数永远不会跑。
example_listener：只负责听消息，不需要主动循环发东西 → 用 ros::spin()
flight_node：一边主动循环发指令，一边顺带听消息 → while + spinOnce()
为什么必须写 frame_id： 后端收到目标点的时候，得知道：这个 x、y、z 坐标，是相对于谁来说的。
如果是 map：相对于整个世界的固定位置
还有别的，比如 body（机体坐标系，无人机自己的前方、右方）



## 六、常用命令
# 加载环境
source install/setup.zsh && source devel/setup.zsh(后端（别人装好的）install，自己的节点develop，两个都要有）

# 编译
catkin_make

# 启动后端 / 启动我的节点
./run_sim.sh
roslaunch drone_bringup mission.launch

ROS 第二关 基础控制流与启动 学习记录
1.从简单回调 → 状态机任务框架 第一关只是简单订阅话题、打印信息；第二关核心是状态机（switch-case），用来管理无人机多步骤任务。 不再是单纯顺序执行，而是循环读取无人机实时反馈，根据当前状态、位置、时间，自动切换任务阶段。
关键点：任务切换有两种判断方式
位置到达判断：飞到目标点，误差小于阈值，切换下一阶段
超时计时兜底：防止无人机卡住、丢反馈，时间到了直接推进任务（避免程序卡死）
1..h头文件 和 .cpp源文件的分工配合
template.h：放函数声明、全局变量、宏定义、工具函数（悬停、位置巡航、速度控制、降落等），对外暴露接口
template.cpp：主函数、节点初始化、订阅器 / 发布器、主循环 while、switch 状态机调度
写法习惯：声明放 h，实现放 cpp，代码结构清晰，方便复用工具函数
1.ROS 参数系统（yaml + rosparam /launch）
yaml：存放控制参数（误差阈值、高度、调试开关等），不用改代码就能调参数
rosparam load：终端手动加载 yaml 参数
<rosparam>标签（launch 文件）：自动加载配置；<node>标签：自动启动节点
$(find template)：自动找到 template 包路径，不用写绝对路径，移植性更好
优先用 launch 一键加载参数 + 启动节点，比手动敲两条命令更方便
1.两类回调函数（数据输入口）
local_pos_cb()：里程计回调，拿到无人机当前位置、姿态，记录起飞初始位置
state_cb()：飞控状态回调，拿到无人机是否解锁、飞行模式（OFFBOARD / 定点等）
回调本质：先登记函数，ROS 收到消息自动调用，主程序不会阻塞等待消息 主循环靠 spinOnce() 一次性处理排队消息，和第一关 spin() 持续阻塞不一样
1.OFFBOARD 模式 + 解锁的安全逻辑（PX4 硬性规则） ✅ 顺序：先切 OFFBOARD 模式 → 再解锁，不能反过来
增加 3s 冷却计时器：不能频繁重复发请求，防止误触、指令风暴
调试开关 if_debug： 
if_debug=1：自动切 OFFBOARD、自动解锁，仿真调试用
if_debug=0：遥控器手动切 OFFBOARD，真实飞行安全版本
1.两套位置工具函数的区别（重点）
mission_pos_cruise(x,y,z,yaw,err_max)：基于起飞初始位置的绝对偏移，适合连续规划全局航点 
setpoint_raw.position.x = x + init_position_x_take_off;
current_position_cruise()：以第一次调用时自身位置作为起点，相对位移；不会跟着机头旋转 XY 
1.hover () 悬停函数逻辑 第一次进入悬停时，记录当前位置、机头角度、开始时间；之后每一轮循环持续发送同一个位置目标，计时到了返回 true，任务继续往下走。
理解：悬停不是 “不动代码”，是循环持续下发相同位置指令
setpoint_raw 控制指令 + type_mask 掩码 下发给飞控的目标消息，掩码用来告诉飞控：这一轮我们控制什么（位置 / 速度 / 姿态），不需要控制的维度交给飞控自己维持。
二、本关要求回答的核心问题
1.程序是怎么接收无人机状态的？
答：【通过订阅话题】
1.程序怎么读取 yaml 配置？launch 文件里 rosparam 标签和 node 标签分别干什么？
答：【通过参数管理器。加载 yaml 里的参数，放到参数服务器，节点可以读取。声明要启动的 ROS 节点，指定节点包名、程序名。】
1.程序怎么发送控制目标给飞控？setpoint_raw 是什么？
1.答：【通过话题持续发布消息。setpoint_raw是 mavros 的位置 / 速度控制消息结构体，里面包含 type_mask 掩码、目标位置或者速度、偏航信息，用来告诉飞控下发的是位置还是速度指令。】
1.程序如何根据反馈推进任务？状态机 switch-case 的工作流程？
答：【判断条件，条件满足就进入下一步，逐步进行每个阶段，如果阶段卡住就持续执行这个阶段】
1.spinOnce 和 spin 的区别，回调函数的执行时机是什么？
答：【前者每次循环接受接受一次消息，这时消息通过话题进入回调函数执行，后者是卡住，不再进行后面的代码】
1.mission_pos_cruise 和 current_position_cruise 的区别，各自适合什么场景？
答：【想要无人机飞到的目标点和无人机现在的位置，相减做位置误差】
1.OFFBOARD + 解锁为什么要加计时器，为什么不能频繁发指令？
答：【PX4 要求进入 OFFBOARD 前，必须持续收到 setpoint 指令一段时间，飞控才允许解锁、切 OFFBOARD； 如果刚一发指令就立刻解锁，或者频繁反复切换指令，飞控判定信号不稳定，拒绝进入 OFFBOARD，容易直接拒解锁、掉机。】
1.任务切换除了判断 “到达目标”，还有超时分支，设计目的是什么？
答：【防止无人机卡在这个点不动了】
三、两个短练习任务
练习 1：位置控制理解（template 自带位置巡航）
需求：读懂位置巡航函数，理解初始位置偏移、误差阈值 err_max，理解到达判定逻辑
我的理解：【记录起飞初始位置，目标点是相对起飞原点的 ENU 坐标；err_max 是允许的位置误差，当当前位置和目标点距离小于 err_max，判定为到达目标】 遇到的坑：【忘记初始位置偏移，目标坐标写绝对坐标；err_max 设太小，无人机一直判定不到达、卡状态；坐标系混淆】
练习 2：速度控制练习
需求：使用速度控制，修改 type_mask，下发 vx/vy/vz 速度指令，增加限速，设置停止条件 核心知识点：
修改掩码，告诉飞控当前是速度控制模式
比例控制思想（简单理解：误差越大，给的速度越大）
三轴限速，防止无人机飞太快失控
我的理解：【type_mask 用来屏蔽不需要的控制量，只开启速度控制；用位置误差做比例计算速度；加上限速，避免速度过大；满足停止条件时速度置 0】 实现思路：【计算目标和当前位置的误差 → 比例算出期望速度 → 对 vx/vy/vz 做限幅 → 填入 setpoint_raw，设置对应 type_mask 发布；到达目标后速度清零】
四、我的操作过程记录
1.启动 PX4 SITL + Gazebo 仿真
cd ~/PX4-Autopilot
make px4_sitl gazebo
1.新开终端启动 MAVROS
roslaunch mavros px4.launch fcu_url:=udp://:14540@127.0.0.1:14557
1.新开终端，进入第二关 template 功能包，编译 + 加载环境
cd ~/airhust_tutorial2026_ws/2关/airhust_tutorial26_template
catkin_make
source devel/setup.zsh
1.加载 yaml 配置文件，启动任务节点
rosparam load src/template/config/template.yaml
rosrun template template
1.控制台输入 1，启动任务；输入其他内容 / 非法输入退出，节点终止快捷键：Ctrl+C
第三第四关学习记录
3.1 点云处理流程（cloud_cb）
原始 PointCloud2
  → pcl::fromROSMsg 转成可逐点读取
  → 逐点过滤：非法值 / 高度带 z_band / 距离 [min_obstacle_range, max_obstacle_range]
  → 转机体系方位角 bearing = atan2(dy,dx) - yaw  → 归一到 [0,360)
  → 落入 360 个 bin，每个 bin 只保留最近距离
  → cal_min_distance() 在 [range_min, range_max] 内找全局最近 bin
关键设计点：
1.降维：把三维点云压成 360 个方向的"最近距离"，一维数组，计算量极小，适合机载实时。
1.高度切片 z_band：只保留与机体同高的点，过滤地面和头顶，避免地面被当成墙。
1.哨兵值 NO_OBSTACLE = 100 m：该方向无点时填 100，后面比较大小天然安全，不用额外判空。
1.bin_valid：统计本帧有效方向数，调试用；全 0 说明相机没数据。
1.除法保护：distance_c > 0.01 才做方向归一化，否则 0/0 = NaN，NaN 会污染整个控制量。
1.单位统一：bin 下标就是"度"（1 bin = 1°），angle_c 是度；yaw 是弧度，代码里显式乘 180/π。
3.2 双层连续斥力公式
设 ρ = 最近障碍物距离，R_out 外圈，R_in 内圈：
        ⎧ 0                                              , ρ > R_out
F_c =   ⎨ p_R · (R_out-ρ)/(R_out-R_in) · (ρ-R_in)          , R_in < ρ ≤ R_out
        ⎩ p_r · (R_in-ρ) + p_R · (R_out-R_in)               , ρ ≤ R_in
为什么这样分段——两个衔接点都连续：
ρ = R_out：第一段给 0，第二段代入也等于 0 ✅
ρ = R_in：第二段代入得 0；第三段代入得 p_r·0 + p_R·(R_out-R_in) = 同一个值 ✅
所以斥力曲线是连续折线，飞过边界不会跳变、不会抖。
对比：若直接用经典 F = k(1/ρ - 1/R_out)/ρ²，ρ 趋近 0 时斥力发散 → 速度爆掉；这里内圈改成线性 p_r(R_in-ρ)，把发散掐掉。
3.3 速度合成链路
引力  vel_track = p_xy · (target - pos)        → 限幅 vel_track_max
斥力  vel_collision = -F_c · (dx,dy)/ρ         → 限幅 vel_collision_max（机体系）
      rotation_yaw(yaw, vel_collision, vel_collision_ENU)   机体系 → ENU
总速度 vel_sp_ENU = vel_track + vel_collision_ENU            → 限幅 vel_sp_max
三个限幅都是等比例缩放，只缩大小、不改方向，避免绕障方向被破坏。
rotation_yaw 用的是标准二维旋转：
out_x = in_x·cos(yaw) - in_y·sin(yaw)
out_y = in_x·sin(yaw) + in_y·cos(yaw)
3.4 人工势场的两大固有问题
问题一：局部最优（卡死）
现象：飞机停在某个位置，既不到目标，也不撞墙。
原因：引力与斥力矢量恰好抵消，合力 ≈ 0，但该点不是目标。 典型构造：障碍物位于目标与飞机连线上，且两侧对称/角度合适，斥力沿反方向刚好抵消引力。
解决思路（本关采用前两条）：
1.检测"合力很小但在障碍区且离目标还远"→ 施加一个侧向扰动，打破平衡；
1.扰动方向取垂直于引力方向（(-vy, vx) 的旋转），这样是"绕"，不是"顶"；
1.更彻底：叠加全局规划（A* / RRT）给一条参考路径，势场只做局部修正；
1.工程技巧：沿障碍物边界"沿墙走"，记录贴边方向，直到脱离。
问题二：目标不可达
现象：接近目标时被推开，绕着目标转圈，永远落不到点。
原因：引力随距离减小而变小，而目标旁边的障碍物斥力仍在，越近引力越弱、斥力占优。 （若用"斥力随目标距离放大"的经典变体，这个病更严重。）
解决思路（本关采用第一条）：
1.设 target_safe_r（如 0.4 m），离目标小于该距离时直接清零斥力，只留引力；
1.或把斥力乘以一个随目标距离衰减的因子；
1.或把目标点从障碍物斥力圈里挪出去；
1.或对"目标附近"单独一套弱斥力参数。
