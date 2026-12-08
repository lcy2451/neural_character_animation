# AnimGen
https://dev.epicgames.com/community/learning/tutorials/eGME/unreal-engine-animgen

https://www.youtube.com/watch?v=cbrVDjGSjaU

AnimGen 允许用户在 Unreal Engine 中使用机器学习创建角色控制器

AnimGen 是 Unreal Engine 5.8 的实验性插件，提供运行时（Runtime）和编辑器内置的训练工具，允许用户使用自己的动画数据训练神经网络，从而获得所需的动画风格。

与旨在混合和管理动画资源之间过渡的传统动画系统相比，在 AnimGen 中，角色动画是在运行时使用多个小型神经网络即时生成的。

### 与传统动画系统相比，这种方法具有诸多优势。

- 可以使用相对简单的配置生成逼真的动画。
- 你提供的动画数据不必经过仔细修改和处理，即使将该系统与动作捕捉系统的原始输出一起使用，或在运动模型设置发生变化时，也能获得良好的结果。
- 训练完成后，运行时不再需要原始动画数据，这意味着系统可以使用大量动画数据进行训练，而不会因此超出运行时的内存预算。
- 该系统能够自然且简单地支持 LOD（细节级别），可以通过降低动画质量来换取更好的运行时性能。

### 然而，这也带来了一些缺点：

- 重新训练可能需要数小时，因此迭代过程可能较为缓慢。
- 由于现有的动画资源不再被引用，因此需要格外注意，并且在元数据（如 AnimNotify）的管理方面存在一些限制。
- 由于现有的动画资源不再被引用，因此需要格外注意，并且在元数据（如 AnimNotify）的管理方面存在一些限制。
- 在控制角色的精确姿态和动画时，会牺牲一定程度的底层控制能力和调试能力。

# 从零开始使用 AnimGen
需要准备一个空的 虚幻5.8 项目， 加载插件
- AnimGen
- Mover

Mover 是一个虚幻引擎插件，支持模块化的 Actor 移动，并通过网络预测插件或 Chaos 的网络物理系统实现回滚网络。该插件使玩法开发者无需具备网络专业知识即可构建运动。

下面利用游戏动画示例项目提供的动画数据来训练 AnimGen 控制器。
> https://www.fab.com/listings/880e319a-a59e-4ed2-b268-b32dac7fa016

从这个示例项目中拷贝 UEFN 人体模型 我自己的项目。
拷贝 示例项目中 `Characters\UEFN_Mannequin` 下除了 `Animations` 的文件夹到 自己项目的 `Characters\UEFN_Mannequin`, 并且创建一个空的
`Animations`。

重新打开项目

我从 AnimGen 例子中找到两个动画来训练（教程）， 
- Civ_Loc_Walk_Neutral_Male_T2.FBX 
- Civ_Loc_WalkStrafe_Neutral_Male_T1.FBX 

第一个文件是一段很长的原始动作捕捉数据，记录了一个人在动作捕捉区域内以各种不同方式行走的动作。
包括转向、起步和停止等动作，尽可能覆盖角色可能采用的各种行走方式，以及不同角度的转向动作，以及其他诸如此类的动作。

非常重要的一点是， 这里的根关节已经设置了关键帧。如果没有为它设置关键帧，那么后续就无法自动对它进行动画处理。
如果没有为它设置关键帧，那么后续就无法自动对它进行动画处理。

因此，请确保它已经设置了关键帧，并确保场景帧率与动画数据的关键帧采样率一致。

将动画导入项目 `Characters\UEFN_Mannequin\Animations`, 并选择 `UEFN_Mannequin`骨骼

![导入动画.png](img/导入动画.png)

并在两个动画上启用强制根骼锁定和启用根骨骼运动， 让根骨骼跟随角色动， 而不是在原点

---

我们要创建一个叫做 `动画数据库(Animation Database)` 的东西

它可以用于查询、调试和自动批量处理动画数据，并且在 AnimGen 系统中被广泛使用。

我们可以把他命名为 `ADB_Locomotion`

可以拖拽动画资产到这个数组

![拖拽动画到AnimationDatabase](img/拖拽动画到AnimationDatabase.png)

我们还可以添加一个镜像数据表。这样就能让我们查看镜像版本。

这个模型已经有一个了。

![MirrorDataTable](img/MirrorDataTable.png)

然后在 动画数据库 资产左侧可以看到刚才拖入的动画和镜像出来的， 可以拖动它们查看效果

---

接下来，我们将进入下一步，也就是训练自编码器。

