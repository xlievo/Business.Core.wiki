    public struct Register
    {
        [Size(12, "argument \"account\" size verification failed", Min = 4, Max = "8", TrimChar = true)]
        [CheckChar(-13, "\" char account\" verification failed", Mode = CheckCharAttribute.CheckCharMode.Number)]
        public string account;

        public int Password { get; set; }
    }

    public class ConvertAttribute : DeserializeAttribute
    {
        public ConvertAttribute(int code = -911, string message = null)
            : base(code, message) { }

        public override IResult Proces(dynamic value, System.Type type, string method, string member, dynamic business)
        {
            try
            {
                //Return pass or data
                return ResultFactory.Create(value);
            }
            catch
            {
                //Return error message
                return ResultFactory.Create(Code, Message ?? string.Format("Arguments {0} deserialize error", member));
            }
        }
    }

    [BusinessLog]
    public class A : IBusiness
    {
        public A()
        {
            //[BusinessLog] control
            this.WriteLogAsync = (log) => 
            {
                //...
            };
        }

        public Action<BusinessLog> WriteLogAsync { get; set; }
        public System.Collections.Generic.IReadOnlyDictionary<string, System.Collections.Generic.IReadOnlyDictionary<string, BusinessCommand>> Command { get; set; }
        public Type ResultType { get; set; }

        public virtual IResult TestParameterB_01([Convert(99)]Arg<Register> ags)
        {
            return this.ResultCreate(new { ags.Out.account, ags.Out.Password });
        }

        public virtual IResult TestParameterB_02([Convert(99)]Arg<Register> ags, [Size(12, "password size verification failed", Min = 4, Max = "8")]int password)
        {
            return this.ResultCreate(new { ags.Out.account, ags.Out.Password, password });
        }
    }

    [TestClass]
    public class UnitTest1
    {

        //Initialization you code

        static A A2 = BusinessBind<A>.Create();
        static System.Collections.Generic.IReadOnlyDictionary<string, BusinessCommand> Cmd = A2.Command[BusinessBind.DefaultCommandGroup];

        [TestMethod]
        public void TestParameterB_01()
        {
            var result = A2.TestParameterB_01(new Arg<Register> { In = new Register { account = "aaa" } });
            var result2 = Cmd["TestParameterB_01"].Call(new Register { account = "aaa" });

            Assert.IsTrue(1 > result.State);
            Assert.IsTrue(System.Object.Equals(result.Message, "argument \"account\" size verification failed"));
            Assert.IsTrue(System.Object.Equals(result.State, result2.State));
            Assert.IsTrue(System.Object.Equals(result.Message, result2.Message));
            Assert.IsTrue(System.Object.Equals(result.Data, result2.Data));
        }

        [TestMethod]
        public void TestParameterB_02()
        {
            var result = A2.TestParameterB_02(new Arg<Register> { In = new Register { account = "1111" } }, 666);
            var result2 = Cmd["TestParameterB_02"].Call(new Register { account = "1111" }, 666);

            Assert.IsTrue(1 > result.State);
            Assert.IsTrue(System.Object.Equals(result.Data, null));
            Assert.IsTrue(System.Object.Equals(result.Message, "password size verification failed"));
            Assert.IsTrue(System.Object.Equals(result.State, result2.State));
            Assert.IsTrue(System.Object.Equals(result.Message, result2.Message));
            Assert.IsTrue(System.Object.Equals(result.Data, result2.Data));
        }
    }