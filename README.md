# 基于SpringBoot+Vue的医院后勤保障服务系统设计与开发

**项目编号** `A-076`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-076，基于SpringBoot+Vue的医院后勤保障服务系统设计与开发」。具体材料以回复为准。

## 项目简介

本系统是一个面向医院后勤管理的综合服务平台，旨在实现医院后勤业务的全流程线上化管理。系统涵盖物资管理、设备维护、后勤服务工单、环境管理、数据统计分析等核心功能模块，支持多角色权限管理，实现后勤服务从"被动响应"向"主动服务"的转变。

为管理员提供设备、仪表盘、服务、菜单、角色、部门等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员(admin)**　系统超级管理员，拥有所有权限，管理系统配置、用户、角色、菜单。
- **维修人员(repair_worker)**　负责设备维修工单的处理。
- **医护人员(medical_staff)**　提交后勤服务请求、物资申领、设备报修。
- **角色列表（分页、搜索**　角色名称/状态）。
- 新增角色（角色名称、角色标识、排序、状态、备注）。
- **权限分配**　通过树形控件（Tree）为不同角色勾选对应的菜单访问权限，实现细粒度的 RBAC 权限控制。

#### 核心功能

**用户管理**

- **用户列表（分页、搜索**　用户名/姓名/角色/状态）。
- 新增用户（用户名、密码、姓名、手机号、邮箱、角色、科室、状态）。

新增菜单（菜单名称、父级菜单、路由地址、组件路径、图标、排序、类型、状态）。

**科室管理**

- **科室列表（分页、搜索**　科室名称/状态）。
- 新增科室（科室名称、科室编码、负责人、联系电话、排序、状态、备注）。

**物资分类管理**

- **分类列表（分页、搜索**　分类名称/状态）。
- 新增分类（分类名称、分类编码、排序、状态、备注）。

**物资信息管理**

- **物资列表（分页、搜索**　物资名称/分类/状态）。
- 新增物资（物资名称、物资编码、分类、规格型号、单位、单价、库存数量、预警数量、存放位置、图片、状态、备注）。

- **申领列表（分页、搜索**　申领人/物资名称/状态/日期范围）。

**物资入库管理**

- **入库记录列表（分页、搜索**　物资名称/日期范围）。
- 新增入库记录（物资、数量、供应商、入库日期、经办人、备注）。

**设备信息管理**

- **设备列表（分页、搜索**　设备名称/类型/状态/所属科室）。
- 新增设备（设备名称、设备编码、设备类型、品牌、型号、购入日期、购入价格、所属科室、安装位置、图片、状态、备注）。

**设备报修管理**

- **报修列表（分页、搜索**　设备名称/报修人/状态/日期范围）。
- 提交报修申请（设备、故障描述、故障图片、紧急程度）。
- 维修完成反馈（维修结果、维修费用、更换配件）。

**设备巡检管理**

- **巡检计划列表（分页、搜索**　设备名称/巡检人/状态）。
- 新增巡检计划（设备、巡检周期、巡检人、巡检内容）。
- 巡检记录填写（巡检结果、异常描述、图片）。

**服务工单管理**

- **工单列表（分页、搜索**　工单类型/状态/申请人/日期范围）。
- **提交服务工单（工单类型**　保洁/搬运/配送/安保/其他，描述、位置、紧急程度、图片）。
- 工单评价（满意度评分、评价内容）。

新增区域（区域名称、区域类型、所属楼栋、楼层、面积、负责人、备注）。

**保洁任务管理**

- **保洁任务列表（分页、搜索**　区域/保洁人员/状态）。
- 新增保洁任务（区域、保洁人员、任务内容、计划时间）。

**公告通知模块**

- **公告列表（分页、搜索**　标题/类型/状态）。
- 发布公告（标题、类型、内容、附件、是否置顶）。

工单满意度统计（仪表盘/环形图）。

#### 业务流程与规则

**物资申领审批流程**

医护人员发起物资申领，状态为 pending（待审批）。审批通过（approved），系统自动扣减库存。审批驳回（rejected），流程结束。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/01.jpg)
[![管理员首页看板截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/02.jpg)

[![医护人员首页看板截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/03.jpg)
[![工单列表页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/04.jpg)

[![工单详情与派单页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/05.jpg)
[![物资信息管理页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/06.jpg)

[![物资申领页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/07.jpg)
[![设备信息管理页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/08.jpg)

[![角色权限配置页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/09.jpg)
[![系统整体布局截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-076/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-076」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
