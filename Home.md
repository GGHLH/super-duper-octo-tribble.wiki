Welcome to the super-duper-octo-tribble wiki!

***

# 项目简介
关于强化学习pop运动控制部分

# 项目文件夹结构


```plaintext
.
├── assets                                        # 资源文件夹
│   ├── demo.jpeg                                 # 示例图像文件
│   ├── HIMLocomotion.pdf                         # HIMLocomotion文档
│   ├── hinf_demo.jpeg                            # HINF示例图像
│   ├── hinf_framework.jpeg                       # HINF框架图像
│   ├── hinf_method.jpeg                          # HINF方法图像
│   ├── icon.png                                  # 图标文件
│   ├── imc.jpeg                                  # IMC图像
│   ├── imc.pdf                                   # IMC文档
│   ├── overview.jpeg                             # 概述图像
│   ├── overview.pdf                              # 概述文档
│   ├── teaser.jpeg                               # 预告图像
│   └── teaser_modify_arxiv.pdf                   # 修改后的预告文档
├── legged_gym                          # legged_gym包
│   ├── legged_gym                                # 主包目录
│   │   ├── envs                                  # 环境配置文件夹
│   │   │   ├── a1                                # a1机器人配置
│   │   │   │   ├── a1_config.py                  # a1配置文件
│   │   │   │   └── __pycache__                   # Python缓存文件夹
│   │   │   ├── aliengo                           # aliengo机器人配置
│   │   │   │   ├── aliengo_config.py             # aliengo配置文件
│   │   │   │   └── __pycache__                   # Python缓存文件夹
│   │   │   ├── base                              # 基础环境配置
│   │   │   │   ├── base_config.py                # 基础配置文件
│   │   │   │   ├── base_task.py                  # 基础任务文件
│   │   │   │   ├── legged_robot_config.py        # 四足机器人配置文件
│   │   │   │   ├── legged_robot.py               # 四足机器人文件
│   │   │   │   └── __pycache__                   # Python缓存文件夹
│   │   │   ├── go1                               # go1机器人配置
│   │   │   │   ├── go1_config.py                 # go1配置文件
│   │   │   │   └── __pycache__                   # Python缓存文件夹
│   │   │   ├── gr1t2                             # gr1t2机器人配置
│   │   │   │   ├── gr1t2_config.py               # gr1t2配置文件
│   │   │   │   ├── gr1t2_simple_config.py        # gr1t2简单配置文件
│   │   │   │   └── __pycache__                   # Python缓存文件夹
│   │   │   ├── h1                                # h1机器人配置
│   │   │   │   ├── h1_config_himv2.py            # h1配置文件（HIM v2）
│   │   │   │   ├── h1_config.py                  # h1配置文件
│   │   │   │   └── __pycache__                   # Python缓存文件夹
│   │   │   ├── __init__.py                       # 初始化文件
│   │   │   └── __pycache__                       # Python缓存文件夹
│   │   ├── __init__.py                           # 初始化文件
│   │   ├── __pycache__                           # Python缓存文件夹
│   │   ├── scripts                               # 脚本文件夹
│   │   │   ├── play.py                           # 演示脚本
│   │   │   └── train.py                          # 训练脚本
│   │   ├── tests                                 # 测试文件夹
│   │   │   └── test_env.py                       # 环境测试文件
│   │   └── utils                                 # 工具文件夹
│   │       ├── helpers.py                        # 辅助函数文件
│   │       ├── __init__.py                       # 初始化文件
│   │       ├── logger.py                         # 日志记录文件
│   │       ├── math.py                           # 数学函数文件
│   │       ├── __pycache__                       # Python缓存文件夹
│   │       │   ├── helpers.cpython-37.pyc        # helpers.py缓存
│   │       │   ├── helpers.cpython-38.pyc        # helpers.py缓存
│   │       │   ├── __init__.cpython-37.pyc       # __init__.py缓存
│   │       │   ├── __init__.cpython-38.pyc       # __init__.py缓存
│   │       │   ├── logger.cpython-37.pyc         # logger.py缓存
│   │       │   ├── logger.cpython-38.pyc         # logger.py缓存
│   │       │   ├── math.cpython-37.pyc           # math.py缓存
│   │       │   ├── math.cpython-38.pyc           # math.py缓存
│   │       │   ├── task_registry.cpython-37.pyc  # task_registry.py缓存
│   │       │   ├── task_registry.cpython-38.pyc  # task_registry.py缓存
│   │       │   ├── terrain.cpython-37.pyc        # terrain.py缓存
│   │       │   └── terrain.cpython-38.pyc        # terrain.py缓存
│   │       ├── task_registry.py                  # task注册文件
│   │       └── terrain.py                        # 地形生成文件
│   ├── legged_gym.egg-info                       # egg信息文件夹
│   │   ├── dependency_links.txt                  # 依赖链接文件
│   │   ├── PKG-INFO                              # 包信息文件
│   │   ├── requires.txt                          # 依赖文件
│   │   ├── SOURCES.txt                           # 源文件列表
│   │   └── top_level.txt                         # 顶级目录列表
│   ├── LICENSE                                   # 许可证文件
│   ├── licenses                                  # 许可证文件夹
│   │   ├── assets                                # 资源许可证文件夹
│   │   │   ├── a1_license.txt                    # a1许可证文件
│   │   │   ├── ANYmal_b_license.txt              # ANYmal_b许可证文件
│   │   │   ├── ANYmal_c_license.txt              # ANYmal_c许可证文件
│   │   │   └── cassie_license.txt                # cassie许可证文件
│   │   └── dependencies                          # 依赖项许可证文件夹
│   │       └── matplotlib_license.txt            # matplotlib许可证文件
│   ├── logs                                      # 日志文件夹
│   │   └── gr1t2                                 # gr1t2机器人日志
│   │       ├── Aug01_16-41-15_HIM                # 日志文件夹
│   │       │   ├── events.out                    # 事件日志文件
│   │       │   ├── git                           # git信息
│   │       │   ├── model_1600.pt                 # 训练模型文件
│   ├── README.md                                 # 包说明文件
│   ├── resources                                 # 资源文件夹
│   │   └── robots                                # 机器人资源
│   │       ├── a1                                # a1机器人
│   │       │   ├── a1_license.txt                # a1许可证文件
│   │       │   ├── meshes                        # 网格文件
│   │       │   └── urdf                          # 机器人描述文件
│   │       ├── aliengo                           # aliengo机器人
│   │       │   ├── meshes                        # 网格文件
│   │       │   └── urdf                          # 机器人描述文件
│   │       ├── anymal_b                          # anymal_b机器人
│   │       │   ├── ANYmal_b_license.txt          # ANYmal_b许可证文件
│   │       │   ├── meshes                        # 网格文件
│   │       │   └── urdf                          # 机器人描述文件
│   │       ├── anymal_c                          # anymal_c机器人
│   │       │   ├── ANYmal_c_license.txt          # ANYmal_c许可证文件
│   │       │   ├── meshes                        # 网格文件
│   │       │   └── urdf                          # 机器人描述文件
│   │       ├── cassie                            # cassie机器人
│   │       │   ├── cassie_license.txt            # cassie许可证文件
│   │       │   ├── meshes                        # 网格文件
│   │       │   └── urdf                          # 机器人描述文件
│   │       ├── go1                               # go1机器人
│   │       │   ├── meshes                        # 网格文件
│   │       │   ├── urdf                          # 机器人描述文件
│   │       │   └── xml                           # 机器人描述文件
│   │       ├── gr1t2                             # gr1t2机器人
│   │       │   ├── meshes                        # 网格文件
│   │       │   └── urdf                          # 机器人描述文件
│   │       ├── gr1t2.zip                         # gr1t2压缩文件
│   │       └── h1                                # h1机器人
│   │           ├── meshes                        # 网格文件
│   │           └── urdf                          # 机器人描述文件
│   └── setup.py                                  # 安装脚本
├── LICENSE                                       # 主许可证文件
├── projects                                      # 项目文件夹
│   ├── himloco                                   # himloco项目
│   │   └── README.md                             # 项目说明文件
│   └── h_infinity                                # h_infinity项目
│       └── README.md                             # 项目说明文件
├── README.md                                     # 主读取我文件
├── requirements.txt                              # 依赖文件
└── rsl_rl                              # rsl_rl包
├── LICENSE                                       # 许可证文件
├── licenses                                      # 许可证文件夹
│   └── dependencies                              # 依赖项许可证文件夹
│       ├── numpy_license.txt                     # numpy许可证文件
│       └── torch_license.txt                     # torch许可证文件
├── README.md                                     # rsl_rl包说明
├── rsl_rl                                        # rsl_rl包主目录
│   ├── algorithms                                # 算法文件夹
│   │   ├── him_ppo.py                            # him_ppo算法文件
│   │   ├── init.py                               # 初始化文件
│   │   ├── ppo.py                                # ppo算法文件
│   │   └── pycache                               # Python缓存文件夹
│   │       ├── him_ppo.cpython-37.pyc            # him_ppo.py缓存
│   │       ├── init.cpython-37.pyc               # init.py缓存
│   │       └── ppo.cpython-37.pyc                # ppo.py缓存
│   ├── env                                       # 环境文件夹
│   │   ├── init.py                               # 初始化文件
│   │   ├── pycache                               # Python缓存文件夹
│   │   │   ├── init.cpython-37.pyc               # init.py缓存
│   │   │   └── vec_env.cpython-37.pyc            # vec_env.py缓存
│   │   └── vec_env.py                            # 向量环境文件
│   ├── init.py                                   # 初始化文件
│   ├── modules                                   # 模块文件夹
│   │   ├── actor_critic.py                       # actor_critic模块文件
│   │   ├── actor_critic_recurrent.py             # actor_critic_recurrent模块文件
│   │   ├── him_actor_critic.py                   # him_actor_critic模块文件
│   │   ├── him_estimator.py                      # him_estimator模块文件
│   │   ├── init.py                               # 初始化文件
│   │   └── pycache                               # Python缓存文件夹
│   │       ├── actor_critic.cpython-37.pyc       # actor_critic.py缓存
│   │       ├── actor_critic_recurrent.cpython-37.pyc  # actor_critic_recurrent.py缓存
│   │       ├── him_actor_critic.cpython-37.pyc        # him_actor_critic.py缓存
│   │       ├── him_estimator.cpython-37.pyc      # him_estimator.py缓存
│   │       └── init.cpython-37.pyc               # init.py缓存
│   ├── pycache                                   # Python缓存文件夹
│   │   └── init.cpython-37.pyc                   # init.py缓存
│   ├── runners                                   # 运行器文件夹
│   │   ├── him_on_policy_runner.py               # him_on_policy_runner文件
│   │   ├── init.py                               # 初始化文件
│   │   ├── on_policy_runner.py                   # on_policy_runner文件
│   │   └── pycache                               # Python缓存文件夹
│   │       ├── him_on_policy_runner.cpython-37.pyc   # him_on_policy_runner.py缓存
│   │       ├── init.cpython-37.pyc               # init.py缓存
│   │       └── on_policy_runner.cpython-37.pyc   # on_policy_runner.py缓存
│   ├── storage                                   # 存储文件夹
│   │   ├── him_rollout_storage.py                # him_rollout_storage文件
│   │   ├── init.py                               # 初始化文件
│   │   ├── pycache                               # Python缓存文件夹
│   │   │   ├── him_rollout_storage.cpython-37.pyc    # him_rollout_storage.py缓存
│   │   │   ├── init.cpython-37.pyc               # init.py缓存
│   │   │   └── rollout_storage.cpython-37.pyc    # rollout_storage.py缓存
│   │   └── rollout_storage.py                    # rollout_storage文件
│   └── utils                                     # 工具文件夹
│       ├── init.py                               # 初始化文件
│       ├── pycache                               # Python缓存文件夹
│       │   ├── init.cpython-37.pyc               # init.py缓存
│       │   └── utils.cpython-37.pyc              # utils.py缓存
│       └── utils.py                              # 工具文件
├── rsl_rl.egg-info                               # egg信息文件夹
│   ├── dependency_links.txt                      # 依赖链接文件
│   ├── PKG-INFO                                  # 包信息文件
│   ├── requires.txt                              # 依赖文件
│   ├── SOURCES.txt                               # 源文件列表
│   └── top_level.txt                             # 顶级目录列表
└── setup.py                                      # 安装脚本
```