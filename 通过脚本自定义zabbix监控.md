# 准备监控页面，可按如下格式返回数据：

`online_1min:53`

`online_5min:53`


# 准备zabbix数据处理脚本

`#!/bin/bash`
`############################################################`
`# $Name:         online_user_monitor.sh`
`# $Version:      v1.0`
`# $Function:     zabbix plugins`
`# $Author:       .........`
`# $organization: http://......../`
`# $Create Date:  20170822`
`# $Description:  ..........`
`############################################################`
`online_user_monitor(){`
      `case  in`
        `ettonline_1m)`
            `curl -s http://................../onlinelist1m_mon.jsp |grep '^online_1min:' |awk '{print $NF}'`
            `;;`
        `esac `
`}`
 
`online_user_monitor `


# 配置zabbix，添加监控项


