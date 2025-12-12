# 求是电子科技协会 GitHub 代码提交准则

## Git 和 GitHub

在使用 GitHub 向协会提交代码之前，务必阅读此 Wiki, 并学习基本的 Git 操作指令（理解常用功能如add, commit, pull, push, fetch等）

对于 CLI 使用有问题的，可以尝试 GitHub Desktop 或 Git Kraken 等 GUI 客户端

## Markdown 语法

Markdown 可以方便地用来写文档，非常好用

## 管理细则

### 仓库命名

#### 仓库分类与前缀定义

协会代码主要分为三大类，提交时需根据项目功能选择对应的前缀：
|代码类别|英文全称|对应前缀|
|:---:|:---:|:---:|
|比赛项目代码|Competition Project Code|Cmpt_|
|练习题代码|Practice Problem Code|Prac_|
|代码框架库|Code Framework |Frw_|
|某硬件专门驱动库|Driver Library|Lib_|

#### 仓库命名

仓库名称（Repository Name）必须遵循以下结构化格式：

<前缀>_<项目功能描述>_[版本号]_[贡献者姓名拼音/英文名]

- 项目功能描述 尽可能精简，但要能够良好地展示功能。多个单词可用大驼峰命名（即每个单词首字母大写）。如果较精简的描述不足以展示功能，可将更详细的介绍写入 Description 或 README.md。
- 不建议把 版本号 与 贡献者 写入仓库名中：通过commit history 可以查到贡献者和邮箱，每个commit都是一个小版本，对于完全改版的大改，可以使用不同的分支区别

<!--
一、仓库分类与前缀定义
协会代码主要分为三大类，提交时需根据项目功能选择对应的三字母前缀：
代码类别		英文全称			对应前缀
比赛项目代码	Competition Project Code	CPC_
练习题代码	Practice Problem Code	PPC_
代码框架库/驱动	Code Framework / Library	CFL_
二、命名格式规范
仓库名称（Repository Name）必须遵循以下结构化格式：
<前缀>_<项目功能描述>_<版本号>_<提交者姓名拼音/英文名>
项目功能描述 (Project Description)： 使用驼峰命名法（CamelCase）清晰描述项目核心功能，避免使用拼音或模糊词汇。
版本号 (Version Number)： 使用 V + 数字（例如 V1、V2）标识当前版本迭代。
提交者姓名 (Submitter Name)： 使用提交者本人的姓名英文字母或拼音全称。
三、命名示例
根据上述规范，以下是几个正确的命名示例：
示例 1 (CFL): 如果张航⚪提交了一个 AD7768 的驱动代码第一版。
命名： CFL_ad7768Driver_V1_ZhangHangYuan
示例 2 (CPC): 如果王德含提交了一个工创的国赛代码第一版。
命名： CPC_HexagonContest_V1_WangDeHan
示例 3 (PPC): 如果王瑞文选提交了 电赛信号题 练习的代码。
命名： PPC_SignalGeneratorPractice_V1_WangRuiWenXuan
四、执行要求
所有成员在创建新仓库时，必须严格遵守此规范。
-->