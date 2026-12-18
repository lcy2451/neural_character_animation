- https://www.youtube.com/watch?v=H7hLaNrOKco

- https://www.youtube.com/watch?v=OoIcLl-BvC8


https://www.youtube.com/watch?v=-GrOEHiu4iI

在本教程中，我将向你展示如何将 AnimGen 插件与 Gameplay Animation Sample Project（游戏动画示例项目）结合使用。

我们将使用该项目提供的部分数据训练一个非常基础的 AnimGen 控制器，然后将其与 Motion Matching（动作匹配）方案进行比较，观察两者的表现。

这里我打开了 Game Animation Sample Project（游戏动画示例项目），并打开 GameAnimationWidget 工具， 
这是Game Animation Sample Project（GASP）自带的动画调试与配置面板， 不是AnimGen插件的， 它主要用于实时切换角色、调整动画配置，
以及调试 Motion Matching 的运行效果。

这个工具的位置在 `/Game/Widgets`, 右键 `Run Editor Utility Widget`

![GameAnimationWidget位置.png](img/GameAnimationWidget位置.png)


![GameAnimationWidget界面.png](img/GameAnimationWidget界面.png)

接下来在 Game Animation Widget 面板中的 Pawn Override 区域，选择 SandboxCharacter_Mover 角色。

![在GameAnimationWidget界面选择SandboxCharacter_Mover角色.png](img/在GameAnimationWidget界面选择SandboxCharacter_Mover角色.png)

我们可以四处跑动、行走和侧向移动，这里的所有动画都是由 Motion Matching（动作匹配）生成的。

可以看到，我们获得了相当自然、流畅的效果。动画质量非常高，角色的动作也十分灵敏，响应迅速。

在本教程结束时，这里应该会出现另一个可供选择的角色，该角色将使用 AnimGen 系统来生成动画。

---

那么，让我们开始吧。

首先需要启用一些插件，这里我们启用 AnimGen 插件，然后重启编辑器。

接下来，我们首先需要创建一个 Animation Database（动画数据库）。

这是 AnimGen 插件自带的一个工具，可以对大量动画数据进行整理、检查、查询以及批处理操作。

创建在 `/Game/Characters/UEFN_Mannequin/Animations` 下， 叫做 `ADB_GASP`

接下来，让我们向`ADB_GASP`中添加一些动画数据。

我们需要添加所有的待机（Idle）、行走（Walk）和跑步（Run）动画。

进入 Idle 目录，我们不需要添加蹲伏（Crouch）动画，只需要将普通的待机动画添加到数据库中。

![添加idle动画到动画数据库.png](img/添加idle动画到动画数据库.png)

如果想查看这些动画，可以拖动下方的时间轴进行预览，也可以同时选择多个动画进行预览。

接下来进入 Walk (行走) 和 Run（跑步）还有 sprints （冲刺）目录，除了 Blend Space（混合空间）之外，将其他所有动画添加到数据库中。

![添加walk动画到动画数据库.png](img/添加walk动画到动画数据库.png)

![添加Run动画到动画数据库.png](img/添加Run动画到动画数据库.png)

![添加sprints动画到动画数据库.png](img/添加sprints动画到动画数据库.png)

我们还可以在这里选择一个 Mirror Data Table（镜像数据表），这里选择与当前 Mannequin 角色对应的 MDT_UEFN_Mannequin。

![选择动画镜像.png](img/选择动画镜像.png)

现在我们可以浏览这些不同的动画，也可以查看它们的镜像版本。

Animation Database（动画数据库）的一个强大功能就是这里的查询系统（Query System）。

![这里是查询系统.png](img/这里是查询系统.png)

通过这个查询系统，我们可以执行各种查询操作，以检查数据库中的不同部分。

例如，假设我们只想查看名称中包含 Quad 的动画。

我们可以选择 Asset Name Contains Frame Ranges，然后输入 Quad。

现在，查询结果将只包含符合该条件的动画。

![AssetNameContainsFrameRanges.png](img/AssetNameContainsFrameRanges.png)

那么，AnimGen 系统实际上是如何工作的呢？

它将角色上一帧的姿势（Pose）以及一些用于控制动画生成的数据作为输入。

例如，角色的运动轨迹（Trajectory）。

然后生成角色下一帧的姿势，并在每一帧重复执行这个过程。

为了提高运行效率，我们需要对这些角色姿势（Pose）进行压缩表示。

我们通过一种叫作 Autoencoder（自编码器）的模型来实现这一点。

接下来，我们创建一个自编码器。

在 Content Browser 中右键，选择 `Animation → AnimGen → Auto-Encoder`，创建自编码器资产。

