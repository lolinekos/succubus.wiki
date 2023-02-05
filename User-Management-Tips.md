# User management
User management is fairly simple, to see all actions and commands just type the command `users`.
Though there are also some unseen features that can be useful. 
> ## API User Management
> API users can use the built in webserver to send an api attack using the same or different methods on the cnc.
> When an API user is created **the default key will be their first password**. 
> You can use this so they never even have to connect to the cnc.
> Though if they do they can make use of the `key` command which will allow them to change their password
> API Users will appear in the logs/ongoing attacks as the same as other users, but in the logs will have the `APP` set to `API`

> ## Permissions
> Using permissions is extremely simple. 
> In `commands.json` & `methods.json` permission for methods and commands can be set.
> You can do so by editing "permissions"
>
> If you wish for all users to have permissions you can remove the line or set it to `[]`
>
> To only allow certain users you can do `["admin","customrole"]` instead.