AnimGen 系统的工作原理是：使用一个神经网络，根据角色上一帧的姿势以及一些控制输入（例如希望角色遵循的运动轨迹），预测角色下一帧的姿势。

为了高效地实现这一点，它首先需要学习一种角色姿势的紧凑表示。

为了实现这一点，我们首先需要训练另一个小型神经网络，称为自编码器网络（Autoencoder Network）。

它将学习如何压缩我们的动画数据，从而使控制器的训练更加容易和高效。

为了训练这个自编码器网络，我们首先需要创建一个自编码器资产。

选择 AnimGen 中的 Auto Encoder（自编码器）。

我们可以将其命名为 `AGAE_Locomotion`。

打开 自编码器时， 会被要求补齐 Python 库

![自编码器要求安装依赖库.png](img/自编码器要求安装依赖库.png)

如果安装失败, 我安装时提示这个， 如果你没有提示安装失败可以跳过这个。
```commandline
LogPython: ERROR: Could not find a version that satisfies the requirement boto3==1.40.11 (from versions: none)
LogPython: ERROR: No matching distribution found for boto3==1.40.11
LogPython: Error: [Failure] Installing Python Dependencies...
```
这样可以考虑到外面手动安装 python 依赖

其中 `pytorch`, `Torchaudio`, `torchvision` 都需要用轮子安装特定版本

官方安装时写的cuda版本是 CUDA 12.4， 我并没有试过更高的cuda版本， 也许你可以试试

你可以在下面的网址找到 CUDA 12.4 的轮子
> https://download.pytorch.org/whl/cu124

我们需要下载以下三个轮子并安装
> https://download-r2.pytorch.org/whl/cu124/torch-2.5.1%2Bcu124-cp311-cp311-win_amd64.whl#sha256=6c8a7003ef1327479ede284b6e5ab3527d3900c2b2d401af15bcc50f2245a59f
> 
> https://download-r2.pytorch.org/whl/cu124/torchaudio-2.5.1%2Bcu124-cp311-cp311-win_amd64.whl#sha256=b3d75f4e6efc5412fe78c7f2787ee4f39cea1317652e1a47785879cde109f5c4
> 
> https://download-r2.pytorch.org/whl/cu124/torchvision-0.20.1%2Bcu124-cp311-cp311-win_amd64.whl#sha256=15796b453a99ed0f0cbc249d129685ddc88157310135fb3addaf738a15db5306

在 Windows 的 CMD 中执行以下命令，注意不是 Unreal Editor 内的控制台。执行前，请将命令中的「项目路径」替换为实际的项目存放路径，
并确保 CMD 当前目录为 Wheel 安装包所在的目录。
```commandline
"项目路径\AnimGenTrain\Intermediate\PipInstall\Scripts\python.exe" -m pip install --no-deps "torch-2.5.1+cu124-cp311-cp311-win_amd64.whl"

"项目路径\AnimGenTrain\Intermediate\PipInstall\Scripts\python.exe" -m pip install --no-deps "torchaudio-2.5.1+cu124-cp311-cp311-win_amd64.whl"

"项目路径\AnimGenTrain\Intermediate\PipInstall\Scripts\python.exe" -m pip install --no-deps "torchvision-0.20.1+cu124-cp311-cp311-win_amd64.whl"

"项目路径\AnimGenTrain\Intermediate\PipInstall\Scripts\python.exe" -m pip install --disable-pip-version-check --only-binary=:all: --require-hashes  -r "项目路径/AnimGenTrain/Intermediate/PipInstall/merged_requirements.txt" -i https://pypi.tuna.tsinghua.edu.cn/simple
```

---

那么，我们打开这个自编码器资产。在这里，我们需要选择一个用于训练的动画数据库。因此，我们可以直接选择之前创建的动画数据库。

这里提供了各种设置，用于控制具体的训练方式。

首先，我们需要排除一些骨骼。

对于这些 IK 骨骼，没有必要通过神经网络进行预测，因为我们可以在后续通过程序化的方式设置它们。

因此，对于额外的骨骼或辅助骨骼，我们通常希望将它们排除在训练之外。

我们可以将这些骨骼添加到 Excluded Bones（排除骨骼） 列表中。

![排除骨骼](img/排除骨骼.png)

还有一些比较重要的设置值得我们关注。

首先，展开 Advanced（高级设置），我们可以看到 Base Weight Multiplier（基础权重乘数）。

![基础权重乘数](img/基础权重乘数.png)