将其命名为 `AGAE_GASP`。

打开自编码器，现在我们可以选择用于训练的数据。

选择之前创建的动画数据库 `ADB_GASP` ，这个数据库实际上包含两组动画。

一组标记为 `Relaxed`（放松），另一组标记为 `Neutral`（中性），它们代表两种不同的角色运动风格。

在本次教程中，我们只使用 `Relaxed` 动画数据来训练系统。

为了实现这一点，在 Frame Ranges（帧范围） 中选择 Asset Name Contains Frame Ranges，然后输入 `Relaxed`。

点击 Refresh（刷新），更新训练数据。

现在训练数据中只包含 Relaxed 类型的动画。

![现在训练数据中只包含Relaxed类型的动画.png](img/现在训练数据中只包含Relaxed类型的动画.png)

这个角色还包含一些我们不需要的额外骨骼。 我们不需要使用这些骨骼来训练自编码器（Autoencoder），因此没有必要将它们包含在训练数据中。

接下来排除这些骨骼，主要是所有的 IK 骨骼。

![排除这些骨骼.png](img/排除这些骨骼.png)

除此之外，我们还可以让自编码器学习一些额外的属性，这些属性也将由神经网络输出。

我们希望网络能够输出接触标签（Contact Labels），用于表示脚部是否与地面接触。

---

我们可以通过这里的 Frame Attributes（帧属性）来实现这一点。

首先添加一个帧属性，并将其命名为 contact_l。

这里已经提供了用于生成接触曲线的预设，因此我们可以选择 Contact Curve Frame Attribute（接触曲线帧属性）。

选择 ball_l（左脚前掌关节），然后稍微调整一下这些参数。

将参数设置为：

| 参数  | 中文  |  数值 |
|---|---|---|
| Velocity Threshold  |  速度阈值 | 50  |
| Majority Vote Filter Width  |  多数投票滤波宽 | 3  |
|  Smoothing Amount |  平滑程度 |  2 |

这是因为这组动画数据中包含一些移动速度较快的动态动画，当角色快速奔跑时，默认参数有时会漏检脚部与地面的接触。

接下来添加另一个帧属性 contact_r，选择另一侧的脚部关节 ball_r，并使用相同的参数设置。

最终，自编码器将输出两个属性：contact_l 和 contact_r。

![帧属性1.png](img/帧属性1.png)

---

接下来还需要调整一个参数：Base Weight Multiplier（基础权重倍率）。

自编码器会考虑到靠近角色根部的关节的重要性。如果这些关节出现误差，就会影响后续整条关节链，导致动画效果变差。

但有时这种处理会过度补偿，导致一些末端关节丢失细节，例如脚趾关节。

因此，将 Base Weight Multiplier 设置为 10，使权重分布更加均匀，避免过度补偿。

接下来，我还会适当增大 Encoding Size（编码维度）。

这个参数主要决定了对角色姿势（Pose）的压缩程度。

由于这里的数据集比较大，因此我们适当增大编码维度，为姿势的编码提供更多空间，避免过度压缩。

设置为 200。

点击 Refresh（刷新），然后点击 Train（训练），开始训练自编码器。

![调整基础权重倍率和编码维度.png](img/调整基础权重倍率和编码维度.png)

训练大约需要 30 分钟。在训练期间，我们可以查看自编码器的输出属性，包括：

Bone Translations（骨骼位移）：这里只有 pelvis（骨盆）输出位移数据。

![BoneTranslations骨骼位移.png](img/BoneTranslations骨骼位移.png)

Bone Rotations（骨骼旋转）：各个骨骼的旋转数据。

![BoneRotations骨骼旋转.png](img/BoneRotations骨骼旋转.png)

Frame Attributes（帧属性）：之前设置的 Contact_L 和 Contact_R。

![FrameAttributes帧属性.png](img/FrameAttributes帧属性.png)

在预览动画时，可以看到深色和浅色两套骨骼。当两套骨骼几乎完全重合时，说明压缩效果很好，角色的原始姿势得到了较好的重建。

现在，自编码器已经训练完成，接下来需要训练控制器（Controller）。

在 Content Browser 中右键，选择 Animation → AnimGen → Controller，创建控制器资产，并将其命名为 AGC_GASP。

打开控制器，其配置过程与自编码器有些相似。

首先选择训练数据库（Training Database），然后选择之前训练好的自编码器（Autoencoder），最后选择行为（Behavior）。

> 在本次我们选择 Trajectory Following Behavior（轨迹跟随行为）。

如果需要实现其他更复杂的行为，也可以在这里进行配置。

