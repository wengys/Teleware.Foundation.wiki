# Teleware.Foundation.Serialization.Serializers.Compress

_基于DeflateStream的IObjectSerializer包装_

## 概述

本库中主要的类为`CompressObjectSerializerWrapper`

`CompressObjectSerializerWrapper`通过[装饰模式](http://baike.baidu.com/item/%E8%A3%85%E9%A5%B0%E6%A8%A1%E5%BC%8F)将其他`IObjectSerializer`序列化结果进行压缩

## 应用

假设有类Foo，如果希望Foo中注入的`IObjectSerializer`针对结果进行压缩，可以参考以下代码：
```csharp
public class Module : Autofac.Module
{
    protected override void Load(ContainerBuilder builder)
    {
        builder.Register<Foo>((ctx) => new Foo(ctx.ResolveNamed<IObjectSerializer>("CompressObjectSerializerWrapper"))).AsSelf();
    }
}
```

如果希望将整个系统中所有的序列化结果进行压缩，可以参考以下代码

```csharp
public class Module : Autofac.Module // 注意，此模块应该在所有IObjectSerializer实现之后注册进autofac，否则可能被其他IObjectSerializer覆盖
{
    protected override void Load(ContainerBuilder builder)
    {
        builder.Register((ctx) => new CompressObjectSerializerWrapper(new JsonObjectSerializer())) // 此处演示包装JsonObjectSerializer
                .As<IObjectSerializer>()
                .SingleInstance();
    }
}
```