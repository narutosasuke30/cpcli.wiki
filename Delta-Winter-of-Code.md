# Delta Winter of Code '20
<img src="https://imgur.com/TLx5rsv.png" width="325px" />

Do checkout the [Developer's Guide](../Developer%27s-Guide)

## Efficient Test Case Generators
- API to generate test cases with efficient inbuilt support for methods to generate Tree, Graphs, etc. 
- The API can be exposed 2 ways:
	1. Each `cpcli` project can have a directory (`gen` name maybe?)  where all the the generators file will be written. Each file will basically have a class subclassing `cpcli.gen.Generator` (path can vary) which will be detected as a generator by the project. The CLI tool can now be used to generate test cases by doing 
	```
	cpcli gen <class-notifier>
	```
	Here `class-notifier` can either be the class name or a class property of the generator class.
	
	2. Completely CLI based (here we may not be able to give the user as much freedom as the class based which is okay). Should be a quick way to either generate a standard data structure with some customization. 