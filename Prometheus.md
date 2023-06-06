# 概述
* 本文旨在定义符合科探云监控的技术规范

# 通用规范 

* 指标命名规范：`实体_动作_度量`，比如 `http_requests_total `。具体参考[官方文档](https://prometheus.io/docs/practices/naming/) 
* 对于所有指标，如果可以区分租户，使用 `tenant` 标签，内容为租户编码 
* 对于所有指标，各 `pod` 独立统计，无需考虑跨节点统计 
* 对于 `counter` 类指标，重启不需要考虑持久化记录，可清零重新统计
* 端口：`9090` ，端点：`/actuator/prometheus` 
* 数据库连接池、JVM等指标，无需额外统计，由 springboot actuator 默认提供 

# 通用指标

## 指标：版本
* 名称：`version`
* 类型：`gauge`，值无意义，可使用常量 `零`
* 标签：`id`
* 举例：
```shell
# HELP 版本号
# TYPE version gauge
version{id="20230323"} 0.0
```

## 指标：计数类 
* 类型：`counter`，记录事件次数，重启后清零 
* 举例：[提醒服务](https://github.com/infoplus/docs/wiki/NotificationAPI) 报错
```shell
# HELP 提醒服务报错次数
# TYPE notification_api_invoked_total counter
notification_api_invoked_total{channel="sms", result="success", tenant="t1", } 1.0
notification_api_invoked_total{channel="sms", result="exception", tenant="t1", } 2.0
```

## 指标：测量类 
* 类型 `gauge`，记录访问时度量 
* 举例：身份平台三元组记数 
```shell
# HELP 身份平台三元组记数 
# TYPE triple_count gauge
triple_count{kind="user", tenant="t1", } 1000.0
triple_count{kind="dept", tenant="t1", } 50.0
```

# 具体指标
| 模块 | 指标 | 类型 | 标签 | 
|------|-----|------|-----|
| infoplus | messenger_invoked_total | counter | `endpoint` `event` `result` |
| infoplus | background_tasks_total | counter | `kind` `result` | 
| infoplus | license_remaining_days | gauge | `tenant` | 
| infoplus | triple_count | gauge | `kind` |
| iga | triple_tasks_total | counter | `upstream` |
| iga | triple_count | gauge | `kind` |
| iga | triple_added_total | counter | `kind` `upstream` |
| iga | triple_updated_total | counter | `kind` `upstream` |
| iga | triple_deleted_total | counter | `kind` `upstream` |
| notification | notification_api_invoked_total | counter | `channel` `type` `result` |
| etl | tasks_executed_total | counter | `result` |

## infoplus:background_tasks_total
* 流程平台后台任务运行次数 
* kind: `notification` `triple_remote` `triple_memory` `databinding`
* result: `success` `skip` `exception`

## iga:triple_tasks_total 
* 身份治理任务运行次数
* result: `success` `skip` `exception`