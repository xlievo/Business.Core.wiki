## 设计思想
Group 可对应至命令方法的参数特性中，达到不同分组使用不同特性处理参数的效果。这样，同一方法可以有不同入口，处理也不同，比如同一方法可以给 http 和 socket 通信,只是参数解析不同，甚至可以直接调用，因为 Business.Core 天然和通信层无关，更和UI层无关。

## 分组规则
关键字：Group 为方法之上所创建的分组，OnlyName 指某个分组里某个方法的唯一名称。

1. 默认命令组 “Default” 为自动创建，也可根据需求创建不同命令分组和修改默认分组下的命令名称。
   相同 Group 分组下 OnlyName 保持唯一性。
2. 如 Group 未指定则为默认值 “Default”。
3. 如 OnlyName 未指定则为声明方法的名称。

 以下3个声明实际都为 “Default” 组 “MethodA”，也只存在一个，具有唯一性。
```	c#
[Command("MethodA", Group = "Default")]
[Command(Group = "Default")]
[Command("MethodA")]
public virtual IResult MethodA (int? ags)
{
}
```

 修改默认分组 “Default” 下的命令名称为 "MethodB"。
```	c#
[Command("MethodB")]
public virtual IResult MethodA (int? ags)
{
}
```

 新建一个分组 "Socket"，并且命令名称为 "A1"。
```	c#
[Command("A1", Group = "Socket")]
public virtual IResult MethodA (int? ags)
{
}
```

 以下为不同分组对应不同处理特性，以 Group 来对应。注意：参数必须声明为 Arg<自定义结构/类> 泛型。请参见 Arg<?>
```	c#
[Command("A2", Group = "Http")]
[Command("A1", Group = "Socket")]
public virtual IResult MethodA ([JsonArg(Group = "Http")][ProtoBufArg(Group = "Socket")]Arg<Register> ags)
{
}
```

 以下为不同分组对应不同处理特性，以 Group 来对应。如 AAA 特性没有指定分组则默认对应所有分组。
```	c#
[Command("A2", Group = "Http")]
[Command("A1", Group = "Socket")]
public virtual IResult MethodA ([JsonArg(Group = "Http")][ProtoBufArg(Group = "Socket")][AAA]Arg<Register> ags)
{
}
```
