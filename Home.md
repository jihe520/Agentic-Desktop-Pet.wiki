Welcome to the Desktop-Pet-Godot wiki!

## 🐶 开发自己的桌宠

基于 Godot 的轻便和易学，通过**继承**和 **mod** ，你可以很容易构建独属于你自己的桌面宠物形象。

### 🐾 步骤

#### 前置工作

1. 准备一套角色帧动： 你可以查看[itch.ion](https://itch.io/game-assets)等，选择一套自己喜欢的下载，**注意版权，仅自己用不用太注意**。
2. Godot！启动！[下载Godot](https://godotengine.org/download/windows/)，clone 该项目。
3. 查看并学习官方文档：不需要害怕，Godot很简单，查看[Animation](https://docs.godotengine.org/en/4.2/tutorials/animation/index.html)。

#### 🏗️ 项目架构

```css
- root(Window)
	- Globals(Node)
	- App(Node)
	- Canvas(Node2D) - 角色部分
		- Grapic(Node2D) - 显示区域 和 角色管理
		- Dialogue(Control) - 对话显示
	- Send(Window) - 发送消息
		- TabContainer(TabContainer)
		- 对话栏(Control)
		- 存储预设(Control)
		- 编辑预设(Control)
			- Model(PanelContainer)
			- Parament(PanelContainer)
```

#### 具体

项目主要为 **Send** 和 **Canvas** 两大模块。
- Send: 负责发送消息
- Canvas：负责角色部分

你需要修改就只需要集中在Canvas

`res://themes/*`（除assets外）下面就是所有主题，你编写的主题都集中在这部分，你可以先查看下面打包部分，为什么这做。
Base_Canvas 在.exe中打包了，作为基础的部分。而tiny_swords_canvas，v_pet是通过.pck文件mod形式载入的。
你可以查看三个主题的文件夹结构
你制作一个主题，他们应该在`res://themes/your_theme_name/*` 下面 ，方便后续打包。

1. 新建文件夹`res://themes/your_theme_name`
2. 左上角菜单栏中，场景 -> 新建继承场景 -> 选择 `res://themes/Base_Canvas` 下的 canvas.tscn
保存场景 your_theme_name.tscn（注意场景名称 和 你新建文件夹 `res://themes/your_theme_name` 名称相同）
3. 调整下显示效果，替换你的一些素材动画就行了。其他部分你自由发挥。

是不是非常非常非常简单方便呀！！

#### 导出
[导出](https://docs.godotengine.org/zh-cn/4.x/tutorials/export/index.html)
在 godot 中，可以.pck文件，对主体项目进行mod。本项目主题的载入就是该原理。

在 项目 -> 导出 中可以看见三个预设
1. 第一个main预设是导出主体`.exe` 文件  ||  选中 -> 导出项目... -> 保存(可以选择调试导出) || 如果你是制作主题，则不需要导出该`.exe` （你可以在`导出路径`的`资源`查看打包哪些文件）
2. theme 中就是最基本导出主题的方案，选择导出`导出PCK/ZIP...`,导出Godot资源包(pck)就行。
3. theme (copy) 同样导出主题，不过是第三套主题。 

**你可以在`导出路径`的`资源`查看打包哪些文件**
在2中，选择的就是themes/tiny_swords_canvas/*
在3中，选择的就是themes/v_pet/*

### 🔊 注意

> [!Caution]
> 1. 开发使用的godot版本号为 4.3 stable，Godot4 应该都是可以的(未测试) 
> 2. 导入角色素材记得合适的缩放，同时不忘了调整 显示区域(ClickPolygon) 的大小
> 3. Godot右上角 选择**兼容模式**