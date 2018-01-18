public static BusinessMember Member = Business.Bind.Create<BusinessMember>();
public static IReadOnlyDictionary<string, Command> Cmd = Member.Command[Bind.CommandGroupDefault];