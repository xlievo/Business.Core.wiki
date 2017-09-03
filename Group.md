## 分组规则

1. 默认命令组 “Default” 为自动创建，也可根据需求创建不同命令分组。相同 Group 分组下 OnlyName 保持唯一性。
2. 如 Group 未指定则为默认值 “Default”。
3. 如 OnlyName 未指定则为声明方法的名称。

如以下实际都为 “Default” 组 “MethodA”，也只会存在一个。
```	c#
[Command("MethodA", Group = "Default")]
[Command(Group = "Default")]
[Command("MethodA")]
public virtual IResult MethodA (int? ags)
{
}
```