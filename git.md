# Git使用方法
个人git笔记
## Git基本命令行
1. 通过git init命令把这当前目录变成Git可以管理的仓库：<br/>
![git命令](https://github.com/littlelittleboy1/person-note/blob/master/buhuo.jpg)<br/>
`$ git init`<br/>
`Initialized empty Git repository in G:/git k/.git/`<br/>
如果你没有看到.git目录，那是因为这个目录默认是隐藏的，用ls -ah命令就可以看见。
2. 提交一个文件到git仓库：
第一步，用命令git add告诉Git，把文件添加到仓库：<br/>
![gitadd](https://github.com/littlelittleboy1/person-note/blob/master/gitadd.jpg)<br/>
`$ git add readme.txt`<br/>
第二步，用命令git commit告诉Git，把文件提交到仓库：<br/>
![gitcommit](https://github.com/littlelittleboy1/person-note/blob/master/gitcommit.jpg)<br/>
`$ git commit -m "wrote a readme file"`<br/>
`[master (root-commit) cb926e7] wrote a readme file`<br/>
 `1 file changed, 2 insertions(+)`<br/>
 `create mode 100644 readme.txt`<br/>
3. git status命令可以让我们时刻掌握仓库当前的状态，上面的命令告诉我们，readme.txt被修改过了，但还没有准备提交的修改。<br/>
![gitstatus](https://github.com/littlelittleboy1/person-note/blob/master/gitstatus.jpg)<br/>
`$ git status`
`On branch master`
`Your branch is up to date with 'origin/master'.`

`Changes to be committed:`
  `(use "git reset HEAD <file>..." to unstage)`

        `modified:   README.md`
4. 虽然Git告诉我们readme.txt被修改了，但如果能看看具体修改了什么内容，自然是很好的。比如你休假两周从国外回来，第一天上班时，已经记不清上次怎么修改的readme.txt，所以，需要用git diff这个命令看看：<br/>
![gitdiff](https://github.com/littlelittleboy1/person-note/blob/master/gitdiff.jpg)<br/>
`$ git diff README.md`<br/>
`diff --git a/README.md b/README.md`<br/>
`index 274c005..bd41cba 100644`<br/>
`--- a/README.md`<br/>
`+++ b/README.md`<br/>
`@@ -1 +1 @@`<br/>
`-1234`<br/>
`\ No newline at end of file`<br/>
`+12345`<br/>
`\ No newline at end of file`<br/>
5. 当然了，在实际工作中，我们脑子里怎么可能记得一个几千行的文件每次都改了什么内容，不然要版本控制系统干什么。版本控制系统肯定有某个命令可以告诉我们历史记录，在Git中，我们用git log命令查看：<br/>
![gitlog](https://github.com/littlelittleboy1/person-note/blob/master/gitlog.jpg)<br/>


