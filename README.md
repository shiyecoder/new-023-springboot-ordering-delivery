# 基于SpringBoot+Vue的预制菜订购与冷链配送追溯系统

**项目编号** `NEW-023`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-023，基于SpringBoot+Vue的预制菜订购与冷链配送追溯系统」。具体材料以回复为准。

## 项目简介

实现商品批次管理、冷链温控记录、订单配送追溯与召回，消费者扫码可查生产批次与全程温度，B 端客户可批量下单并对账。

预制菜对温控极其敏感，但消费者下单后看不到冷链是否断过。餐饮客户批量采购时，批次、保质期、检验报告分散，一旦出现食品安全问题无法快速召回。

#### 适用角色

- **消费者**　选购、查看批次与温控、评价。
- **餐饮客户**　批量下单、查看对账单、索要检验报告。
- **仓库**　入库登记、拣货、出库温控上传。
- **平台管理员**　商品与批次、召回、温控异常处理。

#### 核心功能

**批次管理**

- **入库登记**　批次号、生产日期、检验报告。
- **先进先出**　出库自动优先临期批次。
- **临期预警**　剩余保质期不足 1/3 时提醒。

**冷链监控**

- **温度采集**　仓库与车辆定时上报。
- **超阈值告警**　连续 3 次超阈值推送负责人。
- **温度曲线**　消费者扫码可查全程曲线。

**追溯与召回**

- **一物一码**　订单绑定批次，扫码可查。
- **一键召回**　按批次查影响订单并批量通知。
- **处理记录**　退货、退款、赔付留痕。

#### 业务流程与规则

**核心业务流程**

供应商送货，仓库按批次入库并录入生产日期与检验报告。冷链车运输过程定时上传温度，超阈值自动告警。消费者下单，系统按先进先出分配批次。拣货出库时记录出库温度与冰袋配置。配送完成，消费者扫码查看批次与温度曲线。出现质量问题时按批次一键召回并通知已购用户。

**关键业务规则**

出库必须先入先出，同批次不得跨保质期出库。温度连续 3 次超出范围触发告警并锁定该批次。召回批次关联的订单必须全部通知到人。检验报告缺失的批次不可入库。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **预制菜商品**　相关记录包括名称、品类、规格、保质期天数、储存温度要求、售价、在售、下架。
- **商品批次**　相关记录包括商品、批次号、生产日期、到期日期、供应商、检验报告文件、库存。
- **冷链温控记录**　相关记录包括批次、入库、仓储、运输、出库、温度、记录时间、设备编号、是否超阈值。
- **订单**　相关记录包括订单号、客户、个人、餐饮、金额、未付、已付、待出库、配送中、已签收、收货地址。
- **订单批次明细**　相关记录包括订单、批次、数量、单价。
- **召回记录**　相关记录包括批次、召回原因、发起时间、影响订单数、是否已通知。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用预制菜商品、商品批次、冷链温控记录定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-023/10.jpg)

### 功能要点

- 批次管理

- 冷链监控

- 追溯与召回

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-023」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
