# 体检预约与报告领取管理系统

**项目编号** `035`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 035，体检预约与报告领取管理系统」。具体材料以回复为准。

## 项目简介

系统面向体检中心的套餐展示、个人/团体预约、时段容量、线下缴费登记、到检、项目执行、漏检补检、报告归档、领取和回访。系统不自动解读检查结果，报告作为授权文件管理。

#### 适用角色

- **体检用户**　查看套餐、预约、改期、填写基本问卷、查看进度和领取报告。
- **企业联络员**　建立团检批次、导入名单、分配套餐和查看集合统计。
- **前台工作人员**　审核预约、登记收费、到检、补打指引单和报告交付。
- **体检管理员**　维护套餐、项目、时段容量、团检、报告和统计。

#### 核心功能

- **套餐管理**　套餐项目、适用人群、原价、优惠价、上架期、封面和预约说明。
- **时段容量**　按日期和上午配置个人、团体名额和各项目最大接待量。
- **团检管理**　建立企业、批次、日期范围、套餐、名额，通过 Excel 导入人员并返回错误行。
- **线下缴费**　登记应收、减免、实收、方式、凭证和退费，不接入线上支付。
- **到检签到**　前台核验预约码、生成指引单，记录各项目待检、已检、放弃或需补检。
- **报告领取**　支持本人授权下载、现场领取和委托代领登记，记录领取人和时间。

体检预约与报告列表默认按“待本人处理优先、更新时间倒序”排列，并提供全部、待办、处理中、已完成和异常等快捷标签。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统依据各检查科室容量、套餐项目组合、当前时段预约量和预计检查时长计算拥挤度，给用户推荐等待更短的可预约时段。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **到检执行台**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **报告领取中心**　单独呈现“体检时段拥挤度推荐”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

同一人在同一时段不得重复预约，容量锁定超时未确认时释放。报告新版本上传后原版本仅管理员可查，用户只看最新有效版。团检联络员只能查看到检与完成统计，不可下载个人体检报告。

- **主流程**　套餐选择→预约锁号→到检登记→项目检查→总检审核→报告领取。

#### 系统设计

**技术与隐私要求**

身份证明、线下缴费凭证和体检报告使用上传组件与授权下载。报告文件不暴露真实路径，下载需二次身份校验并记录日志。

#### 可演示的业务场景

**统计与验收**

统计套餐销量台账、时段容量利用、到检率、项目漏检、补检完成率、报告时效和领取方式。验收覆盖容量锁定、改期释放、团检导入、线下缴费、到检、漏检补检、报告版本、代领和隐私权限。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/035/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 035」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
