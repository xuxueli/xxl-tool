# HttpRequest 单次请求代理

## 一、需求与现状

#33 需要为指定请求配置代理。HttpRequest 建连时统一调用 URL.openConnection()。

## 二、API 设计

`public HttpRequest proxy(Proxy proxy)` 返回当前请求。传入 null 恢复默认选择，Proxy.NO_PROXY 表示直连。

## 三、实现方案

代理保存在请求实例上。建连时按是否配置代理选择 URL.openConnection 的重载。

## 四、兼容性与风险

沿用 JDK 17 网络栈，保留未配置时的连接路径。请求对象按原有方式单独构造。

## 五、测试与验证

JDK 17 下执行 `mvn -Dmaven.test.skip=false -Dtest=HttpToolTest#requestProxyTest test` 通过。本地 HTTP 服务根据请求目标区分代理和直连，覆盖指定代理、强制直连、清除代理和默认配置。

## 六、文档与发布

官方文档增加代理请求示例，已用 javac 编译验证。同步 v2.6.1 更新日志。

## 七、变更记录

2026-12-27 已交付单请求代理、测试和示例。
