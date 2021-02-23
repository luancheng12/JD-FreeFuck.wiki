通知与更新
2021/2/23 13:50 通知
ㅤ修复了定时任务配置不正确的问题，请所有已部署Docker版本的朋友执行下面的更新命令：

docker exec -it jd /bin/bash                                                    #进入容器
bash <(curl -sL https://gitee.com/SuperManito/JD-FreeFuck/raw/main/update.sh)   #执行更新
exit                                                                            #退出容器
前言
由于Docker镜像区分架构不通用，此方法仅可用在基于x86架构的环境，目前已有很多人部署成功。
由于本人没有基于ARM架构的环境，故不提供基于ARM架构环境的部署方法，请使用下面的教程。
基于ARM架构的软路由部署教程：致富经5.0（网站被墙）
注：使用NAS的朋友请在终端执行命令，不要使用图形界面。
部署部分
1. 安装Docker
国内直装：

sudo curl -sSL https://get.daocloud.io/docker | sh 
国外直装：

sudo curl -sSL get.docker.com | sh
注：大部分设备默认自带Docker客户端，如果没有安装请先执行此命令一键安装。

2. 下载镜像
wget https://github.com/SuperManito/JD-FreeFuck/releases/download/evinedeng%2Fjd/gitee.tar.gz
注：此镜像大约需要占用246MB的空闲储存空间。

3. 导入镜像
docker load -i gitee.tar.gz
4. 启动容器
docker run -dit \
-v /opt/jd/scripts:/jd/scripts `# 设置活动脚本的主机挂载目录为/opt/jd/scripts` \
-v /opt/jd/config:/jd/config `# 设置配置文件的主机挂载目录为/opt/jd/config` \
-v /opt/jd/log:/jd/log `# 设置日志的主机挂载目录为/opt/jd/log` \
-p 5678:5678 `# 设置端口映射，格式为 "主机端口:容器端口"，主机端口号可自定义` \
-e ENABLE_HANGUP=true `# 启用挂机功能` \
-e ENABLE_WEB_PANEL=true `# 启用控制面板功能` \
--name jd `# 设置容器名为jd` \
--network bridge `# 设置网络为桥接，直连主机` \
--hostname jd `# 设置主机名为jd` \
--restart always `# 设置容器开机自启` \
evinedeng/jd:gitee
注：如果是旁路由，容器网络类型需使用host模式，将--network bridge参数修改成--network host即可。

5. 一键修复命令
#进入容器
docker exec -it jd /bin/bash
#执行脚本
bash <(curl -sL https://gitee.com/SuperManito/JD-FreeFuck/raw/main/install-docker.sh)
#退出容器
exit
注：此镜像中的很多文件均已失效，需要执行的命令过多，为了方便部署而编写此脚本。

使用与更新
如何进入容器命令：
docker exec -it jd /bin/bash
如何运行一键脚本：
docker exec -it jd bash run-all.sh
注：此一键脚本内容为执行所有活动脚本。

如何执行特定活动脚本：
docker exec -it jd bash jd.sh xxx      # 如果设置了随机延迟并且当时时间不在0-2、30-31、59分内，将随机延迟一定秒数
docker exec -it jd bash jd.sh xxx now  # 无论是否设置了随机延迟，均立即运行
_注：具体所有活动脚本列表可通过命令`docker exec -it jd bash jd.sh`查看，`xxx`为脚本名。_
如何更新活动脚本：
docker exec -it jd bash manual-update.sh
注：不要使用git_pull.sh更新命令，原因是自带脚本更新后同步的定时任务是错误的，使用此脚本会修复Crontab定时配置问题，还会同步run-all.sh一键脚本。

如何查看帮助文档：
docker exec -it jd cat readme.md
如何获取互助码：
#导入脚本
docker exec -it jd wget -P scripts https://gitee.com/SuperManito/JD-FreeFuck/raw/main/format_share_jd_code.js

#使用脚本
docker exec -it jd bash jd.sh format_share_jd_code now
注：这里引用了另一个大佬写的互助码脚本，比 lxk 的好用太多。引用项目链接：qq34347476/quantumult-x

如何导出互助码：
docker exec -it jd bash export_sharecodes.sh
如何启用挂机功能：
docker exec -it jd bash jd.sh hangup
如何手动启用控制面板功能：
docker exec -it jd pm2 start panel/server.js
注：此命令适用于后期使用，在某些环境下当容器重启导致控制面板无法访问提示拒绝连接时可用此命令恢复使用。

如何重置控制面板的用户名和密码：
docker exec -it jd bash jd.sh resetpwd
如何导入并使用第三方活动脚本：
1. 将脚本放置在主机 /opt/jd/scripts 目录下
2. 然后通过命令 docker exec -it jd bash jd.sh xxx now 运行
3. 如果您想将第三方脚本加入到 run-all.sh 一键脚本中可将脚本名改为"jd_"开头即可
注：导入的第三方活动脚本不会随项目本身活动脚本的更新而删除。

如何更新配置文件：
#备份配置文件
docker exec -it jd mv config/config.sh config/config.sh.bak

#替换新的配置文件
docker exec -it jd rm -rf sample/config.sh.sample
docker exec -it jd wget -P sample https://gitee.com/SuperManito/JD-FreeFuck/raw/main/config.sh.sample
docker exec -it jd cp sample/config.sh.sample config/config.sh
 Pages 4
Find a Page…
Home
Docker Install ( Soft Router & NAS & Other Linux )
GetCookies
Windows10 Install WSL Ubuntu
Clone this wiki locally
https://github.com/SuperManito/JD-FreeFuck.wiki.git
© 2021 GitHub, Inc.