# Git&GitHub

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/RRF5xvNOrcVOp8Op/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-720640.jpeg)

# Git 是什么

![1766980806652-fbafd076-cc2a-4fac-9e83-f718fa750bc3.png](./img/RRF5xvNOrcVOp8Op/1766980806652-fbafd076-cc2a-4fac-9e83-f718fa750bc3-178471.png)

<font style="color:rgb(15, 17, 21);">Git 是一个</font>**<font style="color:rgb(15, 17, 21);">分布式版本控制系统</font>**<font style="color:rgb(15, 17, 21);">，用于</font>**<font style="color:rgb(15, 17, 21);">高效管理项目代码的版本历史和团队协作</font>**<font style="color:rgb(15, 17, 21);">。</font>

<font style="color:rgb(15, 17, 21);"></font>

<font style="color:rgb(15, 17, 21);">其实类似于 Git 的软件还有其他的，比如 SVN。不过 SVN 是集中式版本控制系统，Git 是分布式版本控制系统。</font>

<font style="color:rgb(15, 17, 21);"></font>

**<font style="color:rgb(15, 17, 21);">集中式版本控制系统（CVCS）</font>**<font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">采用</font>**<font style="color:rgb(15, 17, 21);">客户端-服务器架构</font>**<font style="color:rgb(15, 17, 21);">，版本历史集中存储在单一服务器仓库中。客户端仅持有文件的当前快照，绝大部分操作（如提交历史、对比差异）都需要网络连接与中央服务器进行交互。其核心特征是</font>**<font style="color:rgb(15, 17, 21);">单点数据存储和单点工作依赖</font>**<font style="color:rgb(15, 17, 21);">。</font>

**<font style="color:rgb(15, 17, 21);">分布式版本控制系统（DVCS）</font>**<font style="color:rgb(15, 17, 21);"> 采用</font>**<font style="color:rgb(15, 17, 21);">对等网络架构</font>**<font style="color:rgb(15, 17, 21);">，每个客户端都拥有包括完整版本历史在内的仓库完整镜像。因此，绝大多数操作（如提交、分支、合并）都可在本地完成，无需网络连接。客户端之间通过交换更改集（changeset）来同步，其核心特征是</font>**<font style="color:rgb(15, 17, 21);">数据完全冗余和操作去中心化</font>**<font style="color:rgb(15, 17, 21);">。</font>

我们用一个具体的场景来说明没有Git时的“文件覆盖”灾难：

想象一下，你和同事小王共同开发一个Java网站项目，只有一个共享文件夹（比如网盘或公司服务器上的一个目录）。

1. **周一上午**：你下载了最新的 `UserController.java` 文件，开始开发“用户登录”功能。
2. **周一下午**：小王也下载了同一个 `UserController.java` 文件，但他不知道你在修改，他开始开发“用户注册”功能。
3. **周二**：你先完成了“登录”功能，于是你将你的 `UserController.java` 文件**上传并覆盖**到了共享文件夹。
4. **周三**：小王也完成了“注册”功能，他也将他的 `UserController.java` 文件**上传并覆盖**到了共享文件夹。
5. **结果**：**你的“登录”代码被彻底覆盖、永久丢失了**。服务器上只剩下小王的“注册”代码。你们两人一天的劳动成果直接冲突，并损失了一半。

**这就是没有版本控制时最经典的“最后保存者获胜”问题，全靠人工记忆和沟通，极易出错且责任难究。**

**有了Git之后，这个场景会完全不同：**

1. 你和小王会从远程仓库 `git clone`（克隆）项目，各自在**本地**拥有完整仓库和历史。
2. 你们会基于主分支创建**各自的功能分支**（`git checkout -b feature/login`），在独立分支上开发，互不干扰。
3. 你先完成，你可以 `git push` 到远程你的分支，然后在GitLab/GitHub上发起**合并请求（Pull Request）**。
4. 这时，系统或同事会**清晰地看到你修改了哪些代码行**。小王在完成他的“注册”功能后推送时，如果修改了同一文件的相邻位置，Git可能会**自动合并**；如果修改了同一行，Git会**立即标记冲突**，要求你们**协商解决**（选择保留谁的，或整合两者），而不是粗暴覆盖。
5. **最终**，所有更改被有序合并，所有人的工作成果都得以保留，历史记录完整可查。

**总结**：没有Git，协作像在“一张所有人在同一时间涂改的纸上写字”，必然覆盖混乱；有了Git，协作像“每个人在各自的透明胶片上书写，最后可以精准叠加成完整画面”。**Git通过分支隔离和自动合并，从根本上解决了文件覆盖问题，让多人协作变得可控、可追溯。**

# Git 安装

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/RRF5xvNOrcVOp8Op/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-720640.jpeg)

## Git 下载与安装

**下载地址：**[**https://git-scm.com/**](https://git-scm.com/)

![1766903155491-f0b585cf-2023-4310-bc9a-f7f313fb0f13.png](./img/RRF5xvNOrcVOp8Op/1766903155491-f0b585cf-2023-4310-bc9a-f7f313fb0f13-416344.png)

![1766903431257-a7f7b7c9-de85-474a-b9de-70dac3f92a35.png](./img/RRF5xvNOrcVOp8Op/1766903431257-a7f7b7c9-de85-474a-b9de-70dac3f92a35-649804.png)

![1766903700692-e3378dd5-1146-42f1-946e-7f410da7ef15.png](./img/RRF5xvNOrcVOp8Op/1766903700692-e3378dd5-1146-42f1-946e-7f410da7ef15-160697.png)

**安装没什么可说，按照默认安装即可，一直下一步即可。**

***

**测试是否安装成功，如果安装成功了，鼠标右键时如下图：**

![1766906492137-e902d45a-b3b4-4508-8c57-c68e8d5dbd8b.png](./img/RRF5xvNOrcVOp8Op/1766906492137-e902d45a-b3b4-4508-8c57-c68e8d5dbd8b-397077.png)

1. <code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">Open Git GUI here</font>**</code><font style="color:rgb(15, 17, 21);">：打开</font>**<font style="color:rgb(15, 17, 21);">图形化 Git 操作界面</font>**<font style="color:rgb(15, 17, 21);">（老旧工具，不推荐用）。</font>
2. <code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">Open Git Bash here</font>**</code><font style="color:rgb(15, 17, 21);">：打开</font>**<font style="color:rgb(15, 17, 21);">Git 命令行窗口</font>**<font style="color:rgb(15, 17, 21);">（在此文件夹位置执行 Git 命令）。</font>

## GUI Clients 下载与安装

GUI Clients 就是 Git 的图形界面客户端。（\*\*我们这里选择使用 \*\*<code>**GitHub Desktop**</code>）

![1766906254374-f209d7e0-7a9a-4404-928c-1ffbe0ff53f9.png](./img/RRF5xvNOrcVOp8Op/1766906254374-f209d7e0-7a9a-4404-928c-1ffbe0ff53f9-093454.png)

![1766906413984-93181c49-ad0e-43b0-a17e-a6b476c18de3.png](./img/RRF5xvNOrcVOp8Op/1766906413984-93181c49-ad0e-43b0-a17e-a6b476c18de3-831520.png)

**安装的话没啥可说的，双击直接就打开了。**

# GitHub Desktop 操作

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/RRF5xvNOrcVOp8Op/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-720640.jpeg)

## 进入 GitHub Desktop

打开后，你会看到：

![1766907080645-0606835c-eb85-4cbd-bf5b-b6d8844ea586.png](./img/RRF5xvNOrcVOp8Op/1766907080645-0606835c-eb85-4cbd-bf5b-b6d8844ea586-696581.png)

