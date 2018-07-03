所有DevOps工具都是以docker镜像形式存在，并以docker容器形式运行的。为了可以横向拓展（多节点部署），还使用了docker swarm来做集群，用了nfs来跨节点共享volume。

现有的DevOps工具包括：

* OpenLDAP（必需）：用于用户创建和维护，不再需要在各个工具中单独创建用户。
  * OpenLDAP:
  * phpldapadmin:
* Bookstack：wiki工具，用于需求文档记录
  * Bookstack：0.20.3
  * mysql
* draw.io：作图工具，用于需求文档记录
  * draw.io: 8.5.15
* Nextcloud: 私有云存储网盘，用于存储项目文档
  * Nextcloud: 13.0.4
  * mysql: 5.7.22
* Kanboard: 看板工具，用于产品规划故事墙，也可用于敏捷的kanban的实现
  * Kanboard: 1.2.4
  * mysql: 5.7.22
* Gitlab：其Issue功能用于敏捷story和kanban的实现，其repository功能提供git代码库
  * Gitlab：10.8.1-ce.0
  * Postgres：10.4-alpine
* Jenkins：作为持续集成和持续交付引擎，编排和驱动其他自动化工具工作。
  * Jenkins：2.60.3
* SonarQube：用于代码质量检查
  * Sonarqube: 7.1
  * Postgres：10.4-alpine
* Nexus：用于maven，npm和docker等工具的私有库，同时也用于依赖库的proxy
  * Nexus：3.6.0
* Maven：用于java项目打包
  * dddddddddduuuuuuuuuuuuuuuuuuuuuuuuuuuuuuuuuuuuuuu：3.5.0-alpine
* NPM：用于node项目打包
  * node：7.8.0-alpine
  * npm：4.2.0 (included in node image)
* Portainer：用于docker和docker swarm的可视化运维，便于临时修改和启停各个工具的service
  * portainer：1.16.5
* cAdvisor：用于采集单个节点的docker容器的运行情况，现用的docker版本是：
  * cAdvisor：v0.27.4
* Grafana：用于监控各个节点和docker容器的运行情况，现用的docker版本是：
  * Grafana：4.5.2
  * influxdb：1.3.6-alpine
* Hygieia：项目看板，用于监控迭代进度，代码提交，编译打包和代码质量等
  * mongo： 3.6.4
* Rocket.Chat：用于群组在线聊天和自动通知，还有移动端支持
  * Rocket.Chat：0.59.2
  * MongoDB：3.4.10
  * hubot-rocketchat: v1.0.11
* ELK: 用于日志监控
  * Logspout: v3.2.3
  * ElasticSearch: 5.6.3
  * Kibana: 5.6.3
  * Logstash: 5.6.3

