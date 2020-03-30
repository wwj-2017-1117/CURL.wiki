
linux 性能分析工具

iostat 是查看Linux系统io是否存在瓶颈顶好用的一个命令.

iostat -cmxt 2   // 每隔 2 秒显示一次
-c 参数，可以用来显示部分cpu状态信息
-k 参数，KB为单位,
-m 参数，MB为单位,
-x 参数，输出更多详细信息
-t 参数，每次显示结果的时间间隔(单位秒)

linux 性能监控命令汇总:
sar 命令(System Activity Reporter 系统活动情况报告)
iostat 命令
nmon 命令
free 命令
vmstat 命令
vmstat 是 Virtual Meomory Statistics（虚拟内存统计）的缩写，可对操作系统的虚拟内存、进程、CPU活动进行监控。
    delay：刷新时间间隔。如果不指定，只显示一条结果。
    count：刷新次数。如果不指定刷新次数，但指定了刷新时间间隔，这时刷新次数为无穷。
    # vmstat 2 10 ， 每隔2 秒刷新1次 ，共 刷新10次
    
TPS是一个表达系统处理能力的性能指标，每秒处理的消息数(Transaction Per Second)


Linux下使用NMON监控、分析系统性能 

1.下载nmon命令tar包
关于nmon的介绍见官网：http://nmon.sourceforge.net/pmwiki.php?n=Main.HomePage

2.解压
tar -zxvf nmon16d_x86.tar.gz

3.采集数据：
nmon -s10 -c60 -f -m /home/
参数解释：
-s10 每10秒采集一次数据。
-c60 采集60次，即为采集十分钟(60s×10次)的数据。
-f 生成的数据文件名中包含文件创建的时间。
-m 生成的数据文件的存放目录。


4.解析数据,生成报表：
下载 nmon analyser (生成性能报告的免费工具)：
https://www.ibm.com/developerworks/community/wikis/home?lang=en#!/wiki/Power%20Systems/page/nmon_analyser
这个nmon解析器(analyser)是个Excel , 可将*.nmon的文件解析成excel文件。