点击 Refresh（刷新），从动画数据库中加载训练数据。

接下来还有一些其他参数需要配置。首先，可以看到当前的训练数据包含了所有 `Neutral`（中性） 动画，而我们只想使用 `Relaxed`（放松） 动画数据进行训练。

其次，训练数据中还包含了这些 Relaxed Idle Breaks（待机变化动画）。

---

首先，我们先筛选出 Relaxed 动画数据。如果需要使用多个条件进行筛选，可以在 Frame Ranges（帧范围） 中选择 Filter Frame Ranges（筛选帧范围）。

这样就可以使用多个筛选条件。首先添加一个用于筛选 Relaxed 动画数据的条件，选择 Asset Name Contains Frame Ranges，然后输入 Relaxed。

现在筛选完成，训练数据中只包含 Relaxed 动画。但是其中仍然包含这些 Idle Breaks（待机变化动画），这些动画可能会给系统的学习带来一些干扰。

AnimGen 系统有一个不太擅长的地方，就是直接回放预先制作好的动画（Canned Animations）。

这类 Idle Break（待机变化动画）对于系统来说比较难以学习，因为输入的运动轨迹（Trajectory）保持不变，但角色的动画姿势却发生了较大的变化。

因此，我们可以将这些动画过滤掉，只保留单一的 Idle Loop（待机循环动画）。 接下来添加另一个筛选条件，这次需要排除所有资产名称中包含 Idle Break 的动画。

选择 Not Frame Ranges（帧范围取反），然后选择 Asset Name Contains Frame Ranges，输入 Idle_Break。

这样就可以只保留资产名称中不包含 Idle Break 的动画。 现在已经过滤掉了所有 Idle Break 动画，只保留符合筛选条件的 Relaxed 动画数据。

![过滤项1.png](img/过滤项1.png)

接下来还有几个参数需要调整。可以看到，这些动画数据已经经过处理，具有良好的数据结构。所有的运动轨迹（Trajectory）和角色姿势（Pose）都经过了处理，使它们更加规整。

因此，角色在开始和停止运动时，都会尽可能保持相同或非常相似的姿势。这与直接使用原始动作捕捉数据（Raw Mocap Data），并从中自动提取运动轨迹的方式有所不同。

针对这种数据，我发现调整一些参数可以改善训练效果。首先，在使用这类动画数据时，通常需要适当增大神经网络的规模。

因此，我们需要增加 LOD0 的隐藏单元数量（Hidden Units）。LOD0 对应的是神经网络中质量最高的版本。

将其设置为 1280。

我还发现，当使用这种经过规整处理的动画数据时，并不太需要随机姿势采样（Random Pose Sampling）。

因此，将 Random Pose Sampling Rate（随机姿势采样率）设置为 0，这样可以提高生成动画的质量。

接下来适当增大 Pose Noise Scale（姿势噪声缩放系数），将其设置为 0.25。

这样有助于在不同的动画片段之间进行过渡。

保存这些设置，然后点击 Train（训练） 开始训练。

可以看到，整个训练过程分为两个阶段：训练（Training）和蒸馏（Distillation）。

训练阶段本身相对较快，可能只需要一个小时左右。但蒸馏阶段通常需要较长时间，在当前参数设置下，预计需要 8 个小时左右。

不过，在蒸馏过程中，我们就可以对控制器（Controller）进行测试，查看尚未完成全部训练时的动画生成效果。

----

训练结束后，我们可以去设置动画蓝图（Animation Blueprint）和角色蓝图（Character Blueprint）。

进入 Blueprints 目录创建动画蓝图。

选择 SK_UEFN_Mannequin 角色骨骼。

将其命名为 Anim_CharacterMover_ABP。

所以我们基本上会沿用现有的 Sandbox Character Mover 设置，但使用 AnimGen 来生成角色动画。

我们需要在动画图表（Anim Graph）设置几个节点。

首先，我们需要一个 **Offset Root Bone（根骨骼偏移）**节点。 这个节点可以让我们更好地控制根运动（Root Motion）的工作方式，从而获得更高质量的动画效果。

我们还将使用这个节点来获取根骨骼的变换（Root Transform）。 因此，我们需要为它设置一个标签（Tag）。

将其标签命名为 AnimGenOffsetRootBone。

![OffsetRootBone根骨骼偏移节点.png](img/OffsetRootBone根骨骼偏移节点.png)

---
接下来，我们需要一个 **Anim Controller（动画控制器）**节点。

这个节点才是真正通过神经网络生成动画的节点。

然后，我们可以在这里选择之前创建的控制器（Controller）。

