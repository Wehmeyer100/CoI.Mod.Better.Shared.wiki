Simple debug function for console output. With mod data. For this you have to set the following in the main class constructor.

	`public #Your-Constructer#()`
	`{` 
		`ModInfo.Name = ModName;`
		`ModInfo.Directory = ModName;`
		`ModInfo.Version = "0.2.0";`
		`ModInfo.TargetVersion = Constants.TargetSharedGameVersion;`
		`ModInfo.GithubUrl = "https://github.com/Wehmeyer100/CoI.Mod.Better/releases";`
	`}`

# Example
`BetterDebug.Info("Test messages"); `

_Output(Debug.LogWarning):_ ModName (SharedVersion : ModVersion) >> Test messages

`BetterDebug.Warning("Test messages");`

_Output(Debug.Log):_ ModName (SharedVersion : ModVersion) >> Test messages