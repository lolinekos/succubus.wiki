# Host Whitelist
There may be some hostsn you might want to protect from attacks that may be sent.
You can do this with `./config/whitelist.json`.
Yes, whitelist blocks host from being attack thus has been named "whitelist" as it is giving the host protection from users who may want to attack.
You can also set a reason for the whitelist if need be so allow a user to know why they should not attack a host.

There are two ways you can whitelist a host using Succubus.

> ## Subnet Whitelist
> You can protect an entire subnet by setting the `prefix` and `octal` width for the subnet.
> A calculator may be useful for this if you do not understand what you are doing. 
> You can easily find one by search for `Subnet Calulator` on the internet.
>
> Example: *blocking `1.2.3.1` - `1.2.3.254`*
> 
> ```json
> [
>   {
>    "prefix":"1.2.3.0",
>    "octal":24,
>    "reason":"whitelist demo"
>   }
> ]
> ```

> ## String RegEx Whitelist
> You may want to whitelist domains or just add wildcard to your whitelist which you can.
> String whitelist are extremely easy and only require minimum RegEx knowledge.
> To use a RegEx whitelist you use the `string` key.
>
> Example: *blocking `.edu & .gov`*
> ```json
> [
>   {
>     "string":".*\.(gov|edu)",
>     "reason":"government/educational facet"
>   }
> ]
> ```