1. **<font style="color:rgb(15, 17, 21);">Sign in to</font>\*\*\*\*<font style="color:rgb(15, 17, 21);"> </font>**[**<font style="color:rgb(57, 100, 254);">GitHub.com</font>**](https://github.com/)<font style="color:rgb(15, 17, 21);">：登录到</font>**<font style="color:rgb(15, 17, 21);">公开的全球 GitHub 网站</font>**<font style="color:rgb(15, 17, 21);">（个人项目、开源代码都在这里）。</font>
2. **<font style="color:rgb(15, 17, 21);">Sign in to GitHub Enterprise</font>**<font style="color:rgb(15, 17, 21);">：登录到</font>**<font style="color:rgb(15, 17, 21);">公司/学校自建的私有 GitHub</font>**<font style="color:rgb(15, 17, 21);">（内部代码，不对外公开）。</font>
3. <code><font style="color:rgb(15, 17, 21);">New to Github？Create your free account</font></code><font style="color:rgb(15, 17, 21);">：这是 </font>**<font style="color:rgb(15, 17, 21);">GitHub 的注册入口</font>**<font style="color:rgb(15, 17, 21);">，如果你还没有 GitHub 账号，点这里就能免费创建一个。</font>
4. <code><font style="color:rgb(15, 17, 21);">Skip this step</font></code><font style="color:rgb(15, 17, 21);">：</font>**<font style="color:rgb(15, 17, 21);">“先跳过登录，直接进入软件”</font>**<font style="color:rgb(15, 17, 21);">（以后需要 GitHub 时再登录）。【</font>**<font style="color:rgb(15, 17, 21);">我们这里选择先跳过这一步，后面再说 GitHub。</font>**<font style="color:rgb(15, 17, 21);">】</font>

**点击跳过之后，显示下面窗口：**

![1766907248126-6aa98c87-c794-472d-b215-799f9337a05e.png](./img/RRF5xvNOrcVOp8Op/1766907248126-6aa98c87-c794-472d-b215-799f9337a05e-184053.png)

填写用户名和邮箱：**<font style="color:rgb(15, 17, 21);">设置“代码作者身份”</font>**<font style="color:rgb(15, 17, 21);"> 的步骤，你填的姓名和邮箱会永久记录在你提交的代码历史上。</font>

**<font style="color:rgb(15, 17, 21);">这是 Git 的要求，不是 GitHub 的要求</font>**

* <font style="color:rgb(15, 17, 21);">每次你用 Git 提交代码，都必须附带</font>**<font style="color:rgb(15, 17, 21);">作者信息</font>**<font style="color:rgb(15, 17, 21);">（谁写的这段代码）。</font>
* <font style="color:rgb(15, 17, 21);">这个信息会像“水印”一样打在每一次提交记录里，全球唯一。</font>

**<font style="color:rgb(15, 17, 21);">Name</font>**<font style="color:rgb(15, 17, 21);">：写你的</font>**<font style="color:rgb(15, 17, 21);">常用名</font>**<font style="color:rgb(15, 17, 21);">（英文或拼音）</font>

**<font style="color:rgb(15, 17, 21);">Email</font>**<font style="color:rgb(15, 17, 21);">：写你</font>**<font style="color:rgb(15, 17, 21);">常用邮箱</font>**<font style="color:rgb(15, 17, 21);">（最好与 GitHub 注册邮箱一致），</font>**<font style="color:rgb(15, 17, 21);">理论上是可以随便写，Git 在技术上不会验证你信息的真假。但最好不要。</font>**

```plain
# 你提交代码后，别人查看历史时会看到：
Commit: 修复了登录bug
Author: zhangsan <zhangsan@email.com>
Date:   2023-10-01
```

**<font style="color:rgb(15, 17, 21);">不填的后果</font>**<font style="color:rgb(15, 17, 21);">：Git 会拒绝你提交代码，提示“请设置 user.username 和 user.email”。</font>

<font style="color:rgb(15, 17, 21);"></font>

**<font style="color:rgb(15, 17, 21);">当我们填写了名字和邮箱地址之后，跳转到这个页面：</font>**

![1766907932602-7a6fba4a-9d13-41f6-8ba1-c50d8c412093.png](./img/RRF5xvNOrcVOp8Op/1766907932602-7a6fba4a-9d13-41f6-8ba1-c50d8c412093-537557.png)

1. <code>**<font style="color:rgb(15, 17, 21);">Clone a repository..</font>**</code>**<font style="color:rgb(15, 17, 21);">： 下载</font>**<font style="color:rgb(15, 17, 21);">别人（或你自己）在 GitHub 上已有的项目到本地电脑。</font>
2. <code><font style="color:rgb(15, 17, 21);">Create a New Repository..</font></code><font style="color:rgb(15, 17, 21);">： 在本地电脑</font>**<font style="color:rgb(15, 17, 21);">新建一个空项目文件夹</font>**<font style="color:rgb(15, 17, 21);">，并设置为 Git 仓库（可随后上传到 GitHub）。</font>
3. <code><font style="color:rgb(15, 17, 21);">Add an Existing Repository..</font></code><font style="color:rgb(15, 17, 21);">： 将本地电脑上</font>**<font style="color:rgb(15, 17, 21);">已有项目文件夹</font>**<font style="color:rgb(15, 17, 21);">（比如你之前写的代码）纳入 Git 管理/关联到 GitHub。</font>

**<font style="color:rgb(15, 17, 21);">总结这三个操作：本质上都是在本地电脑上创建 Git 仓库。一个是从外网下载的，一个是创建新的，一个是导入本地存在的。</font>**

## <font style="color:rgb(15, 17, 21);">GitHub Desktop 创建仓库</font>

### 创建仓库

![1766908809162-14e8368c-9c01-48ed-9f00-0c0cc45ada1a.png](./img/RRF5xvNOrcVOp8Op/1766908809162-14e8368c-9c01-48ed-9f00-0c0cc45ada1a-709487.png)

![1766908942789-89a209e5-1037-4237-b6b6-67ecf2ce7ebf.png](./img/RRF5xvNOrcVOp8Op/1766908942789-89a209e5-1037-4237-b6b6-67ecf2ce7ebf-736302.png)

### 切换仓库

![1766909018022-b8d289c2-834d-405d-92b9-dead6faa24c9.png](./img/RRF5xvNOrcVOp8Op/1766909018022-b8d289c2-834d-405d-92b9-dead6faa24c9-052376.png)

### 浏览本地仓库

![1766909065469-d81f9796-be5e-4638-84a6-3b63ef6f5f4c.png](./img/RRF5xvNOrcVOp8Op/1766909065469-d81f9796-be5e-4638-84a6-3b63ef6f5f4c-077199.png)

<font style="color:rgb(15, 17, 21);"></font>

**<font style="color:rgb(15, 17, 21);">仓库中的</font>**<code>**<font style="color:rgb(15, 17, 21);">.git</font>**</code>**<font style="color:rgb(15, 17, 21);">目录中的东西不要动：</font>**

![1766909168074-12bb2007-f318-4d3d-87d7-21a57041e453.png](./img/RRF5xvNOrcVOp8Op/1766909168074-12bb2007-f318-4d3d-87d7-21a57041e453-557588.png)

### 删除仓库

![1766909217596-68b681be-ce74-48b1-a0f6-e23785ce114e.png](./img/RRF5xvNOrcVOp8Op/1766909217596-68b681be-ce74-48b1-a0f6-e23785ce114e-180327.png)

<font style="color:rgb(15, 17, 21);">仅从 GitHub Desktop </font>**<font style="color:rgb(15, 17, 21);">左侧仓库列表</font>**<font style="color:rgb(15, 17, 21);">中删除，</font>**<font style="color:rgb(15, 17, 21);">不删除电脑里的实际文件</font>**<font style="color:rgb(15, 17, 21);">。</font>

![1766909244523-fcba9ed4-b746-4f3e-911a-45b2c93e116e.png](./img/RRF5xvNOrcVOp8Op/1766909244523-fcba9ed4-b746-4f3e-911a-45b2c93e116e-991399.png)

<font style="color:rgb(15, 17, 21);"></font>

**<font style="color:rgb(15, 17, 21);">不仅从列表移除，还会把整个项目文件夹扔进电脑回收站</font>**<font style="color:rgb(15, 17, 21);">（可清空彻底删除）。</font>

![1766909383714-fe64da82-d1ca-469e-9678-4c605e60aefd.png](./img/RRF5xvNOrcVOp8Op/1766909383714-fe64da82-d1ca-469e-9678-4c605e60aefd-316292.png)

### 拖拽仓库

从列表中移除之后，将硬盘上的仓库目录直接拖拽到 GitHub Desktop 也是可以的：

![1766909469195-1c00c7d3-7987-463d-87d8-3b0139720b09.png](./img/RRF5xvNOrcVOp8Op/1766909469195-1c00c7d3-7987-463d-87d8-3b0139720b09-658158.png)

![1766909547525-3f43becb-ec60-43fc-9236-08bbb1e7bfd7.png](./img/RRF5xvNOrcVOp8Op/1766909547525-3f43becb-ec60-43fc-9236-08bbb1e7bfd7-691274.png)

## Git 仓库中文件的操作

### 将文件添加到仓库

直接在仓库中创建的文件，并没有添加到 git 仓库中（**等于把物品放到了仓库，但是没有登记到物品清单上**）

![1766910476647-87480889-57ca-4b58-b76d-44df37177e44.png](./img/RRF5xvNOrcVOp8Op/1766910476647-87480889-57ca-4b58-b76d-44df37177e44-259139.png)

**但由于这个文件是创建在仓库目录下的，可以被 Git 客户端工具自动发现。**

**Git 客户端工具发现新物品但没有登记到清单，会有提示，如下图。**

![1766910858092-74f21c72-1bee-4d26-8988-e3243ac753f9.png](./img/RRF5xvNOrcVOp8Op/1766910858092-74f21c72-1bee-4d26-8988-e3243ac753f9-565035.png)

**<font style="color:#DF2A3F;">注意：在仓库外面创建的文件，Git 客户端工具是不会发现的。</font>**

**通过下面的方式可以将文件添加到 git 仓库：**

![1766910707895-192ca279-0f37-4679-bc83-f0c5f798284d.png](./img/RRF5xvNOrcVOp8Op/1766910707895-192ca279-0f37-4679-bc83-f0c5f798284d-130486.png)

### 将文件添加到仓库的原理

文件添加到仓库有\*\*<font style="color:rgb(15, 17, 21);">三个关键角色（状态）:</font>\*\*

![1766911672804-89dc05bc-28ca-4fe5-9e1d-05204b1421ec.png](./img/RRF5xvNOrcVOp8Op/1766911672804-89dc05bc-28ca-4fe5-9e1d-05204b1421ec-203108.png)

**工作区：**工作区的位置是**<font style="color:rgb(15, 17, 21);">你的仓库文件夹里</font>**<font style="color:rgb(15, 17, 21);">。在工作区</font>**<font style="color:rgb(15, 17, 21);">编辑</font>**<font style="color:rgb(15, 17, 21);">文件</font>**<font style="color:rgb(15, 17, 21);">之后</font>**<font style="color:rgb(15, 17, 21);">，通过 </font><code>**<font style="color:rgb(15, 17, 21);">git add</font>**</code><font style="color:rgb(15, 17, 21);">命令将其放到</font>**<font style="color:rgb(15, 17, 21);">暂存区</font>**<font style="color:rgb(15, 17, 21);">。</font>

\*\*暂存区：\*\*又叫做 <font style="color:rgb(15, 17, 21);">Git 临时缓存区。在 GitHub Desktop 客户端软件中，文件左侧复选框打上对钩则表示执行 </font><code><font style="color:rgb(15, 17, 21);">git add</font></code><font style="color:rgb(15, 17, 21);">命令，此时文件就在暂存区中。</font>

![1766911979148-fa7ce4db-589a-462a-a28c-9f7743508e37.png](./img/RRF5xvNOrcVOp8Op/1766911979148-fa7ce4db-589a-462a-a28c-9f7743508e37-860011.png)

**Git 仓库：**<code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">.git</font></code><font style="color:rgb(15, 17, 21);"> 隐藏文件夹里的数据库。对暂存区的文件执行 </font><code><font style="color:rgb(15, 17, 21);">git commit</font></code><font style="color:rgb(15, 17, 21);">命令，文件将被永久存储在 Git 仓库中。</font>

![1766912158995-a6f828b3-d94e-4814-ace0-af7f46fbbc94.png](./img/RRF5xvNOrcVOp8Op/1766912158995-a6f828b3-d94e-4814-ace0-af7f46fbbc94-432274.png)

**当提交后，文件将被永久存储到 Git 仓库当中，并为该**\*\*<font style="color:#DF2A3F;">提交操作</font>****生成一个独一无二的哈希值：****<font style="color:rgb(15, 17, 21);">也可以叫做提交 ID。或者也可以叫做</font>****<font style="color:#DF2A3F;">版本号</font>****。\*\*

**在下图位置可以看到它的版本号，版本号采用 40 个长度的十六进制表示。****<font style="color:#DF2A3F;">另外也可以看到操作的历史记录</font>****：**

![1766912505497-60662e24-1d85-4503-bfbb-3faba611b303.png](./img/RRF5xvNOrcVOp8Op/1766912505497-60662e24-1d85-4503-bfbb-3faba611b303-093226.png)

\*\*这个版本号在 \*\*<code>**.git**</code>**文件夹中也可以找到：**

![1766912620772-324e3321-a175-4dc1-8c69-ff966f636471.png](./img/RRF5xvNOrcVOp8Op/1766912620772-324e3321-a175-4dc1-8c69-ff966f636471-457013.png)

![1766912582013-4c2acc2e-ef9c-41d9-be5c-502c831363fd.png](./img/RRF5xvNOrcVOp8Op/1766912582013-4c2acc2e-ef9c-41d9-be5c-502c831363fd-018688.png)

![1766912599849-60f71e6c-9524-4f0f-a148-99db51ba47c9.png](./img/RRF5xvNOrcVOp8Op/1766912599849-60f71e6c-9524-4f0f-a148-99db51ba47c9-979851.png)

### Git 的存储原理

**<font style="color:rgb(15, 17, 21);">具体原理：</font>**

1. **<font style="color:rgb(15, 17, 21);">每次提交</font>**<font style="color:rgb(15, 17, 21);">：Git 会为</font>**<font style="color:rgb(15, 17, 21);">每个文件</font>**<font style="color:rgb(15, 17, 21);">生成一个哈希值（</font>**<font style="color:rgb(15, 17, 21);">基于文件内容</font>**<font style="color:rgb(15, 17, 21);">）</font>
2. **<font style="color:rgb(15, 17, 21);">检查去重</font>**<font style="color:rgb(15, 17, 21);">：如果这个哈希值在 </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">.git/objects</font></code><font style="color:rgb(15, 17, 21);"> 中</font>**<font style="color:rgb(15, 17, 21);">已存在</font>**<font style="color:rgb(15, 17, 21);">，就</font>**<font style="color:rgb(15, 17, 21);">不再存储新的副本</font>**
3. **<font style="color:rgb(15, 17, 21);">如果仓库中没有这个哈希值</font>**<font style="color:rgb(15, 17, 21);">：生成一个新文件，并且以新的哈希值命名。</font>

<font style="color:rgb(15, 17, 21);"></font>

**<font style="color:rgb(15, 17, 21);">假设你有 </font>**<code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">User.java</font>**</code>**<font style="color:rgb(15, 17, 21);"> 文件：</font>**

| **<font style="color:rgb(15, 17, 21);">提交</font>** | **<font style="color:rgb(15, 17, 21);">文件内容</font>** | **<font style="color:rgb(15, 17, 21);">Git 操作</font>** |
| --- | --- | --- |
| **<font style="color:rgb(15, 17, 21);">第一次提交</font>** | <code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">public class User { }</font></code> | <font style="color:rgb(15, 17, 21);">存储内容，哈希为</font><font style="color:rgb(15, 17, 21);"> </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">abc123</font></code> |
| **<font style="color:rgb(15, 17, 21);">第二次提交</font>**<font style="color:rgb(15, 17, 21);">   </font><font style="color:rgb(15, 17, 21);">（未修改文件）</font> | <code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">public class User { }</font></code> | **<font style="color:rgb(15, 17, 21);">发现 </font>**<code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">abc123</font>**</code>**<font style="color:rgb(15, 17, 21);">已存在，不存储</font>** |
| **<font style="color:rgb(15, 17, 21);">第三次提交</font>**<font style="color:rgb(15, 17, 21);">   </font><font style="color:rgb(15, 17, 21);">（修改了文件）</font> | <code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">public class User { private String name; }</font></code> | <font style="color:rgb(15, 17, 21);">存储新内容，哈希为</font><font style="color:rgb(15, 17, 21);"> </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">def456</font></code> |

**注意：新文件中保存了当下文件的全部内容，而不仅仅是存储修改那一部分。（不用担心空间问题，git 底层会自动压缩。）**

### 文件的修改

**修改工作区中的文件：**

![1766913705455-ecc7f800-28a4-4e79-a0ba-e28478d9cfe7.png](./img/RRF5xvNOrcVOp8Op/1766913705455-ecc7f800-28a4-4e79-a0ba-e28478d9cfe7-679011.png)

**观察 GitHub Desktop 工具：复选框自动选中，已经将文件加入到暂存区了。**

![1766913785889-8ca8b77f-5dd3-40f7-8f61-58e253857087.png](./img/RRF5xvNOrcVOp8Op/1766913785889-8ca8b77f-5dd3-40f7-8f61-58e253857087-622807.png)

**然后再通过提交按钮，将其提交到 git 仓库：**

![1766913851328-a55e9f01-a49a-48d7-8a8f-867166ac5e03.png](./img/RRF5xvNOrcVOp8Op/1766913851328-a55e9f01-a49a-48d7-8a8f-867166ac5e03-640723.png)

**可以再次查看操作历史记录，查看生成了新的提交 ID：**

![1766913896184-abd5b08d-18a1-4e79-afdc-b8abd97b0ab6.png](./img/RRF5xvNOrcVOp8Op/1766913896184-abd5b08d-18a1-4e79-afdc-b8abd97b0ab6-246891.png)

\*\*可以再次通过这个提交 ID，从 \*\*<code>**.git**</code>**仓库中看到一个新的文件：**

![1766914050804-958f95d6-dac7-49cd-93ce-c590bcaf2bb0.png](./img/RRF5xvNOrcVOp8Op/1766914050804-958f95d6-dac7-49cd-93ce-c590bcaf2bb0-916602.png)

![1766914031691-f75182ca-0524-4341-bf34-6d7cee7535a3.png](./img/RRF5xvNOrcVOp8Op/1766914031691-f75182ca-0524-4341-bf34-6d7cee7535a3-915752.png)

### 文件的删除

\*\*我们将 \*\*<code>**a.txt**</code>**文件删除，观察客户端工具，客户端工具又将复选框自动选中了，等于客户端工具又执行了 **<code>**git add**</code>**，将删除操作放到了暂存区：**

![1766914292292-b1c510de-d55a-482b-aab2-a340ffccf566.png](./img/RRF5xvNOrcVOp8Op/1766914292292-b1c510de-d55a-482b-aab2-a340ffccf566-309677.png)

**虽然是删除文件，但这个删除的动作也要提交给 git 仓库，点击提交按钮：**

![1766914361522-32651920-115c-4ba7-8a37-c3978686e06c.png](./img/RRF5xvNOrcVOp8Op/1766914361522-32651920-115c-4ba7-8a37-c3978686e06c-714373.png)

**查看操作记录：**

![1766914424786-f83eac56-dd03-4be2-a793-d02c133d7254.png](./img/RRF5xvNOrcVOp8Op/1766914424786-f83eac56-dd03-4be2-a793-d02c133d7254-581426.png)

**删除动作也会在 git 仓库中生成一个文件，如下：**

![1766914886502-17adbc5d-2f7b-4d02-b89c-ac6aa4e1ce12.png](./img/RRF5xvNOrcVOp8Op/1766914886502-17adbc5d-2f7b-4d02-b89c-ac6aa4e1ce12-803596.png)

![1766914914067-e30e2d86-d495-4ab5-81d9-3b4a61137095.png](./img/RRF5xvNOrcVOp8Op/1766914914067-e30e2d86-d495-4ab5-81d9-3b4a61137095-290032.png)

**这个文件中存储了：\*\*\*\*<font style="color:rgb(15, 17, 21);">“删除了 a.txt”这个动作的元数据</font>**

```plain
tree 新目录树哈希
parent 旧提交ID
author ...

删除了a.txt
```

**<font style="color:rgb(15, 17, 21);">新目录树对象</font>**<font style="color:rgb(15, 17, 21);">：生成一个新的目录树对象，这个树里</font>**<font style="color:rgb(15, 17, 21);">不再包含 a.txt 的引用</font>**

## <font style="color:rgb(15, 17, 21);">Git 分支的理解</font>

软件版本控制工具都有分支的概念，不是 git 特有的。SVN、CVS 等都有。

### 没有分支的情况（就像一条单行车道）

想象一下，实际开发中是多个人开发同一个项目。假设没有分支，只有一个主仓库。

![1766916901764-559f74d5-327b-44a3-bc68-e7cbbf8cfb94.png](./img/RRF5xvNOrcVOp8Op/1766916901764-559f74d5-327b-44a3-bc68-e7cbbf8cfb94-466397.png)

**<font style="color:rgb(15, 17, 21);">问题出现了：</font>**

1. **<font style="color:rgb(15, 17, 21);">必须排队</font>**<font style="color:rgb(15, 17, 21);">：你正在开发“个人中心”，没做完就不能提交，因为你提交到主仓库上的话，等于提交了半成品，别的同事以为能用呢，结果一用就崩，为了避免，大家只能排队。（</font>**<font style="color:rgb(15, 17, 21);">所谓的排队是：你别动！等我做完的！</font>**<font style="color:rgb(15, 17, 21);">）</font>
2. **<font style="color:rgb(15, 17, 21);">无法隔离风险</font>**<font style="color:rgb(15, 17, 21);">：小明的“支付功能”有bug提交了，大家共享一个仓库，你拉下来的代码很可能导致你的“个人中心”也跟着崩了。</font>
3. **<font style="color:rgb(15, 17, 21);">无法并行实验</font>**<font style="color:rgb(15, 17, 21);">：你想试试用新技术重写登录，但一旦开始，所有人都得用你这个实验版，因为共享同一个仓库。</font>

**<font style="color:rgb(15, 17, 21);">这就是没有分支的情况——所有人挤在一条时间线上。</font>**

**<font style="color:rgb(15, 17, 21);"></font>**

### **<font style="color:rgb(15, 17, 21);">有分支的情况（就像有了“平行宇宙”）</font>**

<font style="color:rgb(15, 17, 21);">Git 允许你创建</font>**<font style="color:rgb(15, 17, 21);">分支</font>**<font style="color:rgb(15, 17, 21);">，本质上是</font>**<font style="color:rgb(15, 17, 21);">从某个时间点复制一条独立的时间线</font>**<font style="color:rgb(15, 17, 21);">。</font>

**<font style="color:rgb(15, 17, 21);">分支本质上其实将主仓库复制一份，你在复制品上随便折腾。等你折腾完了，测试功能没问题，将你折腾的成果最终再合并到主仓库中。</font>**

<font style="color:rgb(15, 17, 21);">利用分支来开发新的功能，这是最常用的。</font>

![1766917635674-e21ea094-42b8-428f-8b92-f77c13520ef6.png](./img/RRF5xvNOrcVOp8Op/1766917635674-e21ea094-42b8-428f-8b92-f77c13520ef6-346385.png)

* <font style="color:rgb(15, 17, 21);">你和小明</font>**<font style="color:rgb(15, 17, 21);">同时从主分支复制了一条自己的时间线</font>**<font style="color:rgb(15, 17, 21);">。</font>
* <font style="color:rgb(15, 17, 21);">你在你的分支上随便折腾，不影响小明，也不影响主分支。</font>
* <font style="color:rgb(15, 17, 21);">你们都完成后，</font>**<font style="color:rgb(15, 17, 21);">分别</font>**<font style="color:rgb(15, 17, 21);">把各自稳定的代码合并回主分支。</font>

<font style="color:rgb(15, 17, 21);"></font>

### **<font style="color:rgb(15, 17, 21);">用现实比喻理解分支</font>**

<font style="color:rgb(15, 17, 21);">想象你们在合作写一本小说：</font>

* **<font style="color:rgb(15, 17, 21);">没有分支</font>**<font style="color:rgb(15, 17, 21);">：所有人围着一份手稿改，你改一页，我改一页，经常写乱套。</font>
* **<font style="color:rgb(15, 17, 21);">有分支</font>**<font style="color:rgb(15, 17, 21);">：</font>
  1. <font style="color:rgb(15, 17, 21);">主分支是</font>**<font style="color:rgb(15, 17, 21);">正式出版的小说</font>**<font style="color:rgb(15, 17, 21);">。</font>
  2. <font style="color:rgb(15, 17, 21);">你想写一个“外传”，就</font>**<font style="color:rgb(15, 17, 21);">复印一份</font>**<font style="color:rgb(15, 17, 21);">手稿，在复印件上随便写（这就是创建分支）。</font>
  3. <font style="color:rgb(15, 17, 21);">写完后，如果大家觉得好，就把“外传”章节</font>**<font style="color:rgb(15, 17, 21);">抄进</font>**<font style="color:rgb(15, 17, 21);">正式手稿里（这就是合并分支）。</font>
  4. <font style="color:rgb(15, 17, 21);">另一个人同时也可以复印一份去写“前传”。</font>

**<font style="color:rgb(15, 17, 21);">分支就是复印稿，让你可以安全地并行创作。</font>**

### **<font style="color:rgb(15, 17, 21);">分支对Java开发者的好处</font>**

1. <code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">main</font>**</code>**<font style="color:rgb(15, 17, 21);"> </font>\*\*\*\*<font style="color:rgb(15, 17, 21);">分支</font>**<font style="color:rgb(15, 17, 21);">：永远放着</font>**<font style="color:rgb(15, 17, 21);">稳定、可运行的代码</font>**<font style="color:rgb(15, 17, 21);">，随时能打包发布。</font>
2. <code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">feat/xxx</font>**</code>**<font style="color:rgb(15, 17, 21);"> </font>\*\*\*\*<font style="color:rgb(15, 17, 21);">分支</font>**<font style="color:rgb(15, 17, 21);">：开发新功能（如</font><font style="color:rgb(15, 17, 21);"> </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">feat/user-login</font></code><font style="color:rgb(15, 17, 21);">），做完合并。</font>
3. <code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">fix/xxx</font>**</code>**<font style="color:rgb(15, 17, 21);"> 分支</font>**<font style="color:rgb(15, 17, 21);">：修复Bug。修复 bug 的时候可以复制一个分支，在分支上修复。修复完再合并回去。</font>
4. <code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">release/xxx</font>**</code>**<font style="color:rgb(15, 17, 21);"> </font>\*\*\*\*<font style="color:rgb(15, 17, 21);">分支</font>**<font style="color:rgb(15, 17, 21);">：准备发布新版本。</font>

**<font style="color:rgb(15, 17, 21);">你每天的工作就是：</font>**

1. <font style="color:rgb(15, 17, 21);">从</font><font style="color:rgb(15, 17, 21);"> </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">main</font></code><font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">拉一个新分支</font><font style="color:rgb(15, 17, 21);"> </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">feat/add-order</font></code><font style="color:rgb(15, 17, 21);">。</font>
2. <font style="color:rgb(15, 17, 21);">在这个分支上安心写3天订单功能。</font>
3. <font style="color:rgb(15, 17, 21);">写完，测试通过，合并回</font><font style="color:rgb(15, 17, 21);"> </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">main</font></code><font style="color:rgb(15, 17, 21);">。</font>
4. <font style="color:rgb(15, 17, 21);">删除</font><font style="color:rgb(15, 17, 21);"> </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">feat/add-order</font></code><font style="color:rgb(15, 17, 21);"> </font><font style="color:rgb(15, 17, 21);">分支。</font>

**<font style="color:rgb(15, 17, 21);">分支就是你的“安全沙盒”，玩坏了也不影响别人。</font>**

## <font style="color:rgb(15, 17, 21);">分支功能演示</font>

### 创建仓库（自带主分支）

**创建主库 **<code>**repo-2**</code>**：**

![1766918577866-0de53b55-574b-4774-9a3e-79cfa9e61ac7.png](./img/RRF5xvNOrcVOp8Op/1766918577866-0de53b55-574b-4774-9a3e-79cfa9e61ac7-601869.png)

![1766918615930-2e5bee49-8819-405b-9697-fc155c9c6064.png](./img/RRF5xvNOrcVOp8Op/1766918615930-2e5bee49-8819-405b-9697-fc155c9c6064-108453.png)

![1766918729571-e98ba087-14c7-4784-a34b-11d9ec91f84b.png](./img/RRF5xvNOrcVOp8Op/1766918729571-e98ba087-14c7-4784-a34b-11d9ec91f84b-583297.png)

![1766918768118-2806ecc4-add4-445e-9f45-6935e5ac424a.png](./img/RRF5xvNOrcVOp8Op/1766918768118-2806ecc4-add4-445e-9f45-6935e5ac424a-932350.png)

**注意：创建仓库时，每个新建的仓库默认自带一个主分支。**

### 创建 user 分支

项目经理为开发**用户模块**的同事创建 user 分支：

![1766918901962-b34e6e8e-c2f2-49d5-b867-4ab52c642c71.png](./img/RRF5xvNOrcVOp8Op/1766918901962-b34e6e8e-c2f2-49d5-b867-4ab52c642c71-564019.png)

![1766918929984-143ccb6d-483e-46ca-9160-1c9daebab669.png](./img/RRF5xvNOrcVOp8Op/1766918929984-143ccb6d-483e-46ca-9160-1c9daebab669-500654.png)

创建完 user 分支被自动选中：

![1766918957800-d95cab34-313b-4101-9c39-4887b9f4d410.png](./img/RRF5xvNOrcVOp8Op/1766918957800-d95cab34-313b-4101-9c39-4887b9f4d410-764668.png)

### 在 user 分支上开发并提交

**打开分支对应的位置：**

![1766919022356-edfbfd57-7060-4d9a-b842-daed15e6c000.png](./img/RRF5xvNOrcVOp8Op/1766919022356-edfbfd57-7060-4d9a-b842-daed15e6c000-809671.png)

**在该分支上开发：**

![1766919116644-72086099-37b0-49f7-82c7-0e37078803d8.png](./img/RRF5xvNOrcVOp8Op/1766919116644-72086099-37b0-49f7-82c7-0e37078803d8-875568.png)

**提交分支：**

![1766919186680-b03f1645-5a96-429e-9b61-ce0824ec2715.png](./img/RRF5xvNOrcVOp8Op/1766919186680-b03f1645-5a96-429e-9b61-ce0824ec2715-814003.png)

**到这里user 分支就完成了开发，并将分支中的开发成果提交到分支仓库中了。**

***

**你可以看一下：主分支中没有，user 分支中有。**

![1766919344079-5fdcd1b6-c249-4582-bfee-071a09f3f1ec.png](./img/RRF5xvNOrcVOp8Op/1766919344079-5fdcd1b6-c249-4582-bfee-071a09f3f1ec-539127.png)

![1766919365334-dcfa9424-3593-42a7-8447-19518592f07a.png](./img/RRF5xvNOrcVOp8Op/1766919365334-dcfa9424-3593-42a7-8447-19518592f07a-086959.png)

![1766919378798-260183e4-8bb9-4c5d-9247-8a07e8875c82.png](./img/RRF5xvNOrcVOp8Op/1766919378798-260183e4-8bb9-4c5d-9247-8a07e8875c82-839694.png)

![1766919415688-7838d442-5734-4bfa-a77d-df76db7b7ce0.png](./img/RRF5xvNOrcVOp8Op/1766919415688-7838d442-5734-4bfa-a77d-df76db7b7ce0-081164.png)

![1766919424972-49b0ede7-31a2-46de-aa83-2fe89974862d.png](./img/RRF5xvNOrcVOp8Op/1766919424972-49b0ede7-31a2-46de-aa83-2fe89974862d-890332.png)

![1766919440117-c9e5fb6d-7857-4e85-9be5-71e03c2e5f22.png](./img/RRF5xvNOrcVOp8Op/1766919440117-c9e5fb6d-7857-4e85-9be5-71e03c2e5f22-318803.png)

### 创建 order 分支

和创建 user 分支方式相同。

![1766919891975-3e456797-e48c-4939-9009-f65c424dbb7f.png](./img/RRF5xvNOrcVOp8Op/1766919891975-3e456797-e48c-4939-9009-f65c424dbb7f-659433.png)

### 在 order 分支上开发并提交

和 user 分支上的开发一样，按照之前的步骤操作一遍。

### user 分支合并到主分支

![1766920037096-906885b8-b031-4450-becb-ed44ebecd392.png](./img/RRF5xvNOrcVOp8Op/1766920037096-906885b8-b031-4450-becb-ed44ebecd392-729642.png)

**通过以上方式，可以选择一个分支合并到主分支：**

![1766920104901-c49ea602-c669-482c-af5b-e9f5a406f9d0.png](./img/RRF5xvNOrcVOp8Op/1766920104901-c49ea602-c669-482c-af5b-e9f5a406f9d0-117645.png)

**合并之后，去主分支上看看有没有 user 分支的数据：**

![1766920148022-d3502ce2-e49d-48ab-b444-f7b8db5247c4.png](./img/RRF5xvNOrcVOp8Op/1766920148022-d3502ce2-e49d-48ab-b444-f7b8db5247c4-636859.png)

### order 分支合并到主分支

合并方式和 user 分支的合并方式相同。

**合并之后，可以看到主分支的数据如下：**

![1766920254817-fc724050-3c87-4271-b5b0-d9e99f8750bb.png](./img/RRF5xvNOrcVOp8Op/1766920254817-fc724050-3c87-4271-b5b0-d9e99f8750bb-814907.png)

### 合并冲突的解决

\*\*第一步：\*\*在 user 分支上创建 `common.txt`文件，编写内容 `user`并提交。

\*\*第二步：\*\*在 order 分支上创建 `common.txt`文件，编写内容 `order`并提交。

\*\*第三步：\*\*将 user 分支合并到主分支。

\*\*第四步：\*\*将 order 分支合并到主分支：此时就会出现文件冲突问题，如下图：

![1766920687100-16525974-e5a1-4cde-baea-6cc75f0dec3a.png](./img/RRF5xvNOrcVOp8Op/1766920687100-16525974-e5a1-4cde-baea-6cc75f0dec3a-543837.png)

**第五步：解决冲突，git 这个时候是无法自动处理的，需要人为介入**

![1766920736411-e76afa59-d418-46b7-b8cd-2202cc8e61ce.png](./img/RRF5xvNOrcVOp8Op/1766920736411-e76afa59-d418-46b7-b8cd-2202cc8e61ce-711634.png)

![1766920769982-eb5dd030-0a8a-4485-b5d3-d48cda910cc4.png](./img/RRF5xvNOrcVOp8Op/1766920769982-eb5dd030-0a8a-4485-b5d3-d48cda910cc4-894460.png)

**编辑器显示如下：**

![1766920797215-d9368993-e5b8-4e23-90e2-166a054363a9.png](./img/RRF5xvNOrcVOp8Op/1766920797215-d9368993-e5b8-4e23-90e2-166a054363a9-232828.png)

**内容怎么修改？你说了算：**

![1766920844927-9161b041-af21-4c7f-8ba7-0a80575b9b56.png](./img/RRF5xvNOrcVOp8Op/1766920844927-9161b041-af21-4c7f-8ba7-0a80575b9b56-136215.png)

![1766920870224-c98af3a1-4312-4353-a4d3-8713a430e331.png](./img/RRF5xvNOrcVOp8Op/1766920870224-c98af3a1-4312-4353-a4d3-8713a430e331-282158.png)

**合并后，查看主分支中文件的内容，如下：**

![1766920904447-168c0b42-786f-4f13-bf8b-489d7fe77c1e.png](./img/RRF5xvNOrcVOp8Op/1766920904447-168c0b42-786f-4f13-bf8b-489d7fe77c1e-916737.png)

## 标签功能

在提交代码的时候有注释，在合并的时候没有注释，怎么办？我们可以给每一个操作历史记录打标签，这样就会更加清晰。

**第一步：打开历史记录**

![1766921112663-3732bf56-0748-4541-a777-954b584ba269.png](./img/RRF5xvNOrcVOp8Op/1766921112663-3732bf56-0748-4541-a777-954b584ba269-030673.png)

**第二步：在历史记录上打标签**

![1766921155379-e9e80b37-1cad-4907-8dc8-dafae49d86f0.png](./img/RRF5xvNOrcVOp8Op/1766921155379-e9e80b37-1cad-4907-8dc8-dafae49d86f0-278164.png)

![1766921170662-8593d4e8-9596-459f-9e2f-ec221c7f89dd.png](./img/RRF5xvNOrcVOp8Op/1766921170662-8593d4e8-9596-459f-9e2f-ec221c7f89dd-580402.png)

![1766921183861-8e2226dd-3cd1-4f77-b946-2aff094258c8.png](./img/RRF5xvNOrcVOp8Op/1766921183861-8e2226dd-3cd1-4f77-b946-2aff094258c8-847316.png)

**第三步：标签也可以删除**

![1766921212820-cc974d03-f9ac-4c2e-bc5d-45d0e58766ee.png](./img/RRF5xvNOrcVOp8Op/1766921212820-cc974d03-f9ac-4c2e-bc5d-45d0e58766ee-459504.png)

## 操作远程仓库 GitHub

### 本地仓库与远程仓库的区别

<font style="color:rgb(15, 17, 21);">Git的本地仓库和远程仓库是代码协作中两个核心但角色不同的概念。</font>

<font style="color:rgb(15, 17, 21);">简单来说，</font>**<font style="color:rgb(15, 17, 21);">本地仓库是你个人计算机上的“私人工作区”，而远程仓库是团队成员共享的“中央服务器”</font>**

![1766923397785-85745b69-b51f-47db-b95f-b5e2c4e4c746.png](./img/RRF5xvNOrcVOp8Op/1766923397785-85745b69-b51f-47db-b95f-b5e2c4e4c746-741828.png)

**列表格对比一下：**

| **<font style="color:rgb(15, 17, 21);">特性</font>** | **<font style="color:rgb(15, 17, 21);">本地仓库 (Local Repository)</font>** | **<font style="color:rgb(15, 17, 21);">远程仓库 (Remote Repository)</font>** |
| --- | --- | --- |
| **<font style="color:rgb(15, 17, 21);">位置</font>** | <font style="color:rgb(15, 17, 21);">位于</font>**<font style="color:rgb(15, 17, 21);">你的个人电脑</font>**<font style="color:rgb(15, 17, 21);">上，</font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">.git</font></code><font style="color:rgb(15, 17, 21);">隐藏文件夹。</font> | <font style="color:rgb(15, 17, 21);">位于</font>**<font style="color:rgb(15, 17, 21);">独立的服务器或云端</font>**<font style="color:rgb(15, 17, 21);">，如GitHub、GitLab、Gitee、公司自建服务器等。</font> |
| **<font style="color:rgb(15, 17, 21);">核心用途</font>** | **<font style="color:rgb(15, 17, 21);">个人工作区</font>**<font style="color:rgb(15, 17, 21);">：让你可以离线工作、频繁提交、创建分支进行实验，而不会影响他人。</font> | **<font style="color:rgb(15, 17, 21);">协作中心与备份</font>**<font style="color:rgb(15, 17, 21);">：团队共享的代码，用于集成所有人的工作、备份历史记录。</font> |
| **<font style="color:rgb(15, 17, 21);">访问与权限</font>** | <font style="color:rgb(15, 17, 21);">仅限你自己</font>**<font style="color:rgb(15, 17, 21);">完全控制</font>**<font style="color:rgb(15, 17, 21);">，所有操作（增删改提交历史）都瞬间完成。</font> | **<font style="color:rgb(15, 17, 21);">团队共享</font>**<font style="color:rgb(15, 17, 21);">，有权限控制。</font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">push</font></code><font style="color:rgb(15, 17, 21);">（推送）操作需要网络和相应权限。</font> |
| **<font style="color:rgb(15, 17, 21);">网络需求</font>** | **<font style="color:rgb(15, 17, 21);">无需网络</font>**<font style="color:rgb(15, 17, 21);">，绝大多数操作（提交、分支切换、查看历史）都可离线进行。</font> | **<font style="color:rgb(15, 17, 21);">依赖网络</font>**<font style="color:rgb(15, 17, 21);">，</font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">push</font></code><font style="color:rgb(15, 17, 21);">、</font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">pull</font></code><font style="color:rgb(15, 17, 21);">、</font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">fetch</font></code><font style="color:rgb(15, 17, 21);">、</font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">clone</font></code><font style="color:rgb(15, 17, 21);">等与远程交互的操作都需要联网。</font> |
| **<font style="color:rgb(15, 17, 21);">内容构成</font>** | <font style="color:rgb(15, 17, 21);">包含项目的</font>**<font style="color:rgb(15, 17, 21);">完整历史记录、所有分支、标签</font>**<font style="color:rgb(15, 17, 21);">以及Git的所有对象数据库。</font> | <font style="color:rgb(15, 17, 21);">本质上是本地仓库的一个</font>**<font style="color:rgb(15, 17, 21);">镜像或快照</font>**<font style="color:rgb(15, 17, 21);">，通常内容与某个本地仓库同步。</font> |

**<font style="color:rgb(15, 17, 21);">本地仓库和远程仓库的这种分离与协作模式，正是Git“分布式”版本控制系统最核心、最生动的体现</font>**<font style="color:rgb(15, 17, 21);">。</font>

<font style="color:rgb(15, 17, 21);">当你执行 </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">git clone</font></code><font style="color:rgb(15, 17, 21);"> 时，你得到的是</font>**<font style="color:rgb(15, 17, 21);">整个项目历史、所有分支和标签的完整副本</font>**<font style="color:rgb(15, 17, 21);">。这意味着：</font>

* **<font style="color:rgb(15, 17, 21);">你可以离线工作</font>**<font style="color:rgb(15, 17, 21);">：所有提交、查看历史、创建合并分支等操作都瞬间完成，无需连接服务器。</font>
* **<font style="color:rgb(15, 17, 21);">你拥有全部历史</font>**<font style="color:rgb(15, 17, 21);">：可以自由探索任何时期的代码状态，不受服务器是否在线的限制。</font>

**<font style="color:rgb(15, 17, 21);">因此，即使中央服务器坏掉了，也没有关系，代码不会丢。</font>**

### <font style="color:rgb(15, 17, 21);">GitHub 创建远程仓库</font>

公司可以自建中央仓库，我们也可以使用云端的中央仓库，现代的开发一般都是使用云端的，例如 GitHub。

**第一步：注册并登录 GitHub。这个自己操作即可。（如果比较慢，可以考虑梯子。）**

**第二步：创建远程仓库**

![1766924137327-ae53f649-5632-43db-8411-dd30ed99697f.png](./img/RRF5xvNOrcVOp8Op/1766924137327-ae53f649-5632-43db-8411-dd30ed99697f-394550.png)

![1766924222948-24a64faf-db98-4be6-bb94-151d82ff971c.png](./img/RRF5xvNOrcVOp8Op/1766924222948-24a64faf-db98-4be6-bb94-151d82ff971c-776286.png)

**<font style="color:rgb(15, 17, 21);">public对所有人可见，private仅自己或授权者可见。</font>**

**<font style="color:rgb(15, 17, 21);"></font>**

![1766924265224-8fa12634-2f3a-4f24-9716-748dd633f9e4.png](./img/RRF5xvNOrcVOp8Op/1766924265224-8fa12634-2f3a-4f24-9716-748dd633f9e4-739076.png)

### 创建文件

![1766924499902-c438697d-2cb1-47ef-96c7-78b54cee9bd5.png](./img/RRF5xvNOrcVOp8Op/1766924499902-c438697d-2cb1-47ef-96c7-78b54cee9bd5-119952.png)

![1766924534238-463b0212-6803-4416-8c24-f3f30e4cfee6.png](./img/RRF5xvNOrcVOp8Op/1766924534238-463b0212-6803-4416-8c24-f3f30e4cfee6-676695.png)

![1766924608875-1ed5438b-3991-4635-8493-5b32d64ac31c.png](./img/RRF5xvNOrcVOp8Op/1766924608875-1ed5438b-3991-4635-8493-5b32d64ac31c-834302.png)

![1766924688064-139f0734-7059-48fd-bd10-f90ecf6da989.png](./img/RRF5xvNOrcVOp8Op/1766924688064-139f0734-7059-48fd-bd10-f90ecf6da989-363178.png)

**然后，你可以看到你创建的文件：**

![1766924744827-c2511c89-eee6-47f3-8edf-7c7296fe6fcf.png](./img/RRF5xvNOrcVOp8Op/1766924744827-c2511c89-eee6-47f3-8edf-7c7296fe6fcf-903957.png)

### 修改文件

![1766924827748-566e8584-5a54-419c-b167-27911e9a1a8f.png](./img/RRF5xvNOrcVOp8Op/1766924827748-566e8584-5a54-419c-b167-27911e9a1a8f-363796.png)

![1766924846537-e4b73e40-683e-4f41-b48f-f854b4a5507b.png](./img/RRF5xvNOrcVOp8Op/1766924846537-e4b73e40-683e-4f41-b48f-f854b4a5507b-642814.png)

![1766924875968-b9b6df9a-336f-41fb-9f3a-44fc261f14b5.png](./img/RRF5xvNOrcVOp8Op/1766924875968-b9b6df9a-336f-41fb-9f3a-44fc261f14b5-160266.png)

![1766924893552-992b5a71-4994-434b-bb2b-0a969f865f46.png](./img/RRF5xvNOrcVOp8Op/1766924893552-992b5a71-4994-434b-bb2b-0a969f865f46-943938.png)

![1766924938622-adaf2c69-dab5-428e-9b13-8549a644b0aa.png](./img/RRF5xvNOrcVOp8Op/1766924938622-adaf2c69-dab5-428e-9b13-8549a644b0aa-346876.png)

![1766925000622-903b3750-16a6-4b20-975a-ccf360dc3fbf.png](./img/RRF5xvNOrcVOp8Op/1766925000622-903b3750-16a6-4b20-975a-ccf360dc3fbf-814641.png)

### 创建分支

![1766925137390-af99bd37-d12c-4d75-be50-ee29e1c95b9b.png](./img/RRF5xvNOrcVOp8Op/1766925137390-af99bd37-d12c-4d75-be50-ee29e1c95b9b-955607.png)

![1766925156089-9496a588-3975-450b-964b-5632c5ba36c0.png](./img/RRF5xvNOrcVOp8Op/1766925156089-9496a588-3975-450b-964b-5632c5ba36c0-716697.png)

![1766925167871-9b410c82-960f-4e90-8b44-b3543e103ba7.png](./img/RRF5xvNOrcVOp8Op/1766925167871-9b410c82-960f-4e90-8b44-b3543e103ba7-443733.png)

**切换分支：**

![1766925215848-ec39948d-76da-4b56-a1ba-8b801707d72c.png](./img/RRF5xvNOrcVOp8Op/1766925215848-ec39948d-76da-4b56-a1ba-8b801707d72c-342606.png)

### 删除仓库

![1766925306149-89ed076b-bb49-4a9f-9876-47a23dd3a8df.png](./img/RRF5xvNOrcVOp8Op/1766925306149-89ed076b-bb49-4a9f-9876-47a23dd3a8df-118226.png)

![1766925332201-6be5acc7-106d-4466-a905-a22e38736b4c.png](./img/RRF5xvNOrcVOp8Op/1766925332201-6be5acc7-106d-4466-a905-a22e38736b4c-233244.png)

![1766925366715-d2cbd19d-bdf1-47f4-a3d9-afdf97e27a54.png](./img/RRF5xvNOrcVOp8Op/1766925366715-d2cbd19d-bdf1-47f4-a3d9-afdf97e27a54-304942.png)

### 从远程仓库下载代码

\*\*第一步：\*\*创建远程仓库，提供一个文件，随便向文件中写点内容。

\*\*第二步：\*\*打开 GitHub Desktop 工具，关联 GitHub 账号。

![1766925588296-f0ce54ac-7c5e-439d-8c9c-ea15b8328971.png](./img/RRF5xvNOrcVOp8Op/1766925588296-f0ce54ac-7c5e-439d-8c9c-ea15b8328971-038504.png)

![1766925601460-cb9aebec-86cb-48de-be5c-5a3a1117895d.png](./img/RRF5xvNOrcVOp8Op/1766925601460-cb9aebec-86cb-48de-be5c-5a3a1117895d-896272.png)

![1766925611830-d62f8550-f248-4f36-b025-0909e0e63460.png](./img/RRF5xvNOrcVOp8Op/1766925611830-d62f8550-f248-4f36-b025-0909e0e63460-946785.png)

![1766925626574-89114c80-2983-436e-b923-500ba4f04e5a.png](./img/RRF5xvNOrcVOp8Op/1766925626574-89114c80-2983-436e-b923-500ba4f04e5a-859771.png)

![1766925661737-fe786adf-8718-4a4f-9b62-c4738d6a4f75.png](./img/RRF5xvNOrcVOp8Op/1766925661737-fe786adf-8718-4a4f-9b62-c4738d6a4f75-991887.png)

![1766925693335-b1586459-89a2-4901-b222-6db20c4e3ed2.png](./img/RRF5xvNOrcVOp8Op/1766925693335-b1586459-89a2-4901-b222-6db20c4e3ed2-374907.png)

**第三步：从远程仓库克隆项目到本地仓库**

![1766925878623-5d09ed3c-5f5c-451f-a759-768a9f93d031.png](./img/RRF5xvNOrcVOp8Op/1766925878623-5d09ed3c-5f5c-451f-a759-768a9f93d031-281811.png)

![1766925950916-fa7a3590-0baf-4bb4-9a93-c2f4758456a4.png](./img/RRF5xvNOrcVOp8Op/1766925950916-fa7a3590-0baf-4bb4-9a93-c2f4758456a4-434614.png)

![1766926021428-356f2987-04df-472a-9645-099589cda2e3.png](./img/RRF5xvNOrcVOp8Op/1766926021428-356f2987-04df-472a-9645-099589cda2e3-322241.png)

![1766926030473-229c3a17-599a-46a5-9c7e-887c1fd882ea.png](./img/RRF5xvNOrcVOp8Op/1766926030473-229c3a17-599a-46a5-9c7e-887c1fd882ea-980489.png)

**第四步：在本地仓库中开发并提交到本地仓库。**

![1766926070078-4f583dfa-c5c2-419e-9b1d-ef6fdc203521.png](./img/RRF5xvNOrcVOp8Op/1766926070078-4f583dfa-c5c2-419e-9b1d-ef6fdc203521-042522.png)

![1766926095166-763768e8-db83-46f8-8f98-0dc412e5d150.png](./img/RRF5xvNOrcVOp8Op/1766926095166-763768e8-db83-46f8-8f98-0dc412e5d150-017505.png)

**第五步：推送到远程仓库。**

![1766926121230-fa1c7fa8-d9da-4ffe-85df-ac3ec1002dc5.png](./img/RRF5xvNOrcVOp8Op/1766926121230-fa1c7fa8-d9da-4ffe-85df-ac3ec1002dc5-995787.png)

![1766926150326-5b23b40f-1f61-479c-881f-4b0028f15928.png](./img/RRF5xvNOrcVOp8Op/1766926150326-5b23b40f-1f61-479c-881f-4b0028f15928-085429.png)

### 操作远程仓库 Gitee

国内的开发者也可以使用 Gitee 创建远程仓库，GitHub 国外的网站，有时比较慢。

**第一步：注册 Gitee 账号，并创建仓库，创建文件。**

![1766926716639-689b7113-e312-4a08-a6d1-36b41f1b705d.png](./img/RRF5xvNOrcVOp8Op/1766926716639-689b7113-e312-4a08-a6d1-36b41f1b705d-565459.png)

![1766926777706-20488b59-cc9c-49a3-b9a8-4496e92ad480.png](./img/RRF5xvNOrcVOp8Op/1766926777706-20488b59-cc9c-49a3-b9a8-4496e92ad480-196759.png)

**<font style="color:rgb(15, 17, 21);">public对所有人可见，private仅自己或授权者可见。</font>**

***

**第二步：将 Gitee 的仓库克隆到本地。**

先拿到 URL：

![1766927299762-dff44d0f-3811-4419-812a-98734d4fb736.png](./img/RRF5xvNOrcVOp8Op/1766927299762-dff44d0f-3811-4419-812a-98734d4fb736-455719.png)

打开客户端工具：

![1766927232990-ccc32cd0-ba28-420c-96e2-096ac54ef314.png](./img/RRF5xvNOrcVOp8Op/1766927232990-ccc32cd0-ba28-420c-96e2-096ac54ef314-753855.png)

![1766927279268-f54d2d80-e76d-49da-a7b9-4f86e897382a.png](./img/RRF5xvNOrcVOp8Op/1766927279268-f54d2d80-e76d-49da-a7b9-4f86e897382a-272745.png)

***

**第三步：在本地修改，提交到本地仓库。**

![1766927330008-2811413b-a78e-44eb-9057-cdb13acb0959.png](./img/RRF5xvNOrcVOp8Op/1766927330008-2811413b-a78e-44eb-9057-cdb13acb0959-157104.png)

![1766927350828-6bd0b080-3977-488f-8d46-53d491a93bac.png](./img/RRF5xvNOrcVOp8Op/1766927350828-6bd0b080-3977-488f-8d46-53d491a93bac-183608.png)

![1766927368300-40879608-ef22-48eb-9ce2-8061feea808e.png](./img/RRF5xvNOrcVOp8Op/1766927368300-40879608-ef22-48eb-9ce2-8061feea808e-966892.png)

***

**第四步：推送到远程仓库。**

![1766927392216-2db88509-9c83-4fd7-a54c-3d3c4c76a3ce.png](./img/RRF5xvNOrcVOp8Op/1766927392216-2db88509-9c83-4fd7-a54c-3d3c4c76a3ce-125582.png)

**提示需要输入用户名和密码。此时输入 Gitee 的用户名和密码即可。**

## Readme 文件

**README文件就是项目的“产品说明书”或“使用手册”。**

**README是别人打开你项目时看到的第一个页面，告诉人家“这是啥、怎么用、谁负责”。**

**具体作用（四个核心）：**

### 项目名片（这是啥？）

```plain
# 项目名
[![状态徽章]](链接) [![版本]](链接) [![许可证]](链接)

一句话介绍：这是一个XXX系统，用于XXX...
```

### 安装指南（怎么跑起来？）

```markdown
## 快速开始
### 环境要求
- Java 11+
- MySQL 8.0

### 三步运行：
1. git clone https://...
2. mvn install
3. java -jar target/app.jar
```

### 使用教程（怎么用？）

```markdown
## 功能说明
### 用户管理
- 注册：POST /api/register
- 登录：POST /api/login

### 订单管理...
```

### 联系方式（有问题找谁？）

```plain
## 联系
- 作者：张三
- 邮箱：zhang@example.com
- 问题反馈：GitHub Issues
```

### **最少要有**

```plain
# 项目名
简要描述

## 如何运行
1. ...
2. ...

## 主要功能
- 功能1
- 功能2
```

### **完整版包括**

```plain
# 项目名
[![状态徽章]]()

## 📖 简介
## 🚀 快速开始
## 🔧 配置说明  
## 📁 项目结构
## 📝 使用文档
## 👥 贡献指南
## 📄 许可证
## 🙏 致谢
```

**总之，README就是项目的门面——第一印象决定别人愿不愿意用你的代码。**

## git 的忽略机制

### 为什么需要忽略机制

假设我们开发了一个 java 项目：

```plain
我们的项目/
├── src/           ← 源代码（要保存）
├── target/        ← 编译生成的（不要保存！）
│   ├── classes/   ← .class文件
│   ├── test-classes/
│   └── your-app.jar
├── .idea/         ← IDE配置（不要保存！）
└── .iml           ← 项目文件（不要保存！）
```

如果没有忽略机制：

1. <font style="color:rgb(15, 17, 21);">Git会把 </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">target/</font></code><font style="color:rgb(15, 17, 21);"> 里的 </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">.class</font></code><font style="color:rgb(15, 17, 21);"> 文件也跟踪（每编译一次，class 都不一样，git 都要对它进行无用的跟踪）</font>
2. <font style="color:rgb(15, 17, 21);">同事之间的IDE配置互相覆盖。</font>
3. <font style="color:rgb(15, 17, 21);">仓库里塞满垃圾，提交缓慢。</font>

### 忽略机制怎么实现

在 git 仓库的根目录下创建一个文件 `.gitignore`，两个必须：

1. 必须放在根目录下。
2. 文件名必须是 `.gitignore`

### Java项目的 标准`.gitignore`

```plain
# 编译输出
target/
build/
*.jar
*.war
*.class

# IDE
.idea/
*.iml
.vscode/

# 日志
*.log
logs/

# 临时文件
*.tmp
*.temp

# 系统文件
.DS_Store
Thumbs.db

# 环境配置（包含密码）
application-dev.properties
```

### 演示忽略机制

**第一步：创建一个仓库。**

![1766930203939-f48ee419-3452-4ec3-9d08-b466ea3974e5.png](./img/RRF5xvNOrcVOp8Op/1766930203939-f48ee419-3452-4ec3-9d08-b466ea3974e5-563590.png)

创建完成后，会看到根目录下有这样一个文件：

![1766930252352-efb01b4c-499a-4ebd-bbbd-ef99a0a5f483.png](./img/RRF5xvNOrcVOp8Op/1766930252352-efb01b4c-499a-4ebd-bbbd-ef99a0a5f483-917887.png)

打开看看：可以看到，它自动生成的忽略机制中忽略 `.log`文件。

![1766930283504-961ec20e-5f20-4f6c-bf99-cd17e398b18e.png](./img/RRF5xvNOrcVOp8Op/1766930283504-961ec20e-5f20-4f6c-bf99-cd17e398b18e-014036.png)

**第二步：向仓库中添加被忽略的文件试试**

我们来创建一个 `.log`文件。看看是什么情况。

![1766930353805-cd85f8cf-f664-42b3-a9fa-f2dcb9c1c9de.png](./img/RRF5xvNOrcVOp8Op/1766930353805-cd85f8cf-f664-42b3-a9fa-f2dcb9c1c9de-104691.png)

可以看到，压根不会让文件进入暂存区，也就是没有执行 `git add`

![1766930404080-c2721c72-60d0-4877-9d80-3ec94f78e257.png](./img/RRF5xvNOrcVOp8Op/1766930404080-c2721c72-60d0-4877-9d80-3ec94f78e257-074181.png)

我们再创建一个 java 文件试试：

![1766930435380-6fc54ff2-6a2d-473c-8c3d-808769fa792a.png](./img/RRF5xvNOrcVOp8Op/1766930435380-6fc54ff2-6a2d-473c-8c3d-808769fa792a-246234.png)

![1766930445203-0109a349-10d9-49f5-92f0-ffaa2de9e66f.png](./img/RRF5xvNOrcVOp8Op/1766930445203-0109a349-10d9-49f5-92f0-ffaa2de9e66f-362170.png)

### 在 GitHub Desktop 中通过操作也可以忽略

这样测试一下：我们在仓库的根目录下创建多个 `.bak`结尾的文件。默认它是不会忽略的。

![1766930530149-bd16c786-22e7-405e-b989-0147e62c28d6.png](./img/RRF5xvNOrcVOp8Op/1766930530149-bd16c786-22e7-405e-b989-0147e62c28d6-546280.png)

可以看到被 git 追踪了：

![1766930544697-8a7d2571-4c11-4978-8b36-4cfb1c65c276.png](./img/RRF5xvNOrcVOp8Op/1766930544697-8a7d2571-4c11-4978-8b36-4cfb1c65c276-891614.png)

你通过客户端工具也可以来进行设置：忽略所有的 bak 文件

![1766930571225-292bb96b-c2db-4d7c-986c-c00dcb5b19cb.png](./img/RRF5xvNOrcVOp8Op/1766930571225-292bb96b-c2db-4d7c-986c-c00dcb5b19cb-190633.png)

你会看到，`.gitignore`文件中多了这个配置，bak 文件就被忽略了：

![1766930730224-461280cd-21da-4289-8b33-b51b88bb49e3.png](./img/RRF5xvNOrcVOp8Op/1766930730224-461280cd-21da-4289-8b33-b51b88bb49e3-927457.png)

## 图标与文件比对

创建仓库 `repo-4`：

\*\*第一步：\*\*先创建文件：`a.txt`、`b.txt`，提交到本地仓库。

\*\*第二步：\*\*删除文件 a.txt、修改 b.txt、新建 c.txt，你会看到如下图标。

![1766931496060-97eecb2e-ba9a-4140-a5ed-5de8d3443cee.png](./img/RRF5xvNOrcVOp8Op/1766931496060-97eecb2e-ba9a-4140-a5ed-5de8d3443cee-038380.png)

**另外还有比对功能：**

![1766931687572-560039d4-bb68-4dd8-8e6f-9fc22986cbeb.png](./img/RRF5xvNOrcVOp8Op/1766931687572-560039d4-bb68-4dd8-8e6f-9fc22986cbeb-484235.png)

<code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">@@ -0,0 +1 @@</font></code>

* <code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">-0,0</font>**</code><font style="color:rgb(15, 17, 21);">：代表“原始文件”（</font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">-</font></code><font style="color:rgb(15, 17, 21);">）在第0行开始，有0行内容。也就是</font>**<font style="color:rgb(15, 17, 21);">这个文件原本不存在</font>**<font style="color:rgb(15, 17, 21);">。</font>
* <code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">+1</font>**</code><font style="color:rgb(15, 17, 21);">：代表“新文件”（</font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">+</font></code><font style="color:rgb(15, 17, 21);">）在第1行开始，有1行内容。也就是</font>**<font style="color:rgb(15, 17, 21);">现在这个文件从第1行开始有1行内容</font>**<font style="color:rgb(15, 17, 21);">。</font>
* <font style="color:rgb(15, 17, 21);">这个 </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">@@ ... @@</font></code><font style="color:rgb(15, 17, 21);"> 是 Git 用来定位更改位置范围的标记。</font>

<font style="color:rgb(15, 17, 21);"></font>

**<font style="color:rgb(15, 17, 21);">再修改一下 </font>**<code>**<font style="color:rgb(15, 17, 21);">b.txt</font>**</code>**<font style="color:rgb(15, 17, 21);">，再来看看比对结果：</font>**

![1766931792967-417e1810-43c5-4846-8e0e-f0954e1f9758.png](./img/RRF5xvNOrcVOp8Op/1766931792967-417e1810-43c5-4846-8e0e-f0954e1f9758-151429.png)

![1766931816639-0a4ac38e-58de-411d-b645-076792e40895.png](./img/RRF5xvNOrcVOp8Op/1766931816639-0a4ac38e-58de-411d-b645-076792e40895-848543.png)

# IDEA 使用 Git

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/RRF5xvNOrcVOp8Op/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-720640.jpeg)