如果你还记得，我们之前在控制器（Controller）中有一些自编码器（AutoEncoder）使用的接触标签（Contact Labels）。

因此，我们需要告诉系统如何将这些接触标签映射到系统中的曲线（Curves）或属性（Attributes）。

我们可以在这里添加一些曲线输出（Curve Outputs）。

我们需要填写自编码器中的属性名称 contact_l，并为输出曲线指定一个自定义名称。

然后对 contact_r 执行相同的操作。

这样，这些属性就可以从该节点输出，并在动画图表（Anim Graph）中继续传递。

现在控制器已经能够输出接触曲线（Contact Curves），我们还可以利用这些曲线实现脚部锁定（Foot Pinning）。

因此，我要添加一个 Control Rig 节点。

在这里选择 CR_Biped_FootPlacement（双足脚部放置），并启用其中一些引脚（Pins），使它们显示在节点上。

![选择CR_Biped_FootPlacement.png](img/选择CR_Biped_FootPlacement.png)

![ControlRig引脚.png](img/ControlRig引脚.png)

动画图表现在是这样的

![动画图标1.png](img/动画图标1.png)

这是事件图表

![事件图表1.png](img/事件图表1.png)

到这里，动画蓝图（Animation Blueprint）基本就设置完成了。

接下来，我们快速设置一下 Pawn。在这里右键选择 Blueprint Class（蓝图类），展开 All Classes（所有类），创建一个继承自 SandboxCharacter_Mover 的子类。

将其命名为 `Anim_Character_Mover`。

基本上，我们唯一需要修改的就是这里的动画蓝图（Animation Blueprint）。

![修改动画蓝图AnimationBlueprint.png](img/修改动画蓝图AnimationBlueprint.png)

如果我们想将新角色添加到 GameAnimationWidget 控件中，需要进入 Blueprints 目录，并打开 GM_Sandbox。

在这里可以看到 Pawn Classes（Pawn 类列表）。

然后，像这样将我们新创建的 Pawn 类添加到列表中。

![修改GameMode.png](img/修改GameMode.png)

重新运行 GameAnimationWidget， 现在，我们的新角色已经显示在 Widget（界面控件）中了。

![所以现在我们的角色已经出现在这个控件里了.png](img/所以现在我们的角色已经出现在这个控件里了.png)

现在，我们只需要在这里选择我们的角色，然后点击 Play（运行）。

现在，我们就得到了一个可操控的角色，其动画控制器（Anim Controller）是基于 GASP 的动画数据训练得到的。

首先，我们可能会注意到，这个角色没有脚步声。

因此，我们实际上并没有播放任何动画序列资产（Animation Sequence），这意味着我们无法获得这些动画资产原本会触发的动画通知（Anim Notify）。

另外，我们可能还会注意到，不同步态（Gaits）之间的过渡有时不够自然。

在这个演示中，没有蹲伏（Crouching）动作。

按下 B 键后，摄像机会向下移动，但由于我们没有使用任何蹲伏动画数据进行训练，因此角色不会执行蹲伏动作。

还有一个问题，当角色侧向移动（Strafe）时，没有程序化注视（Procedural Look-at）。

因此，角色实际上不会朝向摄像机所指的方向看。

最后一个问题是待机动画（Idle Animations）。

在上面的动画蓝图中，当角色的移动速度为零时，我们只是将动画混合过渡到一个循环待机动画（Idle Loop）。

因此，我们也会对此进行一些改进，尝试获得更加自然的待机动画效果。

首先，我们要将所有蹲伏（Crouching）动画数据添加到数据库中。 在这里打开动画数据库（Animation Database）。
然后清空查询条件（Query），这样就不会过滤掉任何动画数据。 点刷新按钮

在列表开头有两个动画：
- M_Neutral_Idle_turn_left
- M_Neutral_Idle_turn_right

它们都是原地转身（Turn in Place）动画，但没有正确的根运动（Root Motion）。

因此，我们首先将这两个动画从动画数据库中移除。

![删除两个错误动画.png](img/删除两个错误动画.png)


现在，我们来添加蹲伏（Crouching）动画数据。首先，添加蹲伏状态下的待机动画（Crouching Idles）。

在 `/Game/Characters/UEFN_Mannequin/Animations/Idle` 下：

- M_Neutral_Crouch_Idle_Break_v01
- M_Neutral_Crouch_Idle_Break_v02
- M_Neutral_Crouch_Idle_Break_v03
- M_Neutral_Crouch_Idle_Break_v04
- M_Neutral_Crouch_Idle_Break_v05
- M_Neutral_Crouch_Idle_Loop

