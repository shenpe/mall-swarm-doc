# mall-swarm 多仓库拆分清单

源单仓：https://github.com/shenpe/mall-swarm（commit `04c442fe318356bae4445a109dde7af297ce1e84`）

| 仓库 | 角色 | 入口 | 依赖上游 | 内容 |
|---|---|---|---|---|
| mall-swarm-common | LIBRARY | 否 | - | 通用工具类与公共基础代码：统一响应/异常处理、全局配置、Redis/MinIO/OSS 等公共组件封装。 |
| mall-swarm-mbg | LIBRARY | 否 | mall-swarm-common | 持久层代码模块：MyBatisGenerator 生成的 Model / Example / Mapper 接口及 XML 映射（对应 document/sql/mall.sql 的 mall 数据库）。 |
| mall-swarm-gateway | ENTRY | 是 | mall-swarm-common | Spring Cloud Gateway 统一网关，系统唯一入口：路由转发、跨域、鉴权过滤。 |
| mall-swarm-auth | SERVICE | 否 | mall-swarm-common | 认证授权服务：基于 Sa-Token 的登录认证与 Token 签发校验。 |
| mall-swarm-admin | SERVICE | 否 | mall-swarm-mbg | 后台管理系统服务：商品、订单、营销、内容、权限等管理端接口。 |
| mall-swarm-portal | SERVICE | 否 | mall-swarm-mbg | 前台商城（移动端）服务：首页、商品、购物车、订单、会员、支付等 C 端接口。 |
| mall-swarm-search | SERVICE | 否 | mall-swarm-mbg | 商品搜索服务：基于 Elasticsearch 的商品检索与索引维护。 |
| mall-swarm-monitor | SERVICE | 否 | - | 微服务监控中心：基于 Spring Boot Admin 的服务监控。 |
| mall-swarm-demo | SERVICE | 否 | mall-swarm-mbg | 微服务远程调用示例服务（Feign / 负载均衡等技术验证用途）。 |
| mall-swarm-doc | DOC | 否 | - | 系统文档与数据/配置资产：document/ 文档（部署、架构、说明）、docker 与 k8s 部署脚本、sql/mall.sql 数据库初始化脚本、config/ Nacos 配置中心各服务配置文件。 |
