# This is a core library of the system and is responsible for the permission and login system
## Globally accessable functions (via lib.perm.)
There are currently 2 tables inside this library:
permission and usrs
'usrs' is mostly responsible for registering, removing users, changing passwords and names, etc.
'permission' is mainly there for the filesystem library to check whether an user is allowed to modify a path or not but it has also the function to log an user in and returning the data of the currently logged in user.

'usrs':
```lua
lib.perm.usrs.addUser(name, password)
-- Needs two strings and tries to add that user (doesn't need root privilege)
-- Returns true or false and "exists"

lib.perm.usrs.removeUser(name, rootpw)
-- Tries to remove the specified user using the root password or skips the password check if root is logged in
-- When returning false:
--    "string, string expected" - Self explanatory
--    "can not delete root" - User tried to remove root
--    "wrong password" - User entered the wrong root password
-- 'nil' means that the user was not found.
-- Does need root privilege

lib.perm.usrs.checkRootPw(password)
-- Checks whether the given password is the correct password for root
-- Returns true or false

lib.perm.usrs.changePw(name, oldpw, newpw)
-- Returns nil if wrong arguments (+ "User does not exist." if the user doesn't exist)
-- Returns false if the old password is wrong
-- Doesn't need root privileges

lib.perm.usrs.changeName(oldname, newname, password)
-- Returns nil if wrong arguments (+ "User does not exist." if the user doesn't exist)
-- Returns false with "Can't change root" or "Wrong Password"
-- Returns "exists" if the new name already exists

lib.perm.permission.check(path)
-- Checks if the current user is allowed to modify the path
-- Returns either "x" for read-only or "w" for full access

lib.pern.permission.login(name, password [, nohash])
-- Tries to log the specified user in
-- nohash disables automatic hashing which means you need to pass an already hashed password
-- Returns nil if wrong arguments or user doesn't exist
-- Returns true or false on success or failure

lib.perm.permission.saveOld()
-- Saves the current logged in user, this is mainly used in the sudo command

lib.perm.permission.reLog()
-- If an user has previously been saved, it switches back to that user (doesn't save the current one)

lib.perm.permission.getCurrentUser()
-- Returns the name and the hashed password of the current user

lib.perm.hashPw(password, salt)
-- Hashes a password using the given salt and returns the hash

```