然后将这里的所有蹲伏待机动画添加到数据库中,在 `/Game/Characters/UEFN_Mannequin/Animations/Crouch`
[README.md](../../../Beyond%20the%20Map/README.md)
现在，所有蹲伏动画数据都已经添加到数据库中了。我们可以快速预览一下这些动画数据。

由于添加了新的动画数据，因此我们需要重新训练自编码器（Autoencoder）。

接下来打开自编码器，我们还可以进行一些额外的配置。如果我们想要添加拟音事件（Foley Events），就像之前的接触曲线一样，
任何希望神经网络额外输出的数据，都需要在这里添加为帧属性（Frame Attributes）。

之前我们在这里添加了一些额外的曲线输出，或者可以作为曲线输出的数据。

接下来添加一个帧属性（Frame Attribute）

将其命名为 `foley_l`。

系统已经提供了一个用于生成接触事件的预设，叫作 `Contact Event Frame Attribute`（接触事件帧属性）。

我们只需要指定用于检测接触事件的骨骼。然后稍微调整一下这些阈值（Thresholds）。

然后为右脚添加另一个相同类型的帧属性。

![接触事件帧属性.png](img/接触事件帧属性.png)

对于角色的音效，跑步和行走时使用的音效是不同的，向前移动和向后移动时使用的音效也有所不同。

因此，我们需要再添加两个帧属性（Frame Attributes），并将它们作为曲线（Curves）输出。

其中一个用于判断角色是否正在跑步。

另一个用于判断角色是否正在向后移动。

在这里添加一个名为 running 的帧属性，并选择 Frame Ranges Frame Attribute（帧范围帧属性）。

这里，我们希望筛选出所有被标记为跑步（Running）或冲刺（Sprinting）的动画，并且只保留角色实际处于移动状态的帧范围。

![帧属性running.png](img/帧属性running.png)

对于向后移动（Backwards）的属性，我们也可以通过程序化的方式生成。

这里有一个 Moving in Direction Frame Ranges（指定方向移动帧范围）。

在这里可以找到 Moving in Direction 选项。

我们可以使用它来检测角色何时向前移动。

由于这个信号取决于角色的实际朝向，因此可能会存在一些噪声。

因此，我们还可以使用 Majority Vote Filter（多数投票滤波器）对该信号进行过滤。

首先选择多数投票滤波器，然后选择 Moving in Direction Frame Attribute 帧属性。

这样就可以检测出角色沿指定方向移动的所有帧范围。

然后对检测结果进行滤波，以避免出现仅持续单帧的方向判断变化，例如某一帧突然被判定为正在或没有朝指定方向移动。

我们需要检测的是向后移动，也就是 Y 轴的负方向（Y = -1）。

将 Velocity Threshold（速度阈值）设置为 10 cm/s，与之前检测角色是否处于移动状态时使用的阈值相同。

将 Angle Threshold（角度阈值）设置为 40°，因为这些 Dance Cards 中的部分动作恰好沿 45° 方向移动。

因此，我希望采用稍微保守一些的角度阈值。

![帧属性backwards.png](img/帧属性backwards.png)

接下来，我还想从训练数据中移除所有 Idle Breaks（待机变化动画）。

因为我们不会使用这些动画来训练控制器（Controller），所以也没有必要将它们用于自编码器（Autoencoder）的训练。

目前使用的是 Asset Name Contains（资产名称包含）进行筛选，但如果改用过滤器，就可以同时设置两个筛选条件。

接下来，我们可以设置两个筛选条件：资产名称包含 Relaxed，同时不包含 Idle_Break。

现在点击 Refresh（刷新），可以看到 Idle Breaks 动画已经被过滤掉，只保留符合条件的 Relaxed 动画。

![过滤掉Idle_Break.png](img/过滤掉Idle_Break.png)

其中也包含了蹲伏（Crouching）动画。

到这里，基本就配置完成了。 接下来点击 Train（训练），开始重新训练自编码器（Autoencoder）。

接下来需要训练控制器（Controller），我们先打开控制器。

现在我们可以尝试改善不同步态之间的过渡（Gait Transitions）。

其中一种实现方式是提供一个 FName 类型的标签（Tag）。

这个标签用于指定我们希望使用哪一部分动画数据。

为了实现这一点，我们需要修改当前的行为（Behavior）。

然后，我们可以将 Trajectory Follow Behavior（轨迹跟随行为）作为一个子行为（Sub-Behavior）。

在 Tag Ranges（标签范围）中，我们需要添加所有需要使用的标签，以及每个标签在动画数据库中对应的帧范围。

