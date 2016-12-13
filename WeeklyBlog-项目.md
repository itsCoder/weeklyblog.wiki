欢迎来到 itsCoder 的 WeeklyBlog 项目。

本项目旨在督促成员利用业余时间继续学习，以写博客的方式或者开源项目作为产出。在提升自己的同时，将技术知识分享到开源社区。

### 开展方式
- 时间：每三周为一周期
- 目标：每期每个成员至少有一篇博文或者开源项目产出
- 审阅：每期结束之前，产出由项目内成员轮转审阅，参照产出标准，给出审阅意见，可以加入评分机制
- 发布：产出由成员各自发布到自己的博客或者其他平台，每期优秀的产出放在 [ itsCoder 主页](http://www.itscoder.com) 发布

### 产出标准
- 形式不限，文章、开源项目均可
- 领域不限，Android、iOS、Python 等均可
- 内容等级不限，入门或者深入的都可以，根据成员自身情况自己决定
- 错别字、语句错误尽可能避免
- 文章排版参考 [文案风格指南](https://open.leancloud.cn/copywriting-style-guide.html)
- 最终的标准：认真对待

### 项目规范

- 加入规范：

  移步至：itsCoder weeklyBlog wiki [加入项目](https://github.com/itsCoder/weeklyblog/wiki/加入项目)

- 分支说明
  - master: 主分支
  - phaseX: 每期进行中分支，X 为当期期数，每期结束后合并到 master 分支，合并完成后删除
  - member_id/phaseX: 成员分支，从主仓库 fork 后，每期开始从 phaseX 分支中，切出自己相应的成员分支并进行操作，最后提交 pr 到主仓库 phaseX 分支

- 标签说明

  - **申请加入**：申请加入本项目
  - **第 x 期**：每一期的标签
  - **认领审阅**：每期认领审阅文章的标签
  - **审阅完成**：完成本期审阅
  - **完成**：根据审阅意见修改完毕，完成本期的作业

- 开发规范：

  - 首次参与：

    1. fork 到自己的仓库

    2. 切到最新一期的 phaseX 分支
 
  - 老成员：
    
    1. 从源仓库拉取最新动态

    2. 切到最新一期的 phaseX 分支

    3. 从 phaseX 分支切一个新的 xxx/phaseX 分支，xxx 为成员 id，后面的 X 为期数，如果提交的 pr 中的分支名期数跟当期不相符，直接拒掉

    4. 在自己的 xxx/phasex 分支下进入 phase_X 文件夹，在此文件夹下添加、改动、提交文章，且每个成员只允许在自己当期分支上进行操作

    5. 文章均使用 Markdowm 格式，命名为`id_日期(yyyyMMdd)_title.md`(全部小写，下划线连接),例如：

        `jaeger_20160606_how_to_use_vector_drawable.md` 

    6. 文章完成后 push 到自己仓库成员对应的远程分支，并提 pr 至 phaseX，@ 管理员 加上 **第 X 期** 标签

    8. 在认领相应文章下 @ 管理员 加上 **认领审阅** 标签，基于每次 pr 进行审阅，提出修改或者有疑问的评论，审阅完毕给出评价，@ 管理员 并标上 **审阅完成** 标签

    9. 作者根据审核意见进行修改，修改完成后，@ 管理员 标记上 **完成** 标签，并在 pr 的评论里给出自己博客上的地址，格式如下：

       ```
       [文章标题](文章链接) ([@作者名](作者主页地址，可以为 GitHub 地址))
       ```

    10. 完成之后由负责人合并到 phaseX 分支，每期结束时 phaseX 分支合并到 master 分支

    11. 合并到 master 时应将当期所有的 commit 合并为一个 commit，保持 master 日志清晰

    12. 合并完成后负责人删除该分支，并切一个新的分支开发下一期

  - **每期拉取更新命令参考**
    
    首先查看是否添加源仓库地址
    
    ``` bash
    git remote -v
    ```
    
    如果没有源仓库地址按如下添加，否则跳过此步骤

    ``` bash
    git remote add itscoder "https://github.com/itsCoder/weeklyblog"
    ```
    
    如下操作，以 id 为 jaeger 为例
   
    ``` bash
    git pull itscoder
    git checkout phaseX
    git checkout -b jaeger/phaseX
    ```
    
    在此分支下添加你的文章

    ``` bash 
    git add .
    git commit -m "jaeger commit article of phaseX"
    git push origin jaeger/phaseX
    ```
   
    到 GitHub 提 pr 至 phaseX 分支

- 分支管理规范：

  1. 本地仓库应该添加两个远程仓库的地址，主项目地址和 fork 仓库的地址
  2. 每期的开发分支被合并后，应该 pull 主项目的 phaseX 分支到本地，并 checkout 一个新的分支开发下一期
  3. 开发完后 push 该分支到 fork 仓库并提交 pr 到主项目 phaseX 分支
  4. 提 pr 应该注意几点
     - **分支名与当期期数对应**
     - **只有一个文件改动**
     - **除去新增的 commit 外，git log 应该与 phaseX 分支一致**
  5. **禁止 rename 分支后 rebase 分支！**

- Pull requests 规范

  - 每个 pr 的标题明确本次 pr 主要内容

  - 每次 pr 均提到 phaseX 分支

  - 每期的文章提交标题为 `第 x 期：文章标题 by 你的id` ，例如：

    ```
    第 2 期：框架源码 -- Retrofit 简析学习 by hugo
    ```

    期数使用阿拉伯数字，前后空一格。

- 审阅规范：

  1. 审阅时间为下一期的第一周，时间宽松，需要保证审阅质量
  2. 审阅人员优先认领，认领时在对应 pr 下 @ 管理员 标记上 **认领审阅** 标签，后续再通过其他方式指定，每篇文章保证有人审阅
  3. 文章审阅前先严格检查 pr 提交规范，凡是不符合要求的告知负责人拒掉
  4. 基于 pr 进行审阅，在需要修改或者不理解的地方添加评论
  5. **审阅完成后，从叙述方式、格式规范、改进建议等角度给出审阅评价**

- 发布规范

  1. 文章正文前建议注明本项目的相关信息（不做硬性规定），内容和格式如下

     ```
     >- 文章来源：itsCoder 的 [WeeklyBolg](https://github.com/itsCoder/weeklyblog) 项目
     >- itsCoder 主页：[http://itscoder.com/](http://itscoder.com/)
     >- 作者：[]()
     >- 审阅者：[]()
     ```

  2. 文章完成审阅之后发布到个人博客 ，并将个人博客上的文章地址更新到 pr 对话中，参照开发规范第 9 条

  3. 每期完成后由负责人发布到 [itsCoder 主页](http://itscoder.com/)