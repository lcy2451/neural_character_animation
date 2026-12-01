# AnimGen
AnimGen 允许用户在 Unreal Engine 中使用机器学习创建角色控制器。本系列教程介绍了 AnimGen 的基础知识，包括：
- 如何使用自己的数据训练系统。
- 如何将 AnimGen 与 Game Animation Sample Project（游戏动画示例项目）结合。
- 如何将 AnimGen 与 MetaHuman Animator Markerless Motion Capture（无标记动作捕捉）结合。

AnimGen 是 Unreal Engine 5.8 的实验性插件，提供运行时（Runtime）和编辑器内置的训练工具，允许用户使用自己的动画数据训练神经网络，从而获得所需的动画风格。

与旨在混合和管理动画资源之间过渡的传统动画系统相比，在 AnimGen 中，角色动画是在运行时使用多个小型神经网络即时生成的。

与传统动画系统相比，这种方法具有诸多优势。
