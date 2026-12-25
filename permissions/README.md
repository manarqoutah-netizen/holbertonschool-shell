# Shell Permissions

0-iam_betty: Switches the current user to the user betty.
1-who_am_i: Prints the effective username of the current user.
2-groups: Prints all the groups the current user is part of.
3-new_owner: Changes the owner of the file hello to the user betty.
4-empty: Creates an empty file called hello.
5-execute: Adds execute permission to the owner of the file hello.
6-multiple_permissions: Adds execute permission to the owner and group, and read permission to others.
7-everybody: Adds execute permission to the owner, group, and other users.
8-James_Bond: Sets no permissions for the owner and group, and all permissions for other users.
9-John_Doe: Sets the permissions of the file hello to 753.
10-mirror_permissions: Sets the permissions of hello to match the permissions of olleh.
11-directories_permissions: Adds execute permission to all users for subdirectories without changing regular files.
12-directory_permissions: Creates a directory called my_dir with permissions 751.
13-change_group: Changes the group owner of the file hello to school.
14-change_owner_and_group: Changes the owner to vincent and the group owner to staff for all non-hidden files and directories in the working directory.
15-symbolic_link_permissions: Changes the owner and group of the symbolic link _hello to vincent and staff without affecting the original file.
16-if_only: Changes the owner of hello to vincent only if the current owner is guillaume.