基本上，当我们学习如何压缩角色姿势时，会为骨骼链根部的关节赋予更高的权重。

这是因为，如果这些关节存在误差，误差就会沿着骨骼链向下传播，导致整个姿势看起来不自然。

但有时这种权重分配会过于偏重根部关节，导致脚趾等末端关节的预测不够准确。

如果出现这种情况，就需要增大 Base Weight Multiplier（基础权重乘数） 的值。

例如，可以将其增加到 10，这样脚趾等关节的预测就应该更加准确。

第二个重要的属性是 Encoding Size（编码维度）。

![编码维度](img/编码维度.png)

这个参数主要用于控制我们希望对数据进行多大程度的压缩。

如果你发现重建后的姿势，也就是网络的输出，丢失了一些细节，例如脚趾的弯曲动作，

那么你可能需要增大这个数值，例如设置为 200。

但由于我们的动作捕捉数据量很少，只有 10 分钟，因此使用默认设置即可。

因此，接下来我们只需要点击 Train（训练） 按钮即可。

我们可以看到迭代次数正在不断增加，这里显示的是训练进度条。

![训练进度条](img/训练进度条.png)

实际上，我们在视口中看到的是重建后的姿势。

我们先对姿势进行压缩，然后进行解压缩，并观察重建后的姿势与原始姿势的匹配程度。

可以看到，深蓝色（原始姿势）与浅蓝色（重建姿势）之间存在一些差异。

如果网络训练得足够好，我们应该看到两个姿势几乎完美重合，这意味着自编码器已经取得了良好的重建效果。

如果发现网络无法准确重建姿势，可能需要增大 Encoding Size（编码维度），或者尝试调整 Base Weight Multiplier（基础权重乘数）。

这个训练过程通常不会太久，大约需要 30～45 分钟。

![在视口中检查重建后的姿势](img/在视口中检查重建后的姿势.png)

如果深蓝色（原始姿势）与浅蓝色（重建姿势）重建后的姿势能够重合， 那么这意味着自编码器（Autoencoder）已经得到了充分的训练，我们可以进入下一阶段了。

好的，在完成自编码器（Autoencoder）的训练后，下一阶段就是训练控制器（Controller）本身。

如果你需要可以看一下文档
> https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/AnimGen/UAnimGenAutoEncoderTrainingSetti-?application_version=5.8

----

训练控制器（Controller）这个网络将上一帧的姿势和输入控制信息（即运动轨迹）作为输入，并输出下一帧的姿势。

我们以类似的方式创建控制器，选择 Animation → AnimGen → Controller。命名为 AGC_Locomotion。

我们以类似的方式指定训练所需的数据。

![AnimController选择数据集](img/AnimController选择数据集.png)


然后，我们需要选择一种行为（Behavior）。


> https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/AnimGen/UAnimGenBehavior_Tagged?application_version=5.8
> 
> https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/AnimGen/UAnimGenBehavior_TrajectoryFollo-?application_version=5.8

我们需要一个用于角色移动的轨迹跟随控制器，因此选择 Tagged Behavior (标签行为)。

Tagged Behavior (标签行为) 允许用户通过提供标签来控制子行为（Sub-behavior）风格的行为。

第二个标签选择 Trajectory Follow Behavior（轨迹跟随行为）

TagRanges 参数的意思是标签及其对应的帧范围列表。

我们添加一个并命名为 `Aiming` ， `Frame Ranges` 帧范围函数 选择 `Anim Notify State Frame Ranges`, 他的作用是查找所有具有给定动画通知状态类的帧范围，
不需要手动填写起始帧和结束帧。

设置完成后点 `Refresh` 按钮


![选择TrajectoryFollowBehavior行为](img/选择TrajectoryFollowBehavior行为.png)

我们的训练数据中包含了动画片段开头和结尾的 T-Pose（T 型姿势）。

实际上，我们并不希望使用这些姿势进行训练。

当运动轨迹表示角色处于静止状态时，我们希望模型输出的是 Idle Pose（待机姿势），而不是 T-Pose。

我们采用的方法是创建一个动画通知状态（Anim Notify State）。然后告诉系统，仅使用被该动画通知状态标记的帧范围进行训练。

这里创建了一个继承自 AnimNotifyState 的蓝图类：
- BP_AnimNotifyState_Locomotion

![创建了一个继承自AnimNotifyState的资产](img/创建了一个继承自AnimNotifyState的资产.png)

现在，我们需要将这个动画通知状态（Anim Notify State）添加到动画中

我们可以通过以下方式添加它。