## 创建空项目

在 IDEA 中创建一个空的项目，在空项目中随便创建一个文件。随便编写一些内容。

![1766932603985-5777e184-a30e-4571-96e4-00adee263401.png](./img/RRF5xvNOrcVOp8Op/1766932603985-5777e184-a30e-4571-96e4-00adee263401-401614.png)

![1766932641344-5a806ca2-6819-4354-af5d-825d01dd6f07.png](./img/RRF5xvNOrcVOp8Op/1766932641344-5a806ca2-6819-4354-af5d-825d01dd6f07-838850.png)

## 将项目推送到 github

\*\*\*\*点击菜单中的 VCS，选择 Share Project on GitHub

![1766932771377-a23449f0-5aa6-4754-9d62-092a9d8b84c2.png](./img/RRF5xvNOrcVOp8Op/1766932771377-a23449f0-5aa6-4754-9d62-092a9d8b84c2-881816.png)

![1766932822369-c18e00c1-3b10-4317-88ff-c5c8340fe048.png](./img/RRF5xvNOrcVOp8Op/1766932822369-c18e00c1-3b10-4317-88ff-c5c8340fe048-117266.png)

![1766932859120-f21349db-1bb8-44b6-91b5-8783516b5599.png](./img/RRF5xvNOrcVOp8Op/1766932859120-f21349db-1bb8-44b6-91b5-8783516b5599-624748.png)

