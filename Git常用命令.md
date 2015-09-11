### 查看Git URL

`$ git remote  -v`

### 获取远程更新

`$ git pull`

`$ git fetch`

`$ git fetch origin tag <tag>`

### 查看远程分支

`$ git branch -a`

### 查看本地分支

`$ git branch`

### 创建本地分支

`$ git branch develop`

### 推送本地分支/Tag

`$ git push origin develop`

`$ git push --tags`

### 切换分支/Tag

`$ git checkout develop`

`$ git checkout tag release-1.0`

### 删除远程分支/Tag

方法1. 删除分支/Tag

`$ git push origin --delete <branch>`

`$ git push origin --delete tag <tag>`

方法2. 推送空分支/Tag

`$ git push origin :<branch>`

Tag：

`$ git tag -d <tag>`

`$ git push origin :refs/tags/<tag>`


### 删除本地分支

`$ git remote prune origin`

`$ git fetch -p`

### 重命名本地分支：

`$ git branch -m name newname`

