# Git 常用命令

## 1. 常用命令

- 项目常用流程

```shell
# 拉取最新版本到本地
git pull 仓库远程地址 项目文件名
# 
```

| 命令                             | 功能                     |
| -------------------------------- | ------------------------ |
| git status                       | 查看git状态              |
| git add text.txt                 | 添加文件到暂存区         |
| git rm --cached <file>           | 从暂存区中移除文件       |
| git commit -m "版本名字" <file>  | 将暂存区文件提交到本地库 |
| git reflog                       | 查看精简日志版本信息     |
| git log                          | 查看详细日志版本信息     |
| git reset --hard  版本头7位      | 版本穿梭                 |
| git push 仓库远程地址 项目文件名 | 将文档上传到远端库       |
| git pull 仓库远程地址 项目文件名 | 将远端库的代码拉到本地   |
| git clone 仓库远程地址4          | 克隆远端库代码到本地     |

## 2. 初始化命令

### （1）基本信息查看

```bash
# 查看版本
git --version
# 查看git状态
git status
# 查看精简日志版本信息
git reflog
# 查看详细日志版本信息
git log
# 
```



### （2）初始化配置

```bash
# 设置用户名
git config --global user.name "userName"
# 设置用户邮箱
git config --global user.email damu@example.com 
# 查看上述信息
git config --list
```

### （3）初始化仓库

```bash
git init
```



## 3. 文件命令

### C (新增文件)

```bash
# 在工作目录中修改文件
git status
git add ./
git commit -m "msg"   
```



### U (修改文件)

```bash
# 在工作目录中修改文件
git status
git add ./
git commit -m "msg"   
```



### D (删除 & 重命名)

```bash
# 删除文件  
git rm "filePath"     
git status            
git commit -m "msg"     
```

```bash
#  重命名
git mv "oldFileName" "newFileName"
git status
git commit -m "msg"
```



### R (查询文件)

```bash
# 查看工作目录中文件的状态(已跟踪(已提交 已暂存 已修改) 未跟踪)
git  status

# 查看未暂存的修改
git  diff     

# 查看未提交的暂存
git  diff --cache 

# 查看提交记录 查看日志
git  log --oneline 
```




## 4.  分支命令

> - 分支的本质其实就是一个提交对象!!!
> - **HEAD: **是一个指针 它默认指向master分支 切换分支时其实就是让HEAD指向不同的分支,每次有新的提交时 HEAD都会带着当前指向的分支 一起往前移动



#### 创建分支

```bash
# 创建分支 在当前提交对象上创建新的分支
git branch name 

# 创建分支 在指定的提交对象上创建新的分支
git branch name commithash
```



#### 查看分支

```bash
# 查看整个项目的分支图 
git  log --oneline --decorate --graph --all  

# 查看分支列表
git branch 
# 查看分支指向的最新的提交文件
git branch -v

# 查看 合并到当前分支的分支列表 一旦出现在这个列表中 就应该删除
git branch --merged
# 查看 没有合并到当前分支的分支列表 一旦出现在这个列表中 就应该观察一下是否需要合并
git branch --no-merged
```



#### 切换分支

> **在切换的时候 一定要保证当前分支是干净的!!!**
>
> - 允许切换分支: 
>   - 分支上所有的内容处于 已提交状态
>   - (避免)分支上的内容是初始化创建 处于未跟踪状态
>   - (避免)分支上的内容是初始化创建 第一次处于已暂存状态
> - 不允许切分支:
>   - 分支上所有的内容处于 *已修改状态*  或 第二次以后的*已暂存状态*  

```bash
#  切换分支
git checkout name 
# 创建&切换分支
git checkout -b branchname
```



#### 删除分支

```bash
# 删除空的分支 删除已经被合并的分支
git branch -d branchname 
# 强制删除分支 
git branch -D branchname 
```



#### 合并分支

```bash
# 合并分支
git merge branchname
```



#### 跟踪远程分支

```shell
本地没有分支
    git checkout --track 远程跟踪分支(remote/分支名)
本地已经创建了分支
    git branch -u 远程跟踪分支(remote/分支名)
```





#### 重置分支内容

```shell
git reset --soft commithash    ---> 用commithash的内容重置HEAD内容
git reset [--mixed] commithash ---> 用commithash的内容重置HEAD内容 重置暂存区
git reset --hard commithash    ---> 用commithash的内容重置HEAD内容 重置暂存区 重置工作目录
```



#### 撤销修改

```shell
#撤销工作目录的修改
git checkout -- filename

#撤销暂存区的修改	 
git reset HEAD  filename

# 撤销提交		    
git commit --amend
```



## 5. 对象命令



#### （1）git 对象

```bash
# 生成一个key(hash值):val(压缩后的文件内容)键值对到.git/objects
git hash-object -w fileUrl 
```

#### （2）tree 对象

```bash
# 往暂存区添加一条记录(让git对象 对应 上文件名)存到.git/index
git update-index --add --cacheinfo 100644 hash test.txt 

# 生成树对象存到.git/objects
git write-tree
```

#### （3）commit 对象

```bash
#  生成一个提交对象存到.git/objects
echo 'first commit' | git commit-tree treehash 
```

#### （4）查询对象

```bash
#  拿对应对象的内容
git cat-file -p hash 

#  拿对应对象的类型
git cat-file -t hash    
```

#### （5）查看暂存区

```bas
git ls-files -s
```





## 6. 远程仓库命令

#### （1）登录到github

```bash
# 添加远程仓库别名（origin 只是习惯命名，可自定义）
git remote add origin https://github.com/用户名/仓库名.git

# 查看远程仓库配置
git remote -v

# 修改远程仓库地址
git remote set-url origin 新地址
```



#### （2）拉取文件到本地

```bash
# 方式一：从远程仓库拉取（需要先关联远程仓库）
git pull origin master

# 方式二：单独拉取远程分支到本地分支
git fetch origin dev:dev

# 拉取后合并（简写）
git pull = git fetch + git merge
```



#### （3）上传文件到本地

```bash
# 添加文件到暂存区
git add .

# 提交到本地仓库
git commit -m "提交描述"

# 推送到远程仓库（首次推送需设置上游分支）
git push -u origin master

# 后续推送直接
git push
```



#### （4）克隆文件到本地

```bash
# 克隆远程仓库到本地（完整克隆整个仓库）
git clone https://github.com/用户名/仓库名.git

# 指定克隆后的文件夹名称
git clone https://github.com/用户名/仓库名.git 文件夹名

# 克隆远程仓库的指定分支
git clone -b dev https://github.com/用户名/仓库名.git
```