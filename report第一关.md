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
