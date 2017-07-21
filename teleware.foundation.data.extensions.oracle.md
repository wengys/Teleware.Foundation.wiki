# Teleware.Foundation.Data.Extensions.Oracle

_Oracle相关数据库扩展方法_

## 获取DbConnection

在某些情况下，直接采用SQL操作数据库更为方便。此时需要公共的方法以获取数据库连接实例。

本库提供的相关扩展方法可读取数据库连接配置，并创建`DbConnection`实例，示例代码如下：
```csharp
using Teleware.Foundation.Data.Extensions; // 需要引入命名空间
...
DatabaseOptions databaseOptions = ... // 获取数据连接配置，参见配置相关文档
DbConnection connection = databaseOptions.GetDbConnection(); // 获取默认连接实例
...
```