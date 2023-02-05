# Markup
Many of you may already be familiar with the markup in Succubus `<<$username>>` and such, But there is even more to it. Recently Markup Modes were added to Succubus! These modes can be very useful for styling up your assets. 

*If you have never used the markup before please consult [Markup_ReadMe.txt](https://github.com/lolinekos/succubus/blob/main/Markup_ReadMe.txt) for more information.

Here is a list of the Markup Modes:
1. Normal `$`
2. Padding `-`
3. Colorize `!`

To use a different markup mode you substitute the normal `$` used in varibles for one of the others. 

*Why should you use a different mode?*

Using these modes you can save time on normally hard tasks.

> # Padding
> One of these tasks being **putting text within a box without overflow**
> Example:
> 
> ```
> ╔════════════════════════════════════════════╗
> ║ Welcome, <<-username>>                     ║
> ╚════════════════════════════════════════════╝
> ```
> Yes the text above will completely work the way it has been displayed. The only downfall being that text behind the username will be overwritten if the varible is too > long.
>
> ![image](https://neko.ltd/loli/markup_padding_sample.png)

> # Colorize
> The other Markup Mode is Colorize
> ```
> Welcome, <<!username>> enjoy your stay
> ```
> This text will only have the added benefit of extra color
>
> ![image](https://neko.ltd/loli/markup_colorize_sample.png)