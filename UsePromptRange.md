# 使用 PromotRange（提示词靶场） 模块

NCF 模板已经默认集成了 Senparc.Xncf.PromptRange 的模块，只需直接运行即可使用。

## 使用步骤

### 第一步：运行 NCF 框架

运行零代码即开即用 NCF 框架。请看[初始化 NCF](https://github.com/NeuCharFramework/NCF/wiki/Init-NCF)

### 第二步：安装 PromotRange 模块

由于 NCF 采用高度模块化的架构设计，因此获取新功能只需安装“模块（XNCF）“即可。

点击【模块管理】，找到 `Senparc.Xncf.PromptRange` 模块，点击【安装】：

<img width="1550" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/19f4008f-f8f6-48f5-84cf-fb19a09d98c4">

安装完成后可在左侧菜单中看到已经完成了模块安装，但此时还是”关闭“状态：

<img width="1540" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/3e726a9e-800a-44d7-a96b-403f09fc793a">

点击左侧【启用】按钮：

<img width="1272" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/a43f735a-d245-4d6f-bd9c-f1d7238a3df2">

### 第三步：配置模型

进入 PromptRange 管理页面：

<img width="1694" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/755ab35b-f266-43c4-96b2-f77075085c66">

初次进入，需要配置模型，点击【管理模型】，进入模型管理列表：

<img width="1427" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/0472d308-1f47-4aea-b31d-5783a8f30c62">

### 第四步：选择模型

设置完成后回到 PromptRange 页面，点击【刷新】即可查看到最新添加的模型，

<img width="483" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/c9024240-7de9-4b4a-a154-6c60291ac60f">

### 第五步：新建靶场

点击【新建靶场】，给靶场取一个名字：

<img width="936" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/1de1f4ee-83f9-4c59-bc3c-70c17a71879c">

完成添加：

<img width="872" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/63e4688d-9a86-4d32-b5eb-4f46c25e56a1">

### 第六步：配置提示词

输入提示词，并点击【打靶】按钮，测试提示词运行结果

<img width="1435" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/10e3bf8e-4f02-4624-abb8-f4afcbbdc9d6">

### 第七步：测试结果

<img width="1428" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/08a80b35-122c-4d5b-a7e0-c2e5ad1379a3">

每次测试结果都会生成一条不可修改的“靶道”，使用 `Tx-Ax` 格式表示，`Tx` 表示一个战术（Tactics）的版本，`Ax`表示同一个靶道内的一个小修改的测试（瞄准，Aim）：

<img width="957" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/0716671d-d169-45ab-84aa-f0def642aed8">

#### 高级用法：采用参数设置：

<img width="928" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/08b5f181-6214-4ac8-8b60-7ff6e499796b">

#### 高级用法：创建打靶“分支”

在已经打靶过的靶道，再次“打靶”，会提供几个选项：

<img width="883" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/49f6e44d-0f81-478b-aff4-edabd469f71b">

![image](https://github.com/NeuCharFramework/NCF/assets/2281927/2bdf69d9-7ac5-4c00-9449-51dfa7d93488)


## 评分

PromptRange 提供自动和手动打分功能

### 自动打分

第一步：设置打分标准：

<img width="928" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/ecad2b55-cc62-4917-8be5-777cd2fa74fd">

第二步：设置打分标准：

<img width="876" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/5b74676e-a120-4c60-b70c-7acaa57e8769">

第三步：打靶后自动打分

设置完成后，重新进行“打靶”，即可看到 AI 自动打分：

<img width="1421" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/f6b1ccdf-5ddd-45a5-962d-248a774d7a7c">

可以看到，当前的结果并不符合预期，但是包含了正确的结果名词，所以 AI 给到的 5.0 评分属于合理区间。 

### 手动打分

无论 AI 是否已经打分，你都可以使用手动打分来修改最终评分：

<img width="478" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/a7f45bce-baf3-4155-88f2-ef56c104527e">

调整后，趋势图也会对应更新：

<img width="484" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/3a617b66-09c3-46c4-b1be-dbfe8150a7a0">


> 手动打分可以多次执行，如果手动打分后再进行 AI 评分，则 AI 评分为最终评分

我们可以多次修改 Prompt，并让 AI 评选最佳的结果：

【一次尝试】
<img width="1412" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/0f7d25ee-cfb1-4a93-98e4-408c5352e28b">

【再次用不同战术尝试】
<img width="1409" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/d63d692a-dae0-43c1-98db-d89c5964baf9">


> 根据 Prompt 和参数、模型策略的差异，我们可以指定新的“战术（T)”

### 连续测试

一次成绩并不能代表这个 Prompt 的好坏，我们还需要对他进行多次测试，来确定其稳定性（当然有时我们也会通过调整参数增加输出的不确定性）。

此时对已经打靶过的记录，进行【连发操作】，选择连发数量：

<img width="185" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/f1e1713a-034d-4e0d-a500-121a54b3c992">

点击【连发】按钮，进行自动测试：

<img width="475" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/28cf1af1-5a12-4bce-b140-8a9642a1d126">

> 全部获得了满分，说明这个成绩还不错

如果你需要特别标记一下这个靶道，可以设置其名称：

<img width="746" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/61eb3cee-492f-4b57-aaf1-d9a3f271a0c3">

<img width="932" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/4db79d2c-84e0-4087-8f76-06a3c05bb3ce">

## 使用 Prompt

### 方法一：直接复制

目前 Prompt 框内的内容已经可以被使用到各种工具中，如 [Senparc.AI](https://github.com/Senparc/Senparc.AI)、[Semantic Kernel](https://github.com/microsoft/semantic-kernel)、[LangChain](https://github.com/langchain-ai/langchain) 等等。

#### 方法二：导出

点击顶部【导出 plugins】按钮，选择需要导出的 Prompt：

<img width="870" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/14807e58-8e8a-4a99-aa07-c936b8e9cdde">

导出后将保存为兼容 [Semantic Kernel](https://github.com/microsoft/semantic-kernel) Plugins 的标准文件，打包成 .zip 文件自动下载：

<img width="389" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/19ba510d-72bc-43f9-8257-a889f17f6b44">

<img width="870" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/be07bacf-b0e9-479d-a9c8-23206bb2e973">

#### 方法四：系统内引用

你可以在 NCF 系统内静态或动态引用 Prompt。

点击顶部【复制】图标，完成 `PromptRangeCode` 复制。

<img width="587" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/6ab6ca84-f133-426c-b05e-f70959d708c4">

>  `PromptRangeCode` 是系统内每个 Prompt 的唯一编号，即使有任何模型参数、Prompt 文字、Prompt 参数的修改，都必定会重新生成一个编号。

在任意位置都可以使用 `PromptRangeCode` 获取到对应的 Prompt 文本：

``` C#
var promptRangeCode = "2024.02.06.1-T3-A1"; // PromptRangeCode
var promptItemService = ServiceProvider.GetService<PromptItemService>(); // 获取 PromptItemService，建议使用构造函数自动载入
var promptResult = await promptItemService.GetWithVersionAsync(promptRangeCode, isAvg: true); // 调用接口获取 Prompt 对象
var prompt = promptResult.PromptItem.Content; // 获得 Prompt
```
> <strong>高级用法：</strong><br/>
> 1. 除了从上述完整的 `PromptRangeCode`  获得精准的 Prompt 以外，您还可以从某个靶道中获取当前最佳 Prompt，只需要提供 `"2024.02.06.1-T3"` 字符串即可。<br />
> 2. 同理，使用  `"2024.02.06.1"`  作为 `PromptRangeCode`  进行搜索，可以获得整个靶场中的最佳结果。<br />
> 3. 通过设置 `isAvg` 参数为 `true` 或 `false`，可以要求系统返回在搜索范围内平均分的最高的 Prompt，或最高分最高的 Prompt（精准搜索只会返回精准记录，因此无效）。