然后会打开浏览器，用你的 github 账号给 IDEA 授权：

![1766932963730-386d135b-30cb-4025-909d-ea9cf35d3d04.png](./img/RRF5xvNOrcVOp8Op/1766932963730-386d135b-30cb-4025-909d-ea9cf35d3d04-954122.png)

![1766933078150-e33fdb9a-d40c-4ef8-976e-e830dab6c406.png](./img/RRF5xvNOrcVOp8Op/1766933078150-e33fdb9a-d40c-4ef8-976e-e830dab6c406-659990.png)

看看 GitHub 上有没有项目：

![1766933175175-7097b783-5167-4d79-b46d-93b4803771f0.png](./img/RRF5xvNOrcVOp8Op/1766933175175-7097b783-5167-4d79-b46d-93b4803771f0-887270.png)

## 将修改提交到本地仓库或远程仓库

\*\*将文件 \*\*<code>**a.txt**</code>**的内容修改一下：**

![1766933320662-a1481390-0734-4f58-a6c8-d02e2293cc0f.png](./img/RRF5xvNOrcVOp8Op/1766933320662-a1481390-0734-4f58-a6c8-d02e2293cc0f-058839.png)

\*\*然后在文件上右键：选择 \*\*<code>**Commit File**</code>

![1766933379724-d18de940-3bef-4a62-b1e3-e97004f210dc.png](./img/RRF5xvNOrcVOp8Op/1766933379724-d18de940-3bef-4a62-b1e3-e97004f210dc-444306.png)

