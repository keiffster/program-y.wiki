# Conditions
Within AIML version 2.0 there exists 3 distinct types of conditions an AIMl developer can use to control/alter the flow and create loops within their grammar template processing.
* Block Conditions
* Single Predicate Condition
* Multi-predicate Condition

As is typical with most AIML tags, there are 2 variants of how the name and value pair are presented. These are either
* Attributes of the condition tag 
  * ```<condition name="var1" value="val1"></condition>```
* Child tags of the condition tag 
  * ```<condition><name>var1</name><value>val1</value</condition>```

We will use both options interchangeably during the tutorial pages

## Block Condition
A block condition allows you to wrap AIML template tags with a condition tag, and the children and then only evaluated if the condition is true. Each conditional value is either a global or local variable which has typically either been set previously in the processing by a set tag or has been set at startup using default values.

```xml
	<category>
		<pattern>TYPE1 VARIANT2</pattern>
		<template>
		    <think><set name="var1">value2</set></think>
		    <condition name="var1"><value>value1</value>X</condition>
		    <condition name="var1"><value>value2</value>Y</condition>
		    <condition name="var1"><value>value3</value>Z</condition>
		</template>
	</category>

	<category>
		<pattern>TYPE1 VARIANT3</pattern>
		<template>
		    <think><set name="var1">value2</set></think>
		    <condition value="value1"><name>var1</name>X</condition>
		    <condition value="value2"><name>var1</name>Y</condition>
		    <condition value="value3"><name>var1</name>Z</condition>
		</template>
	</category>

	<category>
		<pattern>TYPE1 VARIANT4</pattern>
		<template>
		    <think><set name="var1">value2</set></think>
		    <condition><name>var1</name><value>value1</value>X</condition>
		    <condition><name>var1</name><value>value2</value>Y</condition>
		    <condition><name>var1</name><value>value3</value>Z</condition>
		</template>
	</category>

	<category>
		<pattern>TYPE1 VARIANT1 NO MATCH</pattern>
		<template>
		    <think><set name="var1">XXX</set></think>
		    <condition name="var1" value="value1">X</condition>
		    <condition name="var1" value="value2">Y</condition>
		    <condition name="var1" value="value3">Z</condition>
		</template>
	</category>

```
```bash
Loading, please wait...
No bot root argument set, defaulting to [.]
Y-Bot version 0.0.1, initiated March 14, 2017
Hi, how can I help you today?
>>>
```
For more information on this type of condition see [Block](./Template-Tags#type1)

## Single-predicate Condition
```xml
	<category>
		<pattern>TYPE2 VARIANT1 NO DEFAULT</pattern>
		<template>
		    <think><set name="var1">value2</set></think>
		    <condition name="var1">
		        <li value="value1">X</li>
		        <li value="value2">Y</li>
		        <li value="value3">Z</li>
		    </condition>
		</template>
	</category>

	<category>
		<pattern>TYPE2 VARIANT1 WITH DEFAULT</pattern>
		<template>
		    <think><set name="var1">XXX</set></think>
		    <condition name="var1">
		        <li value="value1">X</li>
		        <li value="value2">Y</li>
		        <li value="value3">Z</li>
		        <li>DEF</li>
		    </condition>
		</template>
	</category>

	<category>
		<pattern>TYPE2 VARIANT2 NO DEFAULT</pattern>
		<template>
		    <think><set name="var1">value2</set></think>
		    <condition name="var1">
		        <li> <value>value1</value>X</li>
		        <li> <value>value2</value>Y</li>
		        <li> <value>value3</value>Z</li>
		    </condition>
		</template>
	</category>

	<category>
		<pattern>TYPE2 VARIANT2 NO MATCH</pattern>
		<template>
		    <think><set name="var1">XXX</set></think>
		    <condition name="var1">
		        <li> <value>value1</value>X</li>
		        <li> <value>value2</value>Y</li>
		        <li> <value>value3</value>Z</li>
		    </condition>
		</template>
	</category>
```
```bash
Loading, please wait...
No bot root argument set, defaulting to [.]
Y-Bot version 0.0.1, initiated March 14, 2017
Hi, how can I help you today?
>>>
```

For more information on this type of condition see [Single Predicate](./Template-Tags#type2)

## Multi-predicate Condition
```xml
	<category>
		<pattern>TYPE3 VARIANT1 NO DEFAULT</pattern>
		<template>
		    <think><set name="var1">value2</set></think>
            <condition>
                <li name='var1' value="value2">A</li>
                <li value="value2"><name>var2</name>B</li>
                <li name="var3"><value>value3</value>C</li>
                <li><name>var4</name><value>value4</value>D</li>
            </condition>
		</template>
	</category>

	<category>
		<pattern>TYPE3 VARIANT1 WITH DEFAULT</pattern>
		<template>
		    <think><set name="var1">XXX</set></think>
            <condition>
                <li name='var1' value="value2">A</li>
                <li value="value2"><name>var2</name>B</li>
                <li name="var3"><value>value3</value>C</li>
                <li><name>var4</name><value>value4</value>D</li>
                <li>DEF</li>
            </condition>
		</template>
	</category>

	<category>
		<pattern>TYPE3 VARIANT1 NO MATCH</pattern>
		<template>
		    <think><set name="var1">XXX</set></think>
            <condition>
                <li name='var1' value="value2">A</li>
                <li value="value2"><name>var2</name>B</li>
                <li name="var3"><value>value3</value>C</li>
                <li><name>var4</name><value>value4</value>D</li>
            </condition>
		</template>
	</category>

```
```bash
Loading, please wait...
No bot root argument set, defaulting to [.]
Y-Bot version 0.0.1, initiated March 14, 2017
Hi, how can I help you today?
>>>
```

For more information on this type of condition see [Multi Predicate](./Template-Tags#type3)

Default value

## Looping

```xml
<aiml>

	<category>
		<pattern>TYPE2 LOOP</pattern>
		<template>
		    <think><set name="var1">value2</set></think>
		    <condition name="var1">
		        <li value="value1">X</li>
		        <li value="value2">Y <think><set name="var1">value3</set></think><loop /></li>
		        <li value="value3">Z</li>
		    </condition>
		</template>
	</category>

	<category>
		<pattern>TYPE3 LOOP</pattern>
		<template>
		    <think><set name="var2">value2</set></think>
            <condition>
                <li name='var1' value="value1">A</li>
                <li value="value2"><name>var2</name>B<think><set name="var2">value3</set><set name="var4">value4</set></think><loop /></li>
                <li name="var3"><value>value3</value>C</li>
                <li><name>var4</name><value>value4</value>D</li>
            </condition>
		</template>
	</category>

</aiml>
```
[Looping](./Template-Tags#looping)

To see more information on conditional statements, see the wiki page [Conditions](./Template-Tags#condition).


***
[Back to Tutorial](./AIML-Tutorial) | [Back - Variables](./Tutorial-Variables) | [Next - Date And Time](./Tutorial-Date-And-Time)