这里我们将使用以下标签。使用 Crouch Stand 表示角色处于蹲伏且静止的状态。

Crouch Walk, Stand, Walk, Run, and Sprint.
其他标签分别为：
- Crouch Walk：蹲伏行走
- Stand：站立
- Walk：行走
- Run：跑步
- Sprint：冲刺

现在可以看到，每个标签都有一个对应的 Frame Ranges（帧范围）对象。

我们需要指定动画数据库中的哪些帧范围与这些标签相关联。

对于 Crouch Stand，我们需要筛选出所有被标记为 Relaxed Crouch（放松蹲伏）或 Transition Stand to Crouch（从站立过渡到蹲伏）的动画，
并且只保留根骨骼速度（Root Velocity）低于指定阈值的帧范围。

我们可以通过过滤器（Filter）来实现这一点。 这里可以选择 Asset Name Contains One Of（资产名称包含其中任意一项）。

添加 Relaxed Crouch（放松蹲伏）和 Transition Stand to Crouch（从站立过渡到蹲伏）两个名称匹配条件。

然后添加 Root Velocity Below Threshold（根骨骼速度低于阈值）作为另一个筛选条件。

对于 Crouch Walk（蹲伏行走），配置基本相同，但我们需要根骨骼速度高于指定阈值。

因此，可以使用相同的配置，只需将速度筛选条件改为 Root Velocity Above Threshold（根骨骼速度高于阈值）。

对于 Stand（站立），我们希望根骨骼速度满足指定的阈值条件，并且资产名称中不包含任何与蹲伏相关的内容。

同时，资产名称中不能包含任何与蹲伏相关的内容。

因此，我们使用 Difference（差集）。选取所有根骨骼速度低于指定阈值的帧范围，然后减去资产名称中包含 Crouch 的所有帧范围。

接下来，对于 Walk（行走），我们再次使用 Difference（差集）。

我们需要选取所有 Relaxed Walk（放松行走）动画，以及过渡到行走状态的动画。

然后排除资产名称中包含 Crouch 的动画，以及根骨骼速度高于某个较小阈值的帧范围。

我们可以通过以下方式实现，首先选择 Difference（差集）。

然后选择 Asset Name Contains One Of（资产名称包含其中任意一项），并添加以下名称匹配条件：
- Relaxed Walk
- Transition Run to Walk
- Transition to Walk

在差集的另一侧，由于需要组合多个排除条件，因此可以使用 Union（并集）。

我们需要排除所有资产名称中包含 Crouch 的动画。同时，排除所有根骨骼速度（Root Velocity）低于指定阈值的帧范围。

对于 Run（跑步），配置方式几乎完全相同。唯一的区别是，需要将这两个过渡条件修改为过渡到跑步状态。

接下来，对 Sprint（冲刺）进行相同的配置。希望以上配置都是正确的。

如果配置正确，点击 Refresh（刷新）后，就可以在动画数据上方看到对应的标签（Tag）。

现在，我们只需要调整一些训练参数，就可以开始训练了。

这里进一步增加 LOD0 Hidden Unit Num（LOD0 隐藏单元数量），将其设置为 1500。

这通常是提高动画质量最简单的方法。 这样可以获得稍好一些的动画效果，但代价是降低一定的运行性能，并增加内存占用。

其他训练参数保持不变。 接下来点击 Train（训练），开始训练控制器。

---

在模型训练结束后，我们去设置一些需要使用的蓝图。

首先，创建一个新的动画通知蓝图（Anim Notify Blueprint），这个动画通知将由 AnimGen Controller 输出触发。

在 `/Game/Blueprints/AnimNotifies` 目录下

选择 Blueprint Class → Anim Notify，将其命名为 `BP_AnimNotify_AnimGenFoleyEvent`。

接下来，直接复制 `BP_AnimNotify_FoleyEvent` 这个蓝图中的内容即可。

由于使用 AnimGen Controller 时不进行传统的动画混合（Blending），因此不需要保留混合淡出（Blend Out）的相关逻辑。

我们也可以删除 Play Sound 2D 这条执行路径。然后直接将其连接到上方的节点。

这些参数直接使用默认值即可。将 Side 参数提升为变量，这样我们就可以在动画蓝图中指定它的值。

因此，我们只需要在这里选择使用哪个事件。 这里将使用从动画数据中输出的两条曲线。

在这里添加 Select 节点，并通过网格体组件使用 Get Curve Value 获取动画曲线的值。

我们有两条曲线，分别是 running（奔跑）和 backwards（后退）。我们可以将这两条曲线的值传入一组嵌套的 Select 节点，然后将选择结果连接到这里的 Event 参数。

