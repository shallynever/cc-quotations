# 2026-05-13

## cc-quotations

我有一个想法，当前AI发展趋势，在日常工作&生活中，我们会越来越多的使用AI帮助我们解决工作和生活中遇到的问题，但是AI在帮我们解决问题的时候，只是告诉我们应该怎么做，或者帮我写好解决方案，但是并没有输出AI是怎么想的。我想让AI先输出他是怎么想的，然后再告诉我如何解决问题。只有这样我才可以解决问题的同时，学会跟多的解决问题的方法论，提升自己的认知，发散思维。因此我想创建一个项目，记录我们在使用AI过程中的每种场景的信息。我现在能想到包括但不限于：
1、大脑闪现的idea，我想跟AI探讨
2、我是程序员，工作过程中遇到的问题，让AI帮我解决


我想记录的包括但不限于
1、我对不同问题给模型设置的角色，比如：在解决技术问题，我会说你是一个Java资深专家。
2、在解决问题给模型提供的不一样的视角，比如：在是SKILL优化时告诉AI要站在大模型的视角去审视SKILL进行优化
3、针对一个问题解决过程总结的方法论



我在AI Coding和解决工作问题的过程中，脑袋里有一些想法和问题想跟你聊聊。我们先只聊各自的观点和想法，不实施任何具体事项。

想法1：
AI是否可以帮我总结归纳，我在使用AI解决问题时与AI一起排查问题的流程和排查思路，将其抽象成一个针对特定场景的问题排查解决标准流程

想法2：
有时候在跟AI聊的过程中会启发我的思维，突然我也能说出一些平时自己想不到的视角、方法和点子，我希望AI能把这些沉淀下来

想法3：
当前AI发展趋势，在日常工作&生活中，我们会越来越多的使用AI帮助我们解决工作和生活中遇到的问题，但是AI在帮我们解决问题的时候，只是告诉我们应该怎么做，或者帮我写好解决方案，但是并没有输出AI是怎么想的。我想让AI先输出他是怎么想的，然后再告诉我如何解决问题。只有这样我才可以解决问题的同时，学会跟多的解决问题的方法论，提升自己的认知，发散思维。


## edh-occ

```text
目前系统存在治理指标知识和使用指标知识，但是两块逻辑是割裂的，从治理指标到使用指标中间需要人工介入。完整流程如下：

## 治理指标
1、用户在知识治理页面上点击生成指标按钮，调用 com.getui.platform.ido.occ.biz.governance.controller.web.GovernanceMetricController#generate 方法生成指标
2、知识治理后台定时任务com.getui.platform.ido.occ.biz.governance.scheduler.GovernanceScheduledTask#executeGovernanceTask 扫描需要生成指标的记录，调用模型生成指标。此时生成的指标是没有依赖项相关信息的。
3、用户在知识治理页面下载生成的指标，excel文件


## 使用指标
1、用户在知识管理页面上传excel文件，调用com.getui.platform.ido.occ.biz.rag.metrics.controller.web.ChatMetricController#upload
2、用户在知识管理页面解析指标文件，调用com.getui.platform.ido.occ.biz.rag.metrics.controller.web.ChatMetricController#parse
3、知识管理后台定时任务com.getui.platform.ido.occ.biz.rag.metrics.scheduler.ChatMetricScheduledTask#chatMetricGenerate 扫描需要生成指标依赖项等信息的记录，调用模型生成依赖信息信息
4、用户在知识管理页面提交审核，调用com.getui.platform.ido.occ.biz.rag.metrics.service.impl.ChatMetricServiceImpl#audit
5、管理员在后台页面，审核通过调用 com.getui.platform.ido.occ.biz.rag.metrics.service.impl.ChatMetricServiceImpl#accept 

根据我上面的简单介绍，帮我详细梳理一下现在【知识治理-指标】和【知识管理-指标】两块处理逻辑，将梳理结果按照主题保存。现有的处理逻辑对我至关重要，请尽可能详细，后续我会基于现有处理逻辑进行重构。


我现在想重构一下知识管理中指标生成的流程，之前需要人工提交审核和审核，现在需要做成代码自动化触发。知识管理后台定时任务com.getui.platform.ido.occ.biz.rag.metrics.scheduler.ChatMetricScheduledTask#chatMetricGenerate，成功生成指标依赖项相关信息之后，自动调用com.getui.platform.ido.occ.biz.rag.metrics.service.impl.ChatMetricServiceImpl#audit 提交审核，再调用com.getui.platform.ido.occ.biz.rag.metrics.service.impl.ChatMetricServiceImpl#accept 审核通过，中间不需要人工介入
```

