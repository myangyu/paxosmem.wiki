# 介绍
   基于内存key-value的存储服务， 支持多节点备份容灾
# 特点
   强一致性

   高可用性

   高性能

# 使用

    1. 下载21.1. 1.   源码
   
    2 编译
      make install
    3 分别启动服务
      ./server 12001 2 12000 12002
      ./server 12002 3 12001 12000
      ./server 12000 1 12001 12002
    4 等待同步完成
    5 客户端链接
      ./client
    6 执行操作
     set 【key】 【value】
# 支持类型 

    字符串

# 协议
##    proposer角色

###    prepare过程

     发送prepare id
###    commit过程

     发送commit id value
   

##    acceptor角色

###    收到prepare请求根据情况返回

     NULL(还未接受过prepare请求)

     propose propose_id （接受过较小propose的请求）

     deny_p （接受过的propose id大于本次请求的情况）


###    commit过程

     accepted（提议被接受）

     deny_c （提议被拒绝）