当角色没有后退，也没有奔跑时，使用 Walk（行走）事件。当角色没有后退，但正在奔跑时，使用 Run（奔跑）事件。

这是角色没有奔跑，但正在后退的情况。这里则对应奔跑的情况。最后，按照这种方式将节点连接起来。

我们不应该直接使用这个布尔值，而是应该判断这些曲线的值是否大于某个指定值。也就是对这些曲线的输出值进行阈值判断。

这样，我们就可以根据动画曲线的输出值，选择需要播放的音效。

到这里，基本就完成了这部分的设置。现在，将其关联到动画蓝图。返回 Blueprints 目录，打开 AnimGen 蓝图 `Anim_CharacterMover_ABP`。

---

当我们需要输出动画曲线、动画通知（Anim Notify）或其他数据时，需要在节点的这一部分进行设置。

接下来，还有两条曲线需要输出。我们需要输出 running（奔跑）曲线。以及 backwards（后退）曲线。

---

当我们需要输出动画通知（Anim Notify）时，需要在这里添加它们。这里有一个 foley_l（左脚音效）事件。

现在，我们可以选择对应的动画通知，并直接在 Details（细节）面板中配置它的属性。

将动画通知添加到这里，并将 Side 参数设置为 Left（左侧）。

---

然后，对右侧事件执行相同的操作。

---

这里还有一个 Apprehension 控制参数，如果你希望动画通知在事件发生之前或之后稍微提前或延迟触发，就可以使用这个参数。因此，这个参数也很有用。

---

接下来，由于我们修改了 Behavior（行为），因此需要在这里改用 Make Tagged Behavior 节点。

每当修改 Behavior 时，通常也需要修改该节点的输入设置。

Desired Tags（期望标签）是一个变量，用于指定当前设置所需要的所有 FName。

因此，将其提升为变量。

接下来，需要在 Event Graph（事件图表）中指定它的值。

我将根据这里的属性结构体来进行设置。

---

我们需要在 Event Graph（事件图表）中指定它的值。我将根据这里的属性结构体来进行设置。

首先，将这个结构体拆分。我们首先关注的是 Stance（姿态）。我们可以判断 Stance 是否等于 Crouching（蹲伏）。

---

首先，判断是否处于蹲伏状态，并且速度是否接近零。如果满足条件，则将 Desired Tags 设置为 Crouch Stand（蹲伏静止）。

否则，继续检查其他条件。判断是否处于蹲伏状态，并且速度不接近零。

这种情况下，使用 Crouch Walk（蹲伏行走）。否则，如果速度接近零，则使用站立状态。否则，判断 Gait（步态）是否等于 Walking。

如果是，则使用 Walk（行走）。否则，使用 Run（奔跑）。

我们还需要考虑冲刺状态。 最后，稍微整理一下这些节点。

这样稍微好一点了。

---

接下来，我们添加一些调试绘制（Debug Drawing）。主要是为了进行简单的验证，确保我们选择了正确的标签。

我们可以将其绘制在角色位置的正上方。按照这种方式进行设置。

然后将文本居中显示。

---

我们还需要在这里设置一个默认值。

如果当前数据无效，就让角色保持站立状态。

好了，这样就完成了标签设置。

---

接下来需要解决的问题是，目前这里只是在循环播放待机动画。因此，我想改用 Motion Matching（运动匹配）。

但是，目前的 Motion Matching 还没有配置为使用镜像动画。

而我们的角色控制器使用了镜像动画进行训练，因此角色有时会以镜像姿态停止移动。

因此，接下来进入 Motion Matching 的设置，并创建一个待机动画的镜像版本。

而我们的角色控制器使用了镜像动画进行训练，因此角色有时会以镜像姿态停止移动。

因此，接下来进入 Motion Matching 的设置，并创建一个待机动画的镜像版本。

首先，进入 `/Game/Characters/UEFN_Mannequin/Animations/MotionMatchingData/Schemas`，这里有一个 `PSS_Relaxed_Idle`。


复制这个资产，并将其命名为 `PSS_Relaxed_Idle_Mirror`。

这里还需要修改一下。然后，在这里添加 Mirror Table（镜像表）。

这样我们就可以对动画进行镜像处理了。

---

现在，进入 `/Game/Characters/UEFN_Mannequin/Animations/MotionMatchingData/Databases` 下的 Relaxed 目录

复制一份蹲伏待机动画数据库(PSD_Relaxed_Crouch_Idles), 将其命名为 `PSD_Relaxed_Crouch_Idles_Mirror`。


