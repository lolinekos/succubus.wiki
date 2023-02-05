# How to add / overwrite current commands
- In order to remove a built in command you must go to `./config/succubus.json`
- Got to where it says `Hardcoded`. (__disable a command by setting true to false__)

There are two ways to add a command
 1. edit `./config/commands.json` and set the proper file within `./assets/`
 2. add a meta tag to your asset file.

> ## Meta tags
> A meta tag can be used in multiple ways to allow Succubus to recognize what is and isn't a command
> The following is an example:
> ````
> ==Config:
> name: test
> alias: tester,thing
> permissions: admin,reseller
> description: this is a test command
> title: test command title
> newvariable: a little shortcut to this text!
> End==
> ````
> ### There are built in values that have a use in registering the command
>> These values are:
>> 1. name
>> 2. alias
>> 3. permissions
>> 4. description
>> 5. title
>>
>> Non-built in values still have a purpose being that they can still be used in markup
>>
>> Example: `<<$newvariable>>` *a little shortcut to this text!* 