![1766933459971-ccb7fba3-2c69-44d8-b740-89cfd56c5224.png](./img/RRF5xvNOrcVOp8Op/1766933459971-ccb7fba3-2c69-44d8-b740-89cfd56c5224-176181.png)

但当你第一次选择提交到本地仓库后，如果没有再做任何修改，点击右侧按钮是无法推送到远程仓库的。

**你可以这样做：**

![1766933719778-d06d534d-83b6-4c7a-964f-808405a3b6d2.png](./img/RRF5xvNOrcVOp8Op/1766933719778-d06d534d-83b6-4c7a-964f-808405a3b6d2-702114.png)

![1766933788691-7d062717-5226-4eb3-8535-60b08d37effe.png](./img/RRF5xvNOrcVOp8Op/1766933788691-7d062717-5226-4eb3-8535-60b08d37effe-317542.png)

## 代码合并（将 github 仓库中代码修改后合并到本地仓库）

在 GitHub 的仓库中直接修改代码：

![1766934021661-394a80da-4552-495f-81f4-40e9c6807f8f.png](./img/RRF5xvNOrcVOp8Op/1766934021661-394a80da-4552-495f-81f4-40e9c6807f8f-483231.png)

![1766934062348-ab4282a1-f47d-444e-b619-4c7e12510a32.png](./img/RRF5xvNOrcVOp8Op/1766934062348-ab4282a1-f47d-444e-b619-4c7e12510a32-876049.png)

