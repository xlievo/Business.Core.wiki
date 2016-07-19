`````````public struct Register`````````
`````````{`````````
    `````````[Size(12, "argument \"account\" size verification failed", Min = 4, Max = "8", TrimChar = true)]`````````
    `````````[CheckChar(-13, "\" char account\" verification failed", Mode = CheckCharAttribute.CheckCharMode.Number)]`````````
    `````````public string account;`````````

    `````````public int Password { get; set; }`````````
`````````}`````````