然后，再复制一份站立待机动画数据库(PSD_Relaxed_Stand_Idles), 将其命名为 `PSD_Relaxed_Stand_Idles_Mirror`。

---

在这里选择镜像版本的 Schema。这样就可以切换这些选项，允许镜像动画参与运动匹配。

然后，对蹲伏待机动画执行相同的操作。

---
回到动画蓝图 `Anim_CharacterMover_ABP`

现在，可以在这里创建一个 `Motion Matching` 节点，用它替换原来的循环待机动画。

我们需要根据角色是否处于蹲伏状态来选择对应的数据库。

首先，找到 Database 引脚，并将其设置为 Dynamic（动态）。接下来，为 On Update 绑定一个函数。

将这个函数重命名为 `MotionMatching_OnUpdate`。

现在，我们可以通过一些逻辑来决定使用哪个数据库。首先，将其转换为 Motion Matching 节点。

然后，就可以使用该节点的 Set Database to Search（设置要搜索的数据库）函数。

将中断模式设置为 Interrupt On Database Change（数据库更改时中断）。 接下来，将其与 Select 节点连接。

获取属性，并判断 Stance 是否等于 Crouching（蹲伏）。

如果处于蹲伏状态，则使用 Relaxed Crouch Idles Mirror（放松蹲伏待机镜像）数据库。

否则，使用 Relaxed Stand Idles Mirror（放松站立待机镜像）数据库。

---

现在，我们已经为待机动画建立了一个非常简单的 Motion Matching 设置。

这里还可以稍微降低这个值，因为现在进行了姿态匹配，所以可以适当缩短混合时间。

这里已经有一个 Pose History（姿态历史）节点。

Pose History 节点非常重要，因为 Motion Matching 和 AnimGen Controller 在变为相关状态并重新初始化时，都会使用它。

它们会通过这个节点获取姿态。因此，需要确保在 Pose History 中收集所有骨骼，或者尽可能多的骨骼。

这样可以让它们更加平滑地完成重新初始化。

到这里，我想添加的功能基本已经完成了。

最后，我还想添加 Aim Offset（瞄准偏移）。

实现方式就是直接从 `SandboxCharacter_Mover_ABP` 中复制相关内容。

---

进入这里的 Anim Graph（动画图表）。可以看到这里有一个 Aim Offset（瞄准偏移）层。

我们以叠加动画（Additive）的方式添加 Aim Offset。复制这些节点，并为它们腾出一些空间。

将其放在 Offset Root Bone 节点之前。说错了，是 Apply Mesh Space Additive（应用网格空间叠加）节点。

可以看到，这里有两个用于控制它的变量，分别是 AO 和 Enable AO。

因此，我们还需要在更新函数中添加一些逻辑来处理这两个变量。

这些逻辑位于 Update Aim Offset 函数中。我们需要复制这里的所有逻辑。

将这些逻辑复制过来，并根据当前的设置进行一些简化。

---

接下来，在这里添加另一个 Sequence 节点。为 Smooth Aim Target（平滑瞄准目标）创建一个变量。

我们还需要复制这部分内容，它主要用于从属性结构体中获取瞄准目标。

首先，使用临界阻尼弹簧（Critically Damped Spring）对瞄准目标进行平滑处理。

因此，保留这部分逻辑。

接下来，对这些 AO 变量进行一些管理和更新。

然后，需要根据根骨骼的变换进行旋转。对于我们的角色，其根骨骼相对于 GASP 角色的根骨骼旋转了 90°。

将这些引脚拆分，并在这里获取根骨骼的变换。

将 Yaw（偏航角）增加 90°，其他参数保持原来的连接方式。

这里也需要执行完全相同的操作。

完成平滑处理并转换为二维数据后，我们需要判断是否启用 AO（Aim Offset）。

---

首先，创建这个变量。这里包含多个不同的判断条件。

首先，根据 Yaw（偏航角）的绝对值，判断它与当前注视方向的偏离程度。根据角色是否处于待机状态，我们会有不同的状态。

这里不再使用原来的判断方式，而是直接判断速度是否接近零。

这也是我们之前一直用来判断角色是否处于静止状态的方法。

如果角色处于待机状态，则使用不同的阈值（Thresholds）。按照这种方式连接节点。

接下来是 Rotation Mode（旋转模式）。

---

我们可以直接从这里获取它。这个条件用于判断是否正在通过 Slot（插槽）播放动画，但目前我们不支持这种情况，因此可以移除这个条件。

到这里，Aim Offset（瞄准偏移）的所有逻辑就完成了。现在返回动画图表，这些数据应该都能够正常传递了。

这样就基本完成了。

---