**将 GitHub 远程仓库中的代码拉取下来并自动合并：**

![1766934145130-428938ad-43a1-40b6-8572-f8343a048671.png](./img/RRF5xvNOrcVOp8Op/1766934145130-428938ad-43a1-40b6-8572-f8343a048671-035685.png)

![1766934175920-00548f91-17ef-481b-b350-65d6e95bc868.png](./img/RRF5xvNOrcVOp8Op/1766934175920-00548f91-17ef-481b-b350-65d6e95bc868-657048.png)

**注意：pull 下面还有一个 fetch，他俩的区别是：**

<code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">pull</font>**</code>**<font style="color:rgb(15, 17, 21);"> = </font>**<code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">fetch</font>**</code>**<font style="color:rgb(15, 17, 21);">（获取更新） + </font>**<code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">merge</font>**</code>**<font style="color:rgb(15, 17, 21);">（自动合并），而 </font>**<code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">fetch</font>**</code>**<font style="color:rgb(15, 17, 21);"> 只获取不合并。</font>**

**<font style="color:rgb(15, 17, 21);"></font>**

**<font style="color:rgb(15, 17, 21);">fetch 成功的效果是：静默地将远程仓库的最新信息（如新分支、新提交）下载到你的本地仓库，但完全不会改动你正在工作的代码文件。</font>**

<font style="color:rgb(15, 17, 21);">在 IDEA 的 </font>**<font style="color:rgb(15, 17, 21);">Git → Log</font>**<font style="color:rgb(15, 17, 21);"> 视图里，原本只显示你本地的提交历史。</font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">fetch</font></code><font style="color:rgb(15, 17, 21);"> 成功后，你可以看到远程分支已经跑到前面去了，领先于你的本地分支。</font>

![1766934834196-f1559cf8-0915-40b7-9cc2-65490489d63a.png](./img/RRF5xvNOrcVOp8Op/1766934834196-f1559cf8-0915-40b7-9cc2-65490489d63a-178230.png)

**如果你看着日志感觉没问题，可以再手动合并：**

![1766934887606-717d45a9-2182-4377-8765-5a18ec602071.png](./img/RRF5xvNOrcVOp8Op/1766934887606-717d45a9-2182-4377-8765-5a18ec602071-440237.png)

![1766935027151-a59fd54c-5480-4b58-aa52-ccb5a410c0ec.png](./img/RRF5xvNOrcVOp8Op/1766935027151-a59fd54c-5480-4b58-aa52-ccb5a410c0ec-316498.png)

`Merge`的作用是：**<font style="color:rgb(15, 17, 21);">将另一个分支的更改整合到当前分支</font>**

![1766935131783-4162d88c-6a01-4615-a026-69060b033533.png](./img/RRF5xvNOrcVOp8Op/1766935131783-4162d88c-6a01-4615-a026-69060b033533-300323.png)

## 克隆远程仓库的项目

操作步骤非常简单，直接点击 Git，然后选择 Clone：

![1766935268090-cee0bae5-d3e2-405d-9945-d7d9555db9cf.png](./img/RRF5xvNOrcVOp8Op/1766935268090-cee0bae5-d3e2-405d-9945-d7d9555db9cf-351093.png)

![1766935376954-13b81bb9-5466-4513-8708-5234b78b764e.png](./img/RRF5xvNOrcVOp8Op/1766935376954-13b81bb9-5466-4513-8708-5234b78b764e-121601.png)

克隆之后的效果就是新建一个项目：

![1766935417058-61f713c5-5441-4556-8e90-592bb7e6a74d.png](./img/RRF5xvNOrcVOp8Op/1766935417058-61f713c5-5441-4556-8e90-592bb7e6a74d-433700.png)

# IDEA 使用 Git 将代码推送到 Gitee

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/RRF5xvNOrcVOp8Op/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-720640.jpeg)

## 创建一个新的工程

空的工程即可，然后创建一个文件，随便写点东西。

![1766935672736-266fac79-e2f2-45a6-a4a6-a8a0aa03d943.png](./img/RRF5xvNOrcVOp8Op/1766935672736-266fac79-e2f2-45a6-a4a6-a8a0aa03d943-679321.png)

![1766935705392-937e146f-d30d-450c-977e-c5790bd4a8f2.png](./img/RRF5xvNOrcVOp8Op/1766935705392-937e146f-d30d-450c-977e-c5790bd4a8f2-800515.png)

## IDEA 安装插件

IDEA 默认不支持 gitee，需要额外安装 gitee 插件。

![1766935760582-561ef09a-3fd4-4381-b826-4e87e1121464.png](./img/RRF5xvNOrcVOp8Op/1766935760582-561ef09a-3fd4-4381-b826-4e87e1121464-415172.png)

安装成功后，VCS 中就有了：

![1766935814428-d0fe6b50-4aa4-4d4a-97dc-8538de061a67.png](./img/RRF5xvNOrcVOp8Op/1766935814428-d0fe6b50-4aa4-4d4a-97dc-8538de061a67-128266.png)

接下来的操作就和之前的一样了。

# Git 命令

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/RRF5xvNOrcVOp8Op/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-720640.jpeg)

我们上面一直都是用图形化界面完成的操作。其实这些图形化界面上的操作底层都对应了 Git 相关的命令。

接下来我们学习一下 Git 的命令。

## 仓库操作

执行命令，我们用它就行：

![1766962243022-6edefd55-0162-4a53-a516-daa6e500cc98.png](./img/RRF5xvNOrcVOp8Op/1766962243022-6edefd55-0162-4a53-a516-daa6e500cc98-828760.png)

### 查看 git 版本

`git -v`

### 创建本地仓库

**先创建仓库的根目录，并进入根目录：实际上这两个命令和 git 无关，只是普通的 Linux 命令：**

![1766962370986-b3642f45-6c92-49d1-b21a-81b3778a8fa5.png](./img/RRF5xvNOrcVOp8Op/1766962370986-b3642f45-6c92-49d1-b21a-81b3778a8fa5-873572.png)

\*\*通过 \*\*<code>**git init**</code>**命令来初始化仓库：**

![1766962598081-e04db190-3634-4774-bf45-e13596ba0534.png](./img/RRF5xvNOrcVOp8Op/1766962598081-e04db190-3634-4774-bf45-e13596ba0534-782321.png)

到这里，本地仓库就创建成功了：

![1766962628385-dbb6f6ac-837b-4b65-b866-e88ea229e17d.png](./img/RRF5xvNOrcVOp8Op/1766962628385-dbb6f6ac-837b-4b65-b866-e88ea229e17d-111986.png)

### 克隆远程仓库

**克隆远程仓库的核心命令：**<code>**git clone**</code>

**首先你需要获取到 gitee 上项目的克隆地址：**

![1766963691311-b51afb88-98a6-4c6f-bbd2-ab7a25fc2fbe.png](./img/RRF5xvNOrcVOp8Op/1766963691311-b51afb88-98a6-4c6f-bbd2-ab7a25fc2fbe-704561.png)

**将 github 上的项目克隆下来：**

```shell
git clone https://github.com/dujubinaliyun/remote-test.git
```

**另外，克隆时也可以给仓库起别名：**

```shell
git clone https://gitee.com/du-jubin/remote-gitee-test.git remote-gitee-test2
```

### 配置仓库（局部配置）

配置仓库使用 `git config`命令。例如以下配置 `user.name`和 `user.email`：

如果你想对**某一个仓库进行配置**，可以进入到仓库的根目录，执行 `git config`：

```shell
git config user.name dujubinaliyun
git config user.email dujubin@aliyun.com
```

实际上修改的是这个文件：

![1766964135933-c1f8a914-e533-42d1-a031-8bc07a77d48e.png](./img/RRF5xvNOrcVOp8Op/1766964135933-c1f8a914-e533-42d1-a031-8bc07a77d48e-833229.png)

