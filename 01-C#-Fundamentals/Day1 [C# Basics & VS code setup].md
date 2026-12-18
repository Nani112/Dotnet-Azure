# 01-C#-Fundamentas 

#Day-1
-----------------C# Introduction----------------
What is C#?

Ans: C# is a simple and powerful Oject Oriented Programming Lanaguage and developed by Microsoft that run on .NET Framework.

It is a Type Safe programming language.

Ex: Int num = "Rakesh" ------ Not Type Safe
    Int Num = 2 ; -----Type safe.

C# programming language  was created for software developement in the .NET Framework.

C# is a Case Sensitive programming Language. Extention is .CS(Program.cs)

-------------Why C#?-----------------------

Using c# we can create below applications.
1. Mobile Applications
2.Web Applications
3.Desktop applications
4.Games 
5.Database Applications......etc

Syntax:

	using Syatem;
	namespace First
	{
		Class Program
		{
		static void Main(string[] args)
		{
		Console.WriteLine("This is Rakesh");
		}
		}
	}


---------------------------------------------------------------------
***** Installed VS COde For Practise************
*****Installed Dotnet SDK 10 version **********
------------------------------------------------------------

Practise:

using System;

namespace First
{
class Program
{
static void Main (string[] args)
{
Console.WriteLine("This Is Rakesh");
}
}
}

====================================================================================================================
#Class2
===========================================================================================================
What is DataType?

Datatype Specifies the different sizes and values that can be assigned on the variable.

Ex:

Int a=10; --------> 4bytes
char ------>2 bytes
bool  True/False---------------> 1 bit 
float - 3.1--------> 4bytes
double------>8bytes
String = "Rakesh";-----> 2bytes each charecter 
long --------> 8Bytes
-------------------------------------------------------------------------------------------------------
What is Variable?

Variable refers to the memory location name, Where we stored values.

--------------------------------------------------------------------------------------------------------
Programs:

using Syatem;
Namespace First
{
  class Program
  {
   static void Main (string[] args);
	{
	  Int a=10;
	  Console.WriteLine("Value of a"+ a);
	}
   }
}

O/P:  10
---------------------

Method:1

Int a=10;
Int a=20;

Console.WriteLine("Value of a"+a);

O/P : 20

------------------------------------------
Method :2 

Int a="Nani";
Console.WriteLine(a);

O/P: Error[Covert type Int to String]
---------------------------------------------------
