#初始化 NCF

NCF 模板已经默认集成了 Senparc.Xncf.PromptRange 的模块，只需直接运行即可使用。

> 更多详细开发指引请见 [NCF Docs](https://www.ncf.pub/docs)

## 使用步骤

### 第一步：下载并运行项目

1. 下载：[NCF 开源项目](https://github.com/NeuCharFramework/NCF)

2. 运行：~/src/back-end/NCF.sln 解决方案，选择 Senparc.Web 启动项目

### 第二步：初始化

直接运行即可看到安装界面：

<img width="1173" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/7cdafb37-f718-4ab8-8d89-c57f0ecb9a61">

您也可以展开【高级选项】按钮，自定义系统名称或管理员账号名称（默认为自动生成），也可以修改数据库连接字符串：

<img width="717" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/4c71c682-e2d0-447b-96b7-2df0845f7f44">

点击【立即安装】，并点击【确定】按钮，即可启动安装程序：

<img width="710" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/c028be6b-7829-43b1-ac43-8cfdd7d281e7">

凭借 NCF 优秀的数据库基础模块和 .NET 超强性能，通常安装程序只需 1-2 秒即可完成。

<img width="581" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/544bb7b3-d328-4b0b-9df4-c679ad0141f5">

完成后即可点击【登录管理员后台】连接进行登录：

<img width="951" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/03d328d7-6e58-4260-868d-37f58e624665">

登录成功后即可进入首页：

<img width="1527" alt="image" src="https://github.com/NeuCharFramework/NCF/assets/2281927/d656f6fa-b3f3-4b40-98ff-0b98ca0846f5">


提示：系统默认已经使用 SQLite 数据库，因此默认状况下常规开发环境无需依赖外部数据库资源，如您需要使用其他数据（特别是面向生产环境的测试），请到 Program.cs 中替换 `builder.AddNcf<T>()` 方法中的泛型 `T` 为其他数据库类型，代码中附有明确注释：

``` C#
//添加（注册） NCF 服务（必须）
builder.AddNcf<SqliteMemoryDatabaseConfiguration>();
/*      AddNcf<TDatabaseConfiguration>() 泛型类型说明
 *                
 *                  方法                            |         说明
 * -------------------------------------------------|-------------------------
 *  AddNcf<SQLServerDatabaseConfiguration>()        |  使用 SQLServer 数据库
 *  AddNcf<SqliteMemoryDatabaseConfiguration>()     |  使用 SQLite 数据库
 *  AddNcf<MySqlDatabaseConfiguration>()            |  使用 MySQL 数据库
 *  AddNcf<PostgreSQLDatabaseConfiguration>()       |  使用 PostgreSQL 数据库
 *  AddNcf<OracleDatabaseConfiguration>()           |  使用 Oracle 数据库（V12+）
 *  AddNcf<OracleDatabaseConfigurationForV11>()     |  使用 Oracle 数据库（V11+）
 *  更多数据库可扩展，依次类推……
 *  
 */
```
同时修改 ~/App_Data/Database/SenparcConfig.config 下对应数据库类型节点的 `<ConnectionStringFull>` 连接字符串信息。