![1766964246686-bc5eaf66-a9d4-4af9-a1a6-88852c626904.png](./img/RRF5xvNOrcVOp8Op/1766964246686-bc5eaf66-a9d4-4af9-a1a6-88852c626904-840584.png)

### 配置仓库（全局配置）

也可以通过 `--global`参数来设置仓库的全局配置：

```shell
git config --global user.name dujubinaliyun

git config --global user.email dujubin@aliyun.com
```

这个全局配置，在当前系统用户的主目录下会生成这样一个文件：

![1766964445187-d5749303-e205-4b81-8c19-9aeada90fb0c.png](./img/RRF5xvNOrcVOp8Op/1766964445187-d5749303-e205-4b81-8c19-9aeada90fb0c-622134.png)

![1766964469634-ccf8b636-87dd-4ccc-ae6f-a66d7fbd65df.png](./img/RRF5xvNOrcVOp8Op/1766964469634-ccf8b636-87dd-4ccc-ae6f-a66d7fbd65df-883691.png)

## 文件操作

### 查看暂存区状态

```shell
git status
```

![1766966902403-49901661-afb7-4fdb-a8ef-a302fe1fca9b.png](./img/RRF5xvNOrcVOp8Op/1766966902403-49901661-afb7-4fdb-a8ef-a302fe1fca9b-039751.png)

### 添加文件到暂存区

```shell
# 创建一个文件,这个时候文件没有git跟踪，只是在工作区
touch a.txt

# 添加到暂存区
git add a.txt

# 再次查看状态
git status 
```

![1766967109826-addaa229-d9ea-4b5d-a705-aec5b4eb4173.png](./img/RRF5xvNOrcVOp8Op/1766967109826-addaa229-d9ea-4b5d-a705-aec5b4eb4173-497003.png)

![1766967158275-4c9e24ed-577c-4a7b-8465-83c5f7e422d5.png](./img/RRF5xvNOrcVOp8Op/1766967158275-4c9e24ed-577c-4a7b-8465-83c5f7e422d5-154832.png)

### 将文件从暂存区中删除

只是从暂存区中删除，文件并不会删除。

```shell
git rm --cache a.txt
```

![1766967256331-a8ff56f8-c5e1-4ac3-bd7d-0f4a4b3ccb21.png](./img/RRF5xvNOrcVOp8Op/1766967256331-a8ff56f8-c5e1-4ac3-bd7d-0f4a4b3ccb21-708901.png)

### 将文件提交到仓库

```shell
# 提交一个文件，并指定注释信息
git commit -m 新增文件 a.txt

# 提交当前目录下所有被git跟踪的文件
git commit -m 新增文件
```

![1766967501244-19c99616-f517-4e5c-b042-4fc484f8e05f.png](./img/RRF5xvNOrcVOp8Op/1766967501244-19c99616-f517-4e5c-b042-4fc484f8e05f-906374.png)

### 查看当前仓库的历史提交记录

我们再创建一个 b.txt 文件，让后提交该文件到仓库。

```shell
touch b.txt
git add b.txt
git commit -m 新增b文件 b.txt
```

通过这个命令可以查看当前仓库的历史提交记录。

```shell
git log
```

<font style="color:rgb(15, 17, 21);">将提交历史</font>**<font style="color:rgb(15, 17, 21);">以一行的紧凑格式</font>**<font style="color:rgb(15, 17, 21);">显示，每条提交只显示</font>**<font style="color:rgb(15, 17, 21);">提交哈希的前7位</font>**<font style="color:rgb(15, 17, 21);">和</font>**<font style="color:rgb(15, 17, 21);">提交信息</font>**<font style="color:rgb(15, 17, 21);">。</font>

![1766967896899-29fc2799-a29e-4125-b6f0-2db7f87ade62.png](./img/RRF5xvNOrcVOp8Op/1766967896899-29fc2799-a29e-4125-b6f0-2db7f87ade62-983111.png)

### 修改文件并提交

修改 `a.txt`文件，内容随便写。然后再查看仓库的状态。

```shell
git status
```

将修改后的文件添加到暂存区。

```shell
git add a.txt
```

将修改后的文件提交到仓库。

```shell
git commit -m 修改a文件 a.txt
```

查看仓库的历史提交记录。

```shell
git log
```

![1766968337827-d4260e93-79a4-4478-b257-5855bec36df8.png](./img/RRF5xvNOrcVOp8Op/1766968337827-d4260e93-79a4-4478-b257-5855bec36df8-630338.png)

### 删除文件并提交

**删除 b.txt 文件，查看仓库当前状态**

```shell
rm -rf b.txt
git status
```

![1766968459527-653be6bb-4510-45cd-8534-40e48c8fd795.png](./img/RRF5xvNOrcVOp8Op/1766968459527-653be6bb-4510-45cd-8534-40e48c8fd795-739931.png)

**将删除操作提交到暂存区：**

```shell
git add b.txt
git status
```

![1766968515551-67f4a9ab-6b09-49da-827d-87a652d559b7.png](./img/RRF5xvNOrcVOp8Op/1766968515551-67f4a9ab-6b09-49da-827d-87a652d559b7-461567.png)

**将删除操作提交到仓库：**

```shell
git commit -m 删除b文件
```

### 误删除的第一种恢复

新建文件，添加到暂存区，添加到仓库。然后删除该文件。如何恢复？使用 `git restore`命令即可。

```shell
touch Hello.java
git add Hello.java
git commit -m 新增Hello文件
rm -rf Hello.java
git restore Hello.java
```

你需要知道的是：删除其实并不会真正的删除文件，历史操作中还有。

### 误删除的第二种恢复

有一种特殊情况，上面的删除操作之后，并没有将删除操作提交，如果删除后并且提交了删除操作会怎样？

```shell
rm -rf Hello.java
git add Hello.java
git commit -m 删除Hello
```

这个时候再按照上面的恢复方式就无法恢复了：

```shell
git restore Hello.java
```

![1766969550776-39e9079d-f0d1-4f11-9917-184297965073.png](./img/RRF5xvNOrcVOp8Op/1766969550776-39e9079d-f0d1-4f11-9917-184297965073-085672.png)

那怎么办呢？可以通过重新到上一个版本来实现这个功能：

```shell
git log --oneline
```

![1766969691174-8c19abad-96cb-4690-856a-1ddc57715dc5.png](./img/RRF5xvNOrcVOp8Op/1766969691174-8c19abad-96cb-4690-856a-1ddc57715dc5-808730.png)

重置到指定版本：

```shell
git reset --hard 733c3fa
```

![1766969786374-05ec10a9-223d-42ac-bdca-9e7b3cf03fe8.png](./img/RRF5xvNOrcVOp8Op/1766969786374-05ec10a9-223d-42ac-bdca-9e7b3cf03fe8-021525.png)

可以看到文件恢复了：

![1766969803938-0dcebce9-6660-482c-ac4a-21476db6a005.png](./img/RRF5xvNOrcVOp8Op/1766969803938-0dcebce9-6660-482c-ac4a-21476db6a005-097075.png)

不过这种重置方式会导致历史提交丢失，通过 `git log --oneline`可以清楚的看到，上一次的历史提交丢失了：

```shell
git log --oneline
```

以前是这样的：

![1766970060299-4679db88-65ee-4331-a1db-6284b09aaafe.png](./img/RRF5xvNOrcVOp8Op/1766970060299-4679db88-65ee-4331-a1db-6284b09aaafe-358500.png)

现在是这样的：

![1766970082750-aa3a10f6-6064-4fbd-8902-fa51b9dcb54e.png](./img/RRF5xvNOrcVOp8Op/1766970082750-aa3a10f6-6064-4fbd-8902-fa51b9dcb54e-277448.png)

### 误删除的第三种恢复

下面这种方式可以实现，恢复删除的内容，并且之前的历史提交不丢失，底层会对你这一次的恢复动作单独创建一个提交记录：

```shell
rm -rf Hello.java
git add Hello.java
git commit -m 删除Hello
```

此时查看仓库以及仓库历史操作记录：

```shell
ls

# 创建一个新的提交，这个新提交专门用来撤销指定提交（cae002d）所做的更改
git revert cae002d

# 再次查看，文件就恢复了。
ls 
```

并且通过查看历史操作记录可以看到，刚才的恢复动作也被当做一次新的提交记录了：

```shell
git log --oneline
```

![1766970760344-23bc2328-6135-488d-be0a-08b9fba5b282.png](./img/RRF5xvNOrcVOp8Op/1766970760344-23bc2328-6135-488d-be0a-08b9fba5b282-519738.png)

## 分支操作

### 创建分支

```shell
# 创建目录
mkdir repo-6
cd repo-6

# 初始化仓库
git init

# 创建分支
git branch user
```

控制台提示信息如下：

![1766971137193-55fe1ff0-d8ac-4bcc-8196-97f5bd2ad9d1.png](./img/RRF5xvNOrcVOp8Op/1766971137193-55fe1ff0-d8ac-4bcc-8196-97f5bd2ad9d1-131303.png)

<font style="color:rgb(15, 17, 21);">这个错误 </font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">fatal: not a valid object name: 'master'</font></code><font style="color:rgb(15, 17, 21);"> 的意思是：</font>**<font style="color:rgb(15, 17, 21);">当前仓库中不存在名为 </font>**<code>**<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">master</font>**</code>**<font style="color:rgb(15, 17, 21);"> 的分支或提交对象</font>**<font style="color:rgb(15, 17, 21);">。</font>

<font style="color:rgb(15, 17, 21);">注意：</font>**<font style="color:rgb(15, 17, 21);">这是一个全新的、完全空的仓库，</font>**<font style="color:rgb(15, 17, 21);">还没有进行任何提交。当你做了第一个提交动作之后，master 分支就创建了。</font>

<font style="color:rgb(15, 17, 21);"></font>

<font style="color:rgb(15, 17, 21);">创建新文件，提交到仓库，然后再创建 user 分支：</font>

```shell
touch a.txt
git add a.txt
git commit -m 提交a文件

# 创建user分支
git branch user
```

可以从硬盘文件中查看分支：`.git\refs\heads`

![1766971499676-9b5d1c0c-c139-4c56-b665-d31574cfb8dc.png](./img/RRF5xvNOrcVOp8Op/1766971499676-9b5d1c0c-c139-4c56-b665-d31574cfb8dc-825772.png)

### 查看当前分支状态

```shell
git branch -v
```

![1766971595334-f61d0b53-aaf7-4ac6-911d-1c2c5900594c.png](./img/RRF5xvNOrcVOp8Op/1766971595334-f61d0b53-aaf7-4ac6-911d-1c2c5900594c-380673.png)

上图表示当前正在 master 分支上。

### 切换分支

```shell
git checkout user
git branch -v
```

![1766971708381-a710c49c-6648-48f1-8733-d37d86cc1b0b.png](./img/RRF5xvNOrcVOp8Op/1766971708381-a710c49c-6648-48f1-8733-d37d86cc1b0b-259176.png)

### 创建分支的同时切换分支

```shell
git checkout -b order
```

![1766971858926-eeb81773-4c5d-4d70-a835-644c10bb89ab.png](./img/RRF5xvNOrcVOp8Op/1766971858926-eeb81773-4c5d-4d70-a835-644c10bb89ab-700620.png)

### 删除分支

```shell
git branch -d user
```

![1766971875628-5cf1e48f-4b51-42a9-a29c-82d84d8e02c0.png](./img/RRF5xvNOrcVOp8Op/1766971875628-5cf1e48f-4b51-42a9-a29c-82d84d8e02c0-760788.png)

### 基于某个历史记录创建分支

```shell
git checkout -b <新分支名> <历史提交id>

# 基于某个历史提交id（61393eb）创建一个分支（hehe）
git checkout -b hehe 61393eb
```

### 合并

注意分支合并原则：假设有 a 分支和 b 分支，如果要将 b 分支合并到 a 分支上，你需要先切换到 a 分支上，在 a 分支上执行 `git merge`命令。

基于上面的分支继续操作，当前我们有 `master`分支和 order 分支。

我们要完成的效果是：将 order 分支合并到 master 分支上。

\*\*第一步：\*\*在 order 分支上创建 Test.java 文件，并且提交到本地仓库

```shell
git checkout order
touch Test.java
git add Test.java
git commit -m 添加Test Test.java
```

\*\*第二步：\*\*将 order 分支合并到 master 分支，首先你需要将分支切换到 master 分支

```shell
git checkout master
git merge order
```

![1766972642113-c60de22d-110c-40ac-aae0-a650fd3db55b.png](./img/RRF5xvNOrcVOp8Op/1766972642113-c60de22d-110c-40ac-aae0-a650fd3db55b-369845.png)

合并后可以看看 master 分支上是否存在 Test.java 文件。

### 合并时的冲突问题

假设现在我将 master 分支上的 Test.java 内容修改并提交到本地仓库。

```shell
git checkout master
echo hello >> Test.java
git add Test.java
git commit -m 修改Test Test.java
```

然后再将 order 分支上的 Test.java 内容修改并提交到本地仓库。

```shell
git checkout order
echo world >> Test.java
git add Test.java
git commit -m 修改Test Test.java
```

最后再将 order 分支合并到 master 分支上，会不会冲突呢？

```shell
git checkout master
git merge order
```

冲突如下：

![1766972975611-1fc11b51-b807-433b-8eeb-1e06fae9f3bc.png](./img/RRF5xvNOrcVOp8Op/1766972975611-1fc11b51-b807-433b-8eeb-1e06fae9f3bc-801451.png)

必须人为干涉解决冲突：

```shell
# 打开冲突的文件
vi Test.java

# 修改文件内容

# 添加到暂存区
git add Test.java

# 提交到本地仓库（注意：正在合并时，你不能提交部分文件，必须提交仓库中所有文件）
# 这样是不行的
git commit -m 解决冲突 Test.java

# 需要提交所有
git commit -m 解决冲突
```

