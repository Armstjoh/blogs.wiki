目前配置redis集群没有文档可看。

一、如果你项目使用的dubbo版本是2.7.3，那么对应的dubbo-admin中的dubbo版本也需要升级到2.7.3。

二、项目pom.xml导入包

org.apache.dubbo
dubbo-metadata-report-redis
三、项目application.yml中元数据和注册中心的实例为
dubbo:
application:
name: provider-test
registry:
protocol: zookeeper
address: localhost:2181
#这个simplified可能是个坑，不写true无法使用
simplified: true
metadata-report:
#backup为后备节点，在源代码中现实会直接存入到后备节点
address: redis://localhost:6000?backup=localhost:6001,localhost:6002,localhost:6003,localhost:6004,localhost:6005
#集群
cluster: true

启动项目

四、在dubbo-admin中dubbo-admin-server中的application.properties

admin.metadata-report.address=redis://localhost:6000,localhost:6001,localhost:6002,localhost:6003,localhost:6004,localhost:6005
admin.metadata-report.cluster=true

#admin.metadata-report.group=dubbo

启动dubbo-admin后在服务查询元数据和服务测试可以正常使用（目前）
