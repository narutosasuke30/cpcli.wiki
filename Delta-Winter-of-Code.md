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

## Platform Support

Presently `cpcli` supports scraping problems from **CodeForces**, **CodeChef** and **CSES Problem Set**. This project will aim to add support for more popular competitive coding platforms such as:

1. [**Google Kickstart**](https://codingcompetitions.withgoogle.com/kickstart) and [**Google CodeJam**](https://codingcompetitions.withgoogle.com/codejam)
2. [**Facebook Hackercup**](https://www.facebook.com/codingcompetitions/hacker-cup/)
3. [**Hackerrank**](https://www.hackerrank.com/dashboard)
4. [**LeetCode**](https://leetcode.com/)
5. [**AtCoder**](https://atcoder.jp/)
6. [**SPOJ**](https://www.spoj.com/)

**At least** support for **3 of the above platforms** is mandatory for the successful completion of this project. Refer to the code used to add support for [**CodeChef**](https://github.com/adityaa30/cpcli/blob/master/src/cpcli/platforms/codechef.py), [**CodeForces**](https://github.com/adityaa30/cpcli/blob/master/src/cpcli/platforms/codeforces.py) and [**CSES Problem Set**](https://github.com/adityaa30/cpcli/blob/master/src/cpcli/platforms/cses.py)