![1766973282361-7a7e589e-12ec-4931-acf5-9597d4173908.png](./img/RRF5xvNOrcVOp8Op/1766973282361-7a7e589e-12ec-4931-acf5-9597d4173908-388196.png)

## 标签操作

### 为什么需要标签

目的是：语义化，增强可读性，增强可维护性。

打标签本质上是给某个提交记录起别名。

### 查看当前仓库中有哪些标签

```shell
git tag
```

当你没有创建任何标签时，什么也不会输出。

### 创建标签

创建一个新的仓库：

1. 创建 a.txt 并提交
2. 创建 b.txt 并提交
3. 创建 c.txt 并提交
4. 查看历史提交记录

```shell
mkdir repo-7
cd repo-7
touch a.txt
git add a.txt
git commit -m 创建a

touch b.txt
git add b.txt
git commit -m 创建b

touch c.txt
git add c.txt
git commit -m 创建c

git log --oneline
```

![1766973852930-5b9052b9-6b1c-44cd-8279-4a6fd5b35dcd.png](./img/RRF5xvNOrcVOp8Op/1766973852930-5b9052b9-6b1c-44cd-8279-4a6fd5b35dcd-213487.png)

**为创建 a 这一次的提交打一个标签：**

```shell
git tag newFileA 985455a
```

**再次查看标签，此时当前分支中就有一个标签了：**

```shell
git tag
```

![1766974210004-91dfec0b-7497-441f-a639-ce6b041131df.png](./img/RRF5xvNOrcVOp8Op/1766974210004-91dfec0b-7497-441f-a639-ce6b041131df-964795.png)

### 再次查看历史记录时也有标签了

```shell
git log --oneline
```

![1766974399878-8ca4e1b4-031a-482b-a7ac-eef10b8267a1.png](./img/RRF5xvNOrcVOp8Op/1766974399878-8ca4e1b4-031a-482b-a7ac-eef10b8267a1-711162.png)

而且也可以通过下面的命令查看某个标签之前的所有历史提交记录了：

```shell
git log newFileA
```

### 删除标签

```shell
git tag -d newFileA
```

删除之后，标签就没有了：

![1766974559050-779d3a0c-3879-49c0-a232-d3c51f9811aa.png](./img/RRF5xvNOrcVOp8Op/1766974559050-779d3a0c-3879-49c0-a232-d3c51f9811aa-536254.png)

### 基于标签创建分支

我们之前可以根据历史提交 id 来创建分支，当然也可以通过标签名来创建分支：

```shell
git checkout -b haha newFileA
```

## 远程仓库的操作

### 公司只提供 SSH 的远程仓库怎么办

将远程仓库的项目 clone 到本地：

```shell
git clone https://gitee.com/du-jubin/remote-gitee-test.git
```

\*\*打开克隆的项目，找到 \*\*<code>**.git/config**</code>**文件，如下：**

![1766975715009-92ad5cf6-c368-4256-b921-b7ba8c5a3ace.png](./img/RRF5xvNOrcVOp8Op/1766975715009-92ad5cf6-c368-4256-b921-b7ba8c5a3ace-222474.png)

其中 url 就是远程仓库的地址。但实际开发中，<font style="color:rgb(15, 17, 21);">很多公司（尤其是注重安全和内部网络管理的）</font>**<font style="color:rgb(15, 17, 21);">不提供或不推荐使用 HTTPS 协议</font>**<font style="color:rgb(15, 17, 21);">访问 Git 仓库，而是</font>**<font style="color:rgb(15, 17, 21);">仅提供 SSH 协议</font>**

**咱们来模拟一下，一些公司只提供 SSH 的场景：**

\*\*第一步：\*\*找到远程仓库的 SSH 链接，如下，拷贝 SSH 地址

![1766976034660-85713c40-9eff-43bd-a08d-8a5aad2cd56a.png](./img/RRF5xvNOrcVOp8Op/1766976034660-85713c40-9eff-43bd-a08d-8a5aad2cd56a-128548.png)

\*\*第二步：\*\*将 SSH 地址修改到 config 文件中

![1766976081219-909335d0-2a51-4d6a-bec4-5ec9a78d3128.png](./img/RRF5xvNOrcVOp8Op/1766976081219-909335d0-2a51-4d6a-bec4-5ec9a78d3128-308537.png)

\*\*第三步：\*\*在本地工作区中创建文件，并添加到暂存区，提交到本地仓库

```shell
cd remote-gitee-test/
touch Test.java
git add Test.java
git commit -m 提交Test
```

\*\*第四步：\*\*push 到远程仓库

```shell
# 直接使用地址也可以，使用名字也可以。配置文件中的名字叫做：origin
git push origin  
```

你会发现因为权限不足而导致推送失败。

### 解决权限不足问题

\*\*第一步：\*\*执行以下命令生成 SSH 安全证书（生成公钥文件）

```shell
ssh-keygen -t rsa -Cgit@gitee.com:du-jubin/remote-gitee-test.git
```

询问你保存位置：一路回车即可。

\*\*第二步：\*\*找到这个公钥，默认位置在：`用户主目录\.ssh\id_rsa.pub`，打开这个文件

```plain
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCqKHFj6S2UDdd7/+dToSSpGhTbiag2rGidwnNsGfLeWrbZFfa7LnL6S82ofFtMP52xjplCw6E7tP6199T+bx2VrPvzFqozHtzAz7gZrLJmItlFrVbyqmrpDHJbg37YYNsOGvobMkMf0NB1s/Agzql9fg6YxBX+jBMdprTFtsDgxGx1V4Zu9GzW1Pi42ExUBDxq75/92Gfo2jkxRrSwhwszkqx4L08ZYFEsRScFscLobhs/szkbasxHjFl8pbQ7ysAfq5d/KfDwucoU+MlnZWZUbRAq6B+uHrJJZkeB+c3lsl4PXY5ln9/lCKwzUIVEjJlzdOY6L8zkmbBGgDlPJ1XGG1dxM3MIlufwa+gsYmK3N/xDTyQnO+1/eN9APSEz/HW1jPXtF+6lErB2Aoq5slfIBrpeGzeLA75PGVOgQJ46xnHyjrXYezdCi9dCBIWcYSzcuYW5idN+U/tnGiyF4yygXIPmV01aun2kwqp06dh3FgKhalOzzsqAiiNek+FJtsM= git@gitee.com:du-jubin/remote-gitee-test.git
```

\*\*第三步：\*\*把这个文件中的公钥复制一下，打开 gitee 的后台，找到 SSH 公钥位置，添加公钥并保存。

![1766977034481-0e748596-1609-4e0e-a69a-f56c1de39d30.png](./img/RRF5xvNOrcVOp8Op/1766977034481-0e748596-1609-4e0e-a69a-f56c1de39d30-452031.png)

![1766977048738-70c02506-1925-4f33-bbc6-985691c81255.png](./img/RRF5xvNOrcVOp8Op/1766977048738-70c02506-1925-4f33-bbc6-985691c81255-181358.png)

![1766977080465-fde58f04-4b64-46e3-80a4-6fc95c52951c.png](./img/RRF5xvNOrcVOp8Op/1766977080465-fde58f04-4b64-46e3-80a4-6fc95c52951c-379920.png)

### 再次推送

```shell
git push origin
```

查看远程仓库内容是否更新。

### 拉取合并

远程仓库中的文件修改一下，然后通过以下命令将远程仓库中的数据拉取到本地并进行自动合并：

```shell
git pull origin
```

# 程序员的一天

![1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166.jpeg](./img/RRF5xvNOrcVOp8Op/1757681056420-39d1bc52-55fe-4f3b-8183-b4d7ba79b166-720640.jpeg)

**核心理念**：**“永远在正确的分支上做正确的事，先拉后推。”**

## 第一步：早上一来，更新代码（防冲突）

![1766979051598-001c1a4a-cb24-4e69-b3de-9ebd62e31a73.png](./img/RRF5xvNOrcVOp8Op/1766979051598-001c1a4a-cb24-4e69-b3de-9ebd62e31a73-355573.png)

<code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">Update Project</font></code><font style="color:rgb(15, 17, 21);"> </font>**<font style="color:rgb(15, 17, 21);">更智能、更安全</font>**<font style="color:rgb(15, 17, 21);">，</font><code><font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">Pull</font></code><font style="color:rgb(15, 17, 21);"> 是直接执行默认的合并。公司一般推荐 </font><code><font style="color:rgb(15, 17, 21);">Update Project...</font></code>

## 第二步：开始新功能？创建分支（隔离开发）

![1766979208679-012e3665-f830-4ab5-a055-f4772d234c9d.png](./img/RRF5xvNOrcVOp8Op/1766979208679-012e3665-f830-4ab5-a055-f4772d234c9d-848897.png)

![1766979231174-aa6c83eb-5938-4f96-bfca-f26875cdce7a.png](./img/RRF5xvNOrcVOp8Op/1766979231174-aa6c83eb-5938-4f96-bfca-f26875cdce7a-720306.png)

![1766979253245-bc448fb3-ab9a-42c3-ab47-7db4bc29498a.png](./img/RRF5xvNOrcVOp8Op/1766979253245-bc448fb3-ab9a-42c3-ab47-7db4bc29498a-671842.png)

*命名规则：*`feature/功能`*、*`fix/修复`*、*`hotfix/紧急修复`*。*

**自动切换到新分支**，开始 coding。

## 第三步：日常提交（细粒度，多提交）

**写一部分代码就提交**，别等到下班。

![1766979727746-4e6c3c11-e79f-45b6-9c39-5c029173e962.png](./img/RRF5xvNOrcVOp8Op/1766979727746-4e6c3c11-e79f-45b6-9c39-5c029173e962-930314.png)

* **勾选**要提交的文件。
* **写清晰的提交信息**，例如：“新增用户登录验证逻辑”。
* \*\*点击 \*\*`Commit`（仅本地）或 `Commit and Push`（提交并推送到远程）。

## 第四步：推送代码到远程（备份与协作）

![1766979686730-0368e693-4779-4881-a114-ed744a0b512d.png](./img/RRF5xvNOrcVOp8Op/1766979686730-0368e693-4779-4881-a114-ed744a0b512d-981324.png)

***<font style="color:#DF2A3F;">注意：push 推送到远程仓库只是推送到远程仓库的对应分支上了。所以你不需要担心。你需要关注的是在远程仓库中你的分支与 master 主分支的合并，这个千万不要随便来。</font>***

***<font style="color:#DF2A3F;">推送之后 git 仓库中就有你创建的分支了：</font>***

![1766979664823-53f445df-e5bc-426c-85b9-ee3ea312ab0e.png](./img/RRF5xvNOrcVOp8Op/1766979664823-53f445df-e5bc-426c-85b9-ee3ea312ab0e-077709.png)

## 第五步：功能完成，发起合并（Pull Request/Merge Request）

1. 去公司的 **GitLab/Gitee/GitHub 网站**。
2. 找到你的分支，点击 `New Merge Request`。【github 上是 New Pull Request】
3. 选择：`源分支`（你的feature分支） -> `目标分支`（通常是 `master` 或 `develop`）。
4. 填写标题和描述，**指定同事给你评审（Review）**。
5. **等待评审通过后，由负责人或你自己点击合并（Merge）**。

## 第六步：处理合并冲突（一定会遇到，别慌）

\*\*\*\*你推送时或合并时被告知有冲突。

1. **先更新代码**（第一步的 `Update`）。
2. 如果冲突弹出框出现：

* **双击冲突文件**，IDEA 会打开一个**三窗格对比视图**。
* **中间是结果**，用鼠标点击选择要保留的版本（左侧你的，右侧别人的），或直接手动编辑。
* \*\*解决完后，点击 \*\*`Apply`。

3. **重新提交并推送**（`Commit and Push`）。

## 第七步：更新主分支，准备下一个任务

1. 回到 IDEA，\*\*切换回 \*\*`master` 分支。

![1766980289804-7d4cf4d9-1b95-477b-9a62-0777e9389aa0.png](./img/RRF5xvNOrcVOp8Op/1766980289804-7d4cf4d9-1b95-477b-9a62-0777e9389aa0-073615.png)

![1766980323640-39219f53-bfb9-4370-a966-5e79d17973a0.png](./img/RRF5xvNOrcVOp8Op/1766980323640-39219f53-bfb9-4370-a966-5e79d17973a0-057939.png)

2. 对 `master` 执行 \*\*第一步的 \*\*`Update`，拉取刚才合并的新代码。
3. 基于最新的 `master`，**回到第二步**，创建下一个功能分支。

**<font style="color:#DF2A3F;">注意哈：以上说的更新是更新主分支哈。</font>**

* **<font style="color:#DF2A3F;">第一步：手动切换到主分支上。</font>**
* **<font style="color:#DF2A3F;">第二步：</font>**<code>**<font style="color:#DF2A3F;">Update Project</font>**</code>**<font style="color:#DF2A3F;">更新主分支。</font>**
* **<font style="color:#DF2A3F;">第三步：将最新的主分支合并到当前工作分支。</font>**

**<font style="color:#DF2A3F;">以上三步联合起来就完成了代码更新。</font>**

## 黄金法则（公司生存指南）

1. **永远在功能分支开发，禁止直接在主分支（master/main）上写代码。**
2. **每天早上的第一件事：更新代码（Pull）。先更新 master，将 master 合并到自己的工作分支上，基于自己的工作分支继续开发。**
3. **推送前的最后一件事：再次更新代码（Pull），解决可能的新冲突。**
4. **提交信息要像小标题一样清晰，禁用“修复bug”、“更新”这种废话。**
5. **遇到冲突不要怕，这是常态，冷静对比，必要时找同事一起看。**
6. **合并（Merge Request）不是结束，必须等同事评审通过。**
7. **IDEA的右键菜单很强大：**`Git -> Rollback`**（回滚更改）、**`Show History`**（查看历史）、**`Compare with Branch`**（对比分支）。**


> 更新: 2025-12-30 14:20:59  
> 原文: <https://www.yuque.com/dujubin/java/eonv6vg20l29qlkw>