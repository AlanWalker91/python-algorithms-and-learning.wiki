<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Git 常用命令详解</h1>
<blockquote>
<p>整理日期：2026-04-07</p>
</blockquote>
<hr>
<h2>目录</h2>
<ol>
<li><a href="https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#1-%E5%88%9D%E5%A7%8B%E5%8C%96%E4%B8%8E%E9%85%8D%E7%BD%AE">初始化与配置</a></li>
<li><a href="https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#2-%E6%96%87%E4%BB%B6%E6%93%8D%E4%BD%9C">文件操作</a></li>
<li><a href="https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#3-%E6%8F%90%E4%BA%A4">提交</a></li>
<li><a href="https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#4-%E5%88%86%E6%94%AF%E7%AE%A1%E7%90%86">分支管理</a></li>
<li><a href="https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#5-%E5%90%88%E5%B9%B6%E4%B8%8E%E5%8F%98%E5%9F%BA">合并与变基</a></li>
<li><a href="https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#6-%E8%BF%9C%E7%A8%8B%E6%93%8D%E4%BD%9C">远程操作</a></li>
<li><a href="https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#7-%E6%9F%A5%E7%9C%8B%E5%8E%86%E5%8F%B2">查看历史</a></li>
<li><a href="https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#8-%E6%92%A4%E9%94%80%E4%B8%8E%E5%9B%9E%E9%80%80">撤销与回退</a></li>
<li><a href="https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#9-%E5%82%A8%E8%97%8Fstash">储藏（Stash）</a></li>
<li><a href="https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#10-%E6%A0%87%E7%AD%BE">标签</a></li>
<li><a href="https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#11-%E5%85%B6%E4%BB%96%E5%AE%9E%E7%94%A8%E5%91%BD%E4%BB%A4">其他实用命令</a></li>
<li><a href="https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#12-%E5%B8%B8%E7%94%A8%E5%9C%BA%E6%99%AF%E9%80%9F%E6%9F%A5">常用场景速查</a></li>
</ol>
<hr>
<h2>1. 初始化与配置</h2>
<pre><code class="language-bash">git init                                        # 初始化本地仓库
git clone &lt;url&gt;                                 # 克隆远程仓库
git clone &lt;url&gt; &lt;dir&gt;                           # 克隆到指定目录

git config --global user.name "Name"            # 设置全局用户名
git config --global user.email "email@example.com"  # 设置全局邮箱
git config --list                               # 查看所有配置
</code></pre>
<hr>
<h2>2. 文件操作</h2>
<pre><code class="language-bash">git status                        # 查看工作区状态
git add &lt;file&gt;                    # 添加指定文件到暂存区
git add .                         # 添加所有修改到暂存区
git add -p                        # 交互式选择部分修改添加

git rm &lt;file&gt;                     # 删除文件并记录
git rm --cached &lt;file&gt;            # 从暂存区移除（保留本地文件）
git mv &lt;old&gt; &lt;new&gt;                # 重命名文件
</code></pre>
<hr>
<h2>3. 提交</h2>
<pre><code class="language-bash">git commit -m "message"           # 提交暂存区内容
git commit -am "message"          # 跳过 add，直接提交已追踪文件
git commit --amend                # 修改最后一次提交（message 或内容）
</code></pre>
<hr>
<h2>4. 分支管理</h2>
<pre><code class="language-bash">git branch                        # 查看本地分支
git branch -a                     # 查看所有分支（含远程）
git branch &lt;name&gt;                 # 创建分支
git branch -d &lt;name&gt;              # 删除分支（已合并）
git branch -D &lt;name&gt;              # 强制删除分支

git checkout &lt;branch&gt;             # 切换分支
git checkout -b &lt;branch&gt;          # 创建并切换分支
git switch &lt;branch&gt;               # 切换分支（新语法）
git switch -c &lt;branch&gt;            # 创建并切换（新语法）
</code></pre>
<hr>
<h2>5. 合并与变基</h2>
<pre><code class="language-bash">git merge &lt;branch&gt;                # 合并指定分支到当前分支
git merge --no-ff &lt;branch&gt;        # 禁用快进合并，保留合并记录
git merge --squash &lt;branch&gt;       # 将分支所有提交压缩为一个