打开 `Civ_Loc_Walk_Neutral_Male_T2` 资产 然后

![添加BP_AnimNotifyState_Locomotion到动画序列](img/添加BP_AnimNotifyState_Locomotion到动画序列.png)

动画通知的范围是 T-pose 结束后到结束 T-pose 开始前
![动画通知范围](img/动画通知范围.png)

对另一个动画 `Civ_Loc_WalkStrafe_Neutral_Male_T1.FBX`

现在回到 Controller，我们可以通过 Frame Ranges（帧范围） 选项，指定动画数据库中哪些部分用于训练。

因此，我们可以选择 Anim Notify State Frame Ranges（动画通知状态帧范围）。

![将动画通知添加到Controller](img/将动画通知添加到Controller.png)

在视口中预览可以看到已经有效地切除 `T-Pose`

在开始训练之前，我们需要先了解一下这个控制器中的几个设置。

> https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/AnimGen/UAnimGenController?application_version=5.8
> 
> https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/AnimGen/UAnimGenControllerTrainingSettin-?application_version=5.8
> 
> 

其中一个重要的设置是随机姿势采样率（Random Pose Sample Rate）。

![RandomPoseSampleRate参数](img/RandomPoseSampleRate参数.png)

实际上，这个参数控制着控制器对上一帧姿势的依赖程度，也就是在上一帧姿势和输入控制之间如何进行权衡。

如果将这个值设置得很高，控制器就会更加倾向于响应输入控制。

如果将这个值设置得很低，比如降到 0，控制器就会更加依赖上一帧的姿势。

因此，在我们的示例中，可以将这个值设置得小一些，我们将其设置为 0.01。

这意味着控制器仍然会考虑输入控制，同时保持较好的动画质量。

另一个需要关注的参数是训练和蒸馏的迭代次数。

这些参数目前设置得相对较高，但可以适当降低它们的数值。

![降低训练和蒸馏的数值](img/降低训练和蒸馏的数值.png)

- **Number Of Training Iterations（训练迭代次数）**
- **Number Of Distillation Iterations（蒸馏迭代次数）**
- ** Batch Size（批大小） **

可以看到，整个训练过程分为两个阶段：训练（Training）和蒸馏（Distillation），因此这里有两个进度条。

现在我们开始训练。

第一阶段的训练通常相对较快，按照目前的参数设置，大约需要一个小时。

第二阶段是蒸馏，所需的时间更长。按照当前的迭代次数，大约需要 5 个小时。

等待结束后

来设置一下角色的 `Pawn` 

我们在 `Content` 新建一个名为 Blueprints（蓝图） 的文件夹。

在这个文件夹中，创建一个以 Pawn 为父类的蓝图类，并将其命名为 BP_AnimGen。

![Pawn父类.png](img/Pawn父类.png)

接下来，首先添加一个 Capsule Collision（胶囊体碰撞组件）。

然后我会调整这些参数，让它们更符合角色的体型。

![胶囊体参数](img/胶囊体参数.png)

接下来，我要添加一个 Skeletal Mesh Component（骨骼网格体组件）。

然后将它设置为我们的 UE4 Mannequin（UE4 人体模型）。

接着将它向下平移，使其位于胶囊体内部。

我们还需要添加一个 Mover Component（Mover 组件）。

它的作用有点类似于 Character Movement Component（角色移动组件）。

它实际上决定了角色如何移动，以及角色的加速度和不同移动速度。

所以，我们需要添加一些移动模式（Movement Modes）。

我会添加一个名为 Walking（行走） 的移动模式。

然后我们使用 Smooth Walking（平滑行走） 模式。

我打算稍微调整一下默认设置，让角色的移动更加真实一些，不那么灵敏，动作响应也不要那么快。

因为我们只是以一种比较放松的方式四处行走。

![行走设置微调.png](img/行走设置微调.png)

我认为总体来说，这样会让角色的移动方式更加真实。

所以，我还需要设置起始移动模式（Starting Movement Mode）。 我们把它设置为行走（Walking）。

![移动模式起始.png](img/移动模式起始.png)

接下来，为了让角色能够向 Mover 组件提供输入数据，我们需要实现一个接口（Interface）。

进入类设置（Class Settings），找到已实现的接口（Implemented Interfaces），然后添加 Mover 输入生成器接口（Mover Input Producer Interface）。


![添加接口.png](img/添加接口.png)

这样就生成了一个产生输入（Produce Input）函数。


![ProduceInput函数.png](img/ProduceInput函数.png)

