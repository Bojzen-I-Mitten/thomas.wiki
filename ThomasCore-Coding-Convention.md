# C++ coding convention
## General
* Use const qualifiers whenever possible for variables and functions
* Functions and variables should be separated with public/private keywords
* Constructors and destructors should be separated from other class members with a public/private keyword (if the class gets too messy) 
* Setters and getters should be separated from other class members with a public/private keyword
* Functions should begin with a capital letter
* Public functions should be listed before private
* Public variables should be listed before private
* Encapsulate the class in the appropriate namespace
* Add a m_ prefix before non-static class variables
* Add a s_ prefix before static variables 
* Separate static functions from non-static 
* Separate static variables from non-static
* Try to forward declare where possible
* `Override` should follow an inherited function
* Add a comment description of a class at the top of the header file
* Comment your code!
* Stay away from warnings (use casts)!

## Include
* Relative include paths should use `""` (includes that are part of the same project)
* Absolute include paths should use `<>` (includes from other projects or 3pps)
* Use forward slashes (`/`) in filepaths

## Comments

* Add descriptive comments to your code 
* Avoid commenting when the intention of the code is clear
* Add an extra space to your comment

```C++
//This is a comment // Not allowed
// This is a comment // Ok!
```
## Spacing

* Spacing shall always be added between operators, assignments, conditions etc, to make the code more readable

```C++
for(int i=0;i<3;++i) // Not allowed
{
...
}

for(int i = 0; i < 3; ++i) // Ok!
{
...
}

// Not alllowed
int a=4;
std::string s="";

// Ok!
int a = 4;
std::string s = "";
```

## Braces & Brackets

* Egyptian style for braces and brackets is not allowed
* Braces and brackets shall be placed on a new line

```C++
for(;;){ // Not allowed (egyptian style)
...
}

for(;;) // Ok!
{
...
}
```

## Setters & Getters

* Setters functions should have `const &` before a parameter type variable
* Getter functions should have a `const` qualifier after the function (except static getter functions)

## Memory
* Raw pointers are unsafe and not allowed
* Use smart pointers when managing dynamic memory
* Consider the possibility of using an object first rather than a pointer to an object
## Tips & Tricks
* Pre-increment is faster than post increment
* Add default values for parameters in constructors
* Add the `default` keyword to either an empty constructor or destructor
* Consider using the `auto` keyword when dealing with long expressions
* Add lambda expressions inside your functions when appropriate

## Example
```C++

/* 
   The Example class is used to show an example of the coding convention of thomasCore (native c++).
   It is very nice yes.
*/

#pragma once
#include "../resource.h"
#include <memory>

namespace thomas
{
	namespace resource { class Something; }
	
	class Example : public resource::Something
	{
		public:
			Example(const int & v, const float & p = 0.f);
			~Example() = default;
			void Update(double dt);
			void Render();
			
		public:
			void InheritedFunction() {} override;
			bool SomethingElse(const std::string & n);
			
		public:
			void SetVar3(const int & v3);
			void SetVarB(const float & value);

		public:
			int GetVariable3() const;	
			float GetVarB() const;
			
		private:
			static void Function1();
			static bool Function2();
			
		private:
			void Function3();
			bool Function4();
			
		public:
			static unsigned int s_variable1;
			static bool s_variable2;
			
		private:
			int m_variable3;
			std::unique_ptr<Resource> m_resource;
	};
}
```