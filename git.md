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