所以，我们将在这里指定期望速度（Desired Velocity）和面朝方向（Facing Direction）。

大概是这样连吧
![ProduceInput函数节点](img/ProduceInput函数节点.png)

好，这样移动输入生成（Input Production）应该就能正常工作了。

那么，现在我们来创建一个简单的测试关卡（Test Level）。

然后，我们把 Pawn（受控实体）放进这个测试关卡中。

![创建测试关卡.png](img/创建测试关卡.png)

然后我们需要创建一个新的游戏模式（Game Mode），命名为 GM_Locomotion。
![创建GameMode.png](img/创建GameMode.png)

现在，我们可以在关卡（Level）的设置中选择这个游戏模式。

然后，将默认 Pawn（Default Pawn）设置为我们刚刚创建的 Pawn。

这样，游戏运行时就会生成我们新创建的 Pawn（受控实体）。

![关卡GameMode设置.png](img/关卡GameMode设置.png)


嗯，关于摄像机（Camera），我打算在场景（Scene）中添加一个新的摄像机。

摆放他的位置让他可以看到角色

![添加相机Actor.png](img/添加相机Actor.png)

在这里，我们希望由我们的角色来控制它（Possessed）。

所以，我现在要将它设置为玩家 0 自动激活（Auto Activate for Player 0）。

![相机Actor细节选择Player0.png](img/相机Actor细节选择Player0.png)

我们可以点击运行（Play），然后使用游戏手柄（Gamepad）控制角色移动。

这样我们就可以控制角色四处移动了。

如果按住左肩键（Left Shoulder），还可以让角色进行侧向移动（Strafe）。

最后一个阶段基本上就是设置动画蓝图（Animation Blueprint）。

那么，为我们的角色创建动画蓝图（Animation Blueprint），

我们回到蓝图（Blueprints）文件夹，在 Animation 分类下右键点击动画蓝图（Animation Blueprint），然后选择我们的骨架（Skeleton）。

我们将它命名为 ABP_Locomotion。

![创建动画蓝图.png](img/创建动画蓝图.png)

对于动画图表（Animation Graph），AnimGen 只需要一个非常简单的配置。 我们至少需要两个节点（Nodes）。首先，我们需要一个偏移根骨骼节点（Offset Root Bone）。

其次，我们需要一个 AnimGen 控制器节点（AnimGen Controller）。

嗯，对于偏移根骨骼节点（Offset Root Bone），我会将这些选项设置为累积（Accumulate）。 这样我们就可以使用来自控制器（Controller）的根运动（Root Motion）， 从而获得更好的效果。

![偏移根骨骼节点设置1.png](img/偏移根骨骼节点设置1.png)

我还要给它添加一个标签（Tag）。 因为后面我们需要在事件图表（Event Graph）中引用它。 所以，我将这个标签命名为 CharacterOffsetRootBone。

![偏移根骨骼节点设置2.png](img/偏移根骨骼节点设置2.png)

这里的控制器，我们只需要选择之前创建的控制器资产

![AnimGenController.png](img/AnimGenController.png)

对于动画图表来说基本就是这样了
![动画图表.png](img/动画图表.png)

在事件图表（Event Graph）中，我们还需要进行一些设置。 首先，我们需要在初始化（Initialize）时进行一些操作。

我们需要创建一个名为 Mover 轨迹预测器（Mover Trajectory Predictor）的对象。 这样，我们就可以根据 Mover 组件（Mover Component）预测角色的运动轨迹（Trajectory）。

![创建MoverTrajectoryPredictor对象](img/创建MoverTrajectoryPredictor对象.png)

下图就是初始化时需要完成的全部设置。

![初始化动画事件.png](img/初始化动画事件.png)

Event BlueprintUpdateAnimation 事件也要改一下， 大概是这样

![最低的动画更新配置.png](img/最低的动画更新配置.png)

这基本上就完成了所需的最低配置。

现在，我们只需要回到 Pawn，选择骨骼网格体（Skeletal Mesh），然后在这里指定之前创建的动画蓝图（Animation Blueprint）。

接下来，回到我们的关卡（Level），点击运行（Play）。

现在，我们可以使用游戏手柄（Gamepad）控制角色移动了。

这里所有的动画都是由 AnimGen 系统生成的。

它利用 Mover 预测的运动轨迹（Trajectory），逐帧生成动画姿势（Pose）。

我们还可以进行侧移（Strafe）。

如果按住左扳机键（Left Trigger，LT / L2），就可以让角色侧向迈步，并前后移动。

希望这些内容能给你带来一些启发。