# 20260514

## edh-occ

```txt
我现在需要对查询table_info表的逻辑进行修改。现在你帮我梳理一下当前项目中查询table_info有那些场景，按照查询条件分类。查询table_info使用TableInfoMapperExt或TableInfoMapper。不要做任何代码的修改，仅梳理现状即可。
背景：table_info表结构发生了变换，之前table_info归属于某一个appId，现在table_info归属于某一个sourceId


1、所有通过appId查询的。需要修改为：先根据appId查询app_table_relation表获取这个应用下有有那些关联的table_info（table_info_id），然后使用tableIdList获取当前应用下所有表

```



## ehd-user-manager



```txt
在这里/Users/zero/WorkCode/platform-edh/edh-user/user-manager-api/src/main/java/com/getui/platform/ido/user/manager/api 增加一个ExternalAppApi

1、该Api提供保存、更新、查询和删除接口，用于对external_app_relation进行增删改查
2、代码编写参考AppManagerApi的定义、实现和分层


-- edh_user_manager.external_app_relation definition

CREATE TABLE `external_app_relation` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `user_id` bigint(20) NOT NULL COMMENT '用户ID',
  `app_id` varchar(64) NOT NULL COMMENT '应用ID',
  `external_user_id` bigint(20) NOT NULL COMMENT '外部用户ID',
  `external_app_id` varchar(64) NOT NULL COMMENT '外部应用ID',
  `external_source` varchar(32) NOT NULL COMMENT '外部来源，如: GETUI',
  `create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  `is_deleted` tinyint(4) NOT NULL DEFAULT '0' COMMENT '是否删除: 0-未删除, 1-已删除',
  PRIMARY KEY (`id`),
  KEY `idx_app_id` (`app_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='外部应用关联表';
```



## Codex

```text

1、赞同这个做法 "我建议模式列表不要每次都把 5 个全列出来，而是让 AI 给出 2-3 个最相关候选。否则每次都看一整张菜单，会有点累。"
2、组合模式这个想法很好，但是那些可以组合，有那些组合方案这个是需要模型判断吗
3、“AI 工作模式系统 v0.1” 可以
4、可以按照这个流程“如果用户明确指定模式：直接进入该模式。
如果用户没有指定模式：先推荐候选模式，等待用户选择。
如果任务明显已经结束：可以建议是否进入复盘沉淀模式。”


开始设计第一版的模式卡片统一模板，然后再逐个填充五个模式

1、输出深度规则 这个是不是可以让模型决定


```



# 20260515



## edh-user-manager



```txt
@/Users/zero/WorkCode/platform-edh/edh-insight/insight-core/src/main/java/com/getui/platform/edh/insight/crowd/infrastructure/adapter/IdoOcaAdapter.java @/Users/zero/WorkCode/platform-edh/edh-insight/insight-core/src/main/java/com/getui/platform/edh/insight/crowd/infrastructure/adapter/IdoOdmAdapter.java  这是两个调用外部服务的适配器，现在需要修改一下请求体里面的appId和userId，实施修改之前先列出修改范围和方案


修改请求体里面的appId和userId具体步骤如下：
1、用请求体appId 调用 com.getui.platform.ido.user.manager.api.ExternalAppApi#query 获取调用外部接口需要的appId和userId
2、如果 com.getui.platform.ido.user.manager.api.ExternalAppApi#query没有返回就不进行替换


```

