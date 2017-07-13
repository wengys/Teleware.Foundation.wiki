# Teleware.Foundation.Core

_主要技术相关组件接口定义以及常用辅助类_

## 数据访问相关

数据访问主要涉及Data和Domain命名空间下相关类/接口

### Data

本命名空间主要定义[仓储模式](https://www.martinfowler.com/eaaCatalog/repository.html)与[工作单元模式](https://www.martinfowler.com/eaaCatalog/unitOfWork.html)相关接口

主要类/接口:

1. IUnitOfWork 表示一个工作单元
1. IRepository 表示一个仓储
1. IRepositoryQuery 表示一个用于只读直接查询仓储中子对象的仓储访问器
1. ICRUDRepository 表示最常用的，具有CRUD功能的仓储
1. IUnitOfWorkCoordinator 表示一个工作单元协调器，用于协调多个工作单元共同工作
1. UnitOFWorkCoordinator IUnitOfWorkCoordinator的默认实现，需要注意的是，目前没有计划实现[2PC](http://blog.csdn.net/shenlan211314/article/details/7283948)，而是简单按顺序提交各个工作单元

### Domain

本命名空间主要定义领域对象相关类/接口

主要类/接口:

* 领域模型相关

    1. IEntity 表示一个实体
    1. IValueType 表示一个值类型
    1. IAggregateRoot 表示一个聚合根
    1. AbstractRootEntity 聚合根基类
    1. AbstractEntity 实体基类

* 领域事件相关

    1. IDomainEvent 描述一个领域事件
    1. IDomainEventHandler 描述一个领域事件处理器
    1. DomainEventPostBox 领域事件邮箱
    1. DomainEventMessenger 领域事件递送者
    1. EntityCreatedEvent、EntityRemovedEvent、EntityUpdatedEvent 默认的实体新增删除修改事件

* 其他

    1. IIdGenerator 表示一个Id生成器，为实体Id的生成提供了公共接口

#### 领域事件

领域事件的介绍，参见[此处](http://www.w2bc.com/article/253483)

业务中，领域事件可用于以下场景（举例，不限于此场景）：

1. 对具体实体操作的审计
1. 在保存项目对象时，向平台推送项目名、项目编号等信息

默认的ICRUDRepository支持对聚合根基本CUD事件的投递，聚合根内的事件 __需要由用户手工投递__ 。如下面这个DEMO，在删除Sub时，就投递了两个领域事件：

```csharp
class ARootEntity : AbstractRootEntity
{
    public ARootEntity()
    {
        Subs = new List<ASubEntity>();
    }

    public ICollection<ASubEntity> Subs { get; set; }

    public void RemoveSub(ASubEntity sub)
    {
        this.Subs.Remove(sub);
        this.GetEventPostBox().Post(new ASubRemovedEvent(this,sub)); // 投递自定义的删除事件
        this.GetEventPostBox().Post(new EntityRemovedEvent(sub)); // 投递默认删除事件
    }
}

class ASubEntity : AbstractEntity
{
}

class ASubRemovedEvent : AbstractDomainEvent
{
    public ASubEntity RemovedSub { get; }
    public ASubRemovedEvent(ARootEntity root,ASubEntity sub):base(root)
    {
        RemovedSub = sub;
    }
}
```

若要捕获领域事件，则需要先定义领域事件处理器，并注册。参考以下代码：
```csharp
class ASubRemovedEventHandler : IDomainEventHandler
{
    public Type[] EventTypes { get; } = { typeof(ASubRemovedEvent) }; // 表示只处理ASubRemovedEvent时间

    public Task HandleAsync(IDomainEvent @event)
    {
        //Handling...
    }
}

// 以下代码在autofac中注册此处理器
containerBuilder.RegisterType<ASubRemovedEventHandler>()
                .As<IDomainEventHandler>()
                .InstancePerLifetimeScope();
```

完成注册后，工作单元将保证在提交前所有的领域事件都由相应的处理器处理

__针对EF6后端的Repository实现，删除聚合根内的领域对象时（如上例中`RemoveSub`方法），将执行delete操作（而不是默认的将外键update为null）__

## Exceptions

本命名空间主要定义异常相关类型/辅助方法

主要类/接口:

1. BusinessException 业务异常基类，表示一个业务上的异常
1. ClientNoticeableException 客户端业务异常基类，约定此类异常的`Message`信息客户可见
1. HttpClientNoticeableException Http客户端业务异常基类，约定异常的`Message`信息客户可见，且Response的状态码将被设置为此异常的`StatusCode`，

## Assertion

本命名空间主要包含断言相关辅助类

__针对外部传入的值（尤其用户输入），断言越早越好，否则错误扩散后将难以排查__

过去，我们这么检查NullReferenceException
```csharp
Foo a = ReadFooInput();
// ...
if( a == null ) {
    throw new AssertingException("Foo is null");
}
var bar = a.Bar;
// ...
```
现在，我们可以这么写
```csharp
var bar = ReadFooInput()
    .ShouldNotDefault("Foo is null")
    .Bar;
```
其他相关辅助方法，参见代码/智能提示

# 后面的还没写

## Caching

## Collections

## Diagnostics

## Hosting

## Options

## Serialization

## Threading.Tasks

## Util