git rebase &lt;branch&gt;               # 变基到指定分支
git rebase -i HEAD~3              # 交互式变基（合并/修改最近3个提交）
git rebase --abort                # 取消变基
git rebase --continue             # 解决冲突后继续变基
</code></pre>
<hr>
<h2>6. 远程操作</h2>
<pre><code class="language-bash">git remote -v                     # 查看远程仓库
git remote add origin &lt;url&gt;       # 添加远程仓库
git remote remove &lt;name&gt;          # 删除远程仓库
git remote rename &lt;old&gt; &lt;new&gt;     # 重命名远程仓库

git fetch                         # 拉取远程更新（不合并）
git fetch origin &lt;branch&gt;         # 拉取指定远程分支

git pull                          # fetch + merge
git pull --rebase                 # fetch + rebase（更整洁）

git push origin &lt;branch&gt;          # 推送到远程分支
git push -u origin &lt;branch&gt;       # 推送并设置上游跟踪
git push --force-with-lease       # 安全强推（推荐替代 -f）
git push origin --delete &lt;branch&gt; # 删除远程分支
</code></pre>
<hr>
<h2>7. 查看历史</h2>
<pre><code class="language-bash">git log                           # 查看提交历史
git log --oneline --graph         # 图形化简洁显示
git log -p &lt;file&gt;                 # 查看某文件的修改历史
git log --author="name"           # 过滤作者
git log --since="2024-01-01"      # 按时间过滤

git diff                          # 工作区 vs 暂存区
git diff --staged                 # 暂存区 vs 最新提交
git diff &lt;branch1&gt; &lt;branch2&gt;      # 两分支对比

git show &lt;commit&gt;                 # 查看某次提交详情
git blame &lt;file&gt;                  # 查看文件每行的提交者
</code></pre>
<hr>
<h2>8. 撤销与回退</h2>
<pre><code class="language-bash">git restore &lt;file&gt;                # 撤销工作区修改（新语法）
git restore --staged &lt;file&gt;       # 取消暂存

git reset HEAD &lt;file&gt;             # 取消暂存（旧语法）
git reset --soft HEAD~1           # 回退1个提交，保留暂存区
git reset --mixed HEAD~1          # 回退1个提交，保留工作区（默认）
git reset --hard HEAD~1           # 回退1个提交，彻底丢弃

git revert &lt;commit&gt;               # 创建新提交来撤销某次提交（安全）
</code></pre>
<hr>
<h2>9. 储藏（Stash）</h2>
<pre><code class="language-bash">git stash                         # 储藏当前修改
git stash push -m "描述"          # 储藏并命名
git stash list                    # 查看储藏列表
git stash pop                     # 恢复最近储藏并删除
git stash apply stash@{1}         # 恢复指定储藏（不删除）
git stash drop stash@{0}          # 删除指定储藏
git stash clear                   # 清空所有储藏
</code></pre>
<hr>
<h2>10. 标签</h2>
<pre><code class="language-bash">git tag                           # 查看所有标签
git tag v1.0.0                    # 创建轻量标签
git tag -a v1.0.0 -m "release"    # 创建附注标签
git push origin v1.0.0            # 推送标签到远程
git push origin --tags            # 推送所有标签
git tag -d v1.0.0                 # 删除本地标签
</code></pre>
<hr>
<h2>11. 其他实用命令</h2>
<pre><code class="language-bash">git cherry-pick &lt;commit&gt;          # 将某个提交应用到当前分支
git bisect start                  # 二分查找引入 bug 的提交
git shortlog -sn                  # 统计各作者提交次数
git clean -fd                     # 删除未追踪的文件和目录
git reflog                        # 查看所有操作历史（救命稻草）
</code></pre>
<hr>
<h2>12. 常用场景速查</h2>

场景 | 命令
-- | --
撤销未 push 的最后一次提交 | git reset --soft HEAD~1
找回误删的提交 | git reflog → git checkout <hash>
同步主分支最新代码 | git pull --rebase origin main
清理已合并的本地分支 | git branch --merged \| xargs git branch -d
查看某文件是谁改的 | git blame <file>
临时保存工作区修改 | git stash
将某分支的一个提交合入当前分支 | git cherry-pick <commit>
修改最后一次提交信息 | git commit --amend
查看两分支的差异 | git diff <branch1> <branch2>
强制推送（安全方式） | git push --force-with-lease


<hr>
<blockquote>
<p><strong>提示：</strong> <code>git help &lt;command&gt;</code> 可查看任意命令的详细文档，例如 <code>git help rebase</code>。</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># Git 常用命令详解

> 整理日期：2026-04-07

---

## 目录

1. [[初始化与配置](https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#1-%E5%88%9D%E5%A7%8B%E5%8C%96%E4%B8%8E%E9%85%8D%E7%BD%AE)](#1-初始化与配置)
2. [[文件操作](https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#2-%E6%96%87%E4%BB%B6%E6%93%8D%E4%BD%9C)](#2-文件操作)
3. [[提交](https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#3-%E6%8F%90%E4%BA%A4)](#3-提交)
4. [[分支管理](https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#4-%E5%88%86%E6%94%AF%E7%AE%A1%E7%90%86)](#4-分支管理)
5. [[合并与变基](https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#5-%E5%90%88%E5%B9%B6%E4%B8%8E%E5%8F%98%E5%9F%BA)](#5-合并与变基)
6. [[远程操作](https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#6-%E8%BF%9C%E7%A8%8B%E6%93%8D%E4%BD%9C)](#6-远程操作)
7. [[查看历史](https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#7-%E6%9F%A5%E7%9C%8B%E5%8E%86%E5%8F%B2)](#7-查看历史)
8. [[撤销与回退](https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#8-%E6%92%A4%E9%94%80%E4%B8%8E%E5%9B%9E%E9%80%80)](#8-撤销与回退)
9. [[储藏（Stash）](https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#9-%E5%82%A8%E8%97%8Fstash)](#9-储藏stash)
10. [[标签](https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#10-%E6%A0%87%E7%AD%BE)](#10-标签)
11. [[其他实用命令](https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#11-%E5%85%B6%E4%BB%96%E5%AE%9E%E7%94%A8%E5%91%BD%E4%BB%A4)](#11-其他实用命令)
12. [[常用场景速查](https://claude.ai/chat/a439046b-cd6d-4191-adf6-7fb2d52a877b#12-%E5%B8%B8%E7%94%A8%E5%9C%BA%E6%99%AF%E9%80%9F%E6%9F%A5)](#12-常用场景速查)

---

## 1. 初始化与配置

```bash
git init                                        # 初始化本地仓库
git clone <url>                                 # 克隆远程仓库
git clone <url> <dir>                           # 克隆到指定目录

git config --global user.name "Name"            # 设置全局用户名
git config --global user.email "email@example.com"  # 设置全局邮箱
git config --list                               # 查看所有配置
```

---

## 2. 文件操作

```bash
git status                        # 查看工作区状态
git add <file>                    # 添加指定文件到暂存区
git add .                         # 添加所有修改到暂存区
git add -p                        # 交互式选择部分修改添加

git rm <file>                     # 删除文件并记录
git rm --cached <file>            # 从暂存区移除（保留本地文件）
git mv <old> <new>                # 重命名文件
```

---

## 3. 提交

```bash
git commit -m "message"           # 提交暂存区内容
git commit -am "message"          # 跳过 add，直接提交已追踪文件
git commit --amend                # 修改最后一次提交（message 或内容）
```

---

## 4. 分支管理

```bash
git branch                        # 查看本地分支
git branch -a                     # 查看所有分支（含远程）
git branch <name>                 # 创建分支
git branch -d <name>              # 删除分支（已合并）
git branch -D <name>              # 强制删除分支

git checkout <branch>             # 切换分支
git checkout -b <branch>          # 创建并切换分支
git switch <branch>               # 切换分支（新语法）
git switch -c <branch>            # 创建并切换（新语法）
```

---

## 5. 合并与变基

```bash
git merge <branch>                # 合并指定分支到当前分支
git merge --no-ff <branch>        # 禁用快进合并，保留合并记录
git merge --squash <branch>       # 将分支所有提交压缩为一个

git rebase <branch>               # 变基到指定分支
git rebase -i HEAD~3              # 交互式变基（合并/修改最近3个提交）
git rebase --abort                # 取消变基
git rebase --continue             # 解决冲突后继续变基
```

---

## 6. 远程操作

```bash
git remote -v                     # 查看远程仓库
git remote add origin <url>       # 添加远程仓库
git remote remove <name>          # 删除远程仓库
git remote rename <old> <new>     # 重命名远程仓库

git fetch                         # 拉取远程更新（不合并）
git fetch origin <branch>         # 拉取指定远程分支

git pull                          # fetch + merge
git pull --rebase                 # fetch + rebase（更整洁）

git push origin <branch>          # 推送到远程分支
git push -u origin <branch>       # 推送并设置上游跟踪
git push --force-with-lease       # 安全强推（推荐替代 -f）
git push origin --delete <branch> # 删除远程分支
```

---

## 7. 查看历史

```bash
git log                           # 查看提交历史
git log --oneline --graph         # 图形化简洁显示
git log -p <file>                 # 查看某文件的修改历史
git log --author="name"           # 过滤作者
git log --since="2024-01-01"      # 按时间过滤

git diff                          # 工作区 vs 暂存区
git diff --staged                 # 暂存区 vs 最新提交
git diff <branch1> <branch2>      # 两分支对比

git show <commit>                 # 查看某次提交详情
git blame <file>                  # 查看文件每行的提交者
```

---

## 8. 撤销与回退

```bash
git restore <file>                # 撤销工作区修改（新语法）
git restore --staged <file>       # 取消暂存

git reset HEAD <file>             # 取消暂存（旧语法）
git reset --soft HEAD~1           # 回退1个提交，保留暂存区
git reset --mixed HEAD~1          # 回退1个提交，保留工作区（默认）
git reset --hard HEAD~1           # 回退1个提交，彻底丢弃

git revert <commit>               # 创建新提交来撤销某次提交（安全）
```

---

## 9. 储藏（Stash）

```bash
git stash                         # 储藏当前修改
git stash push -m "描述"          # 储藏并命名
git stash list                    # 查看储藏列表
git stash pop                     # 恢复最近储藏并删除
git stash apply stash@{1}         # 恢复指定储藏（不删除）
git stash drop stash@{0}          # 删除指定储藏
git stash clear                   # 清空所有储藏
```

---

## 10. 标签

```bash
git tag                           # 查看所有标签
git tag v1.0.0                    # 创建轻量标签
git tag -a v1.0.0 -m "release"    # 创建附注标签
git push origin v1.0.0            # 推送标签到远程
git push origin --tags            # 推送所有标签
git tag -d v1.0.0                 # 删除本地标签
```

---

## 11. 其他实用命令

```bash
git cherry-pick <commit>          # 将某个提交应用到当前分支
git bisect start                  # 二分查找引入 bug 的提交
git shortlog -sn                  # 统计各作者提交次数
git clean -fd                     # 删除未追踪的文件和目录
git reflog                        # 查看所有操作历史（救命稻草）
```

---

## 12. 常用场景速查

| 场景 | 命令 |
|------|------|
| 撤销未 push 的最后一次提交 | `git reset --soft HEAD~1` |
| 找回误删的提交 | `git reflog` → `git checkout <hash>` |
| 同步主分支最新代码 | `git pull --rebase origin main` |
| 清理已合并的本地分支 | `git branch --merged \| xargs git branch -d` |
| 查看某文件是谁改的 | `git blame <file>` |
| 临时保存工作区修改 | `git stash` |
| 将某分支的一个提交合入当前分支 | `git cherry-pick <commit>` |
| 修改最后一次提交信息 | `git commit --amend` |
| 查看两分支的差异 | `git diff <branch1> <branch2>` |
| 强制推送（安全方式） | `git push --force-with-lease` |

---

> **提示：** `git help <command>` 可查看任意命令的详细文档，例如 `git help rebase`。