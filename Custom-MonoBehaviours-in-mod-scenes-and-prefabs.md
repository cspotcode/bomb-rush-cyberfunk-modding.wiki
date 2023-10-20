Regarding custom MonoBehaviour components in mod bundles, I found this on a forum:

> To do that, I'm first loading a normal assembly DLL using Assembly.LoadFile. After the assembly has been loaded, I load the asset bundle and fetch my resources as necessary. MonoBehaviours work flawlessly, but custom classes do not. Upon deserialization, the fields are always null.

So I guess you need a two-step process.  First ensure the DLL is loaded, then load the assetbundle.  And it'll deserialize with the MonoBehaviours correctly

https://discord.com/channels/207785413329420288/506130403271245825/1165011985931456673

