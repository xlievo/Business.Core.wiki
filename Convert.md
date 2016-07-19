_public struct Register_
_{_
    _[Size(12, "argument \"account\" size verification failed", Min = 4, Max = "8", TrimChar = true)]_
    _[CheckChar(-13, "\" char account\" verification failed", Mode = CheckCharAttribute.CheckCharMode.Number)]_
    _public string account;_

    _public int Password { get; set; }_
_}_