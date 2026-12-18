Every file and folder on O2 has an **owner**, a **group**, and a set of permissions that control what the owner, the group, and everyone else can do with it.

Who can access your new files depends on *where* you create them:

* **Lab storage** (e.g. `/n/data1/.../lab`): new items usually get your lab group, and the lab folder itself keeps non-members out. By default, you can edit your files, and lab members can read them.
* **Personal scratch** (`/n/scratch/users/...`): new items usually get your *personal* group (e.g. `jsmith.group`), not your lab group, so labmates may not be able to open them until you change the group (see below).

Always check with `ls -l` rather than assuming. You are the only one who can edit files and folders you create, unless you change that.

When you collaborate on a project, you may want to give labmates read access, or write access. This short guide covers how to look up, read, and change permissions on O2.

## Looking Up Permissions

```
ls -l                  list files in the current folder
ls -ld <my_folder>     show the folder itself, not its contents
```

Example output:

```
drwxrws--- 2 jsmith hpc_allard 4096 Sep 24 14:42 my_folder
-rw-r--r-- 1 jsmith hpc_allard 1200 Sep 24 14:42 data.txt
```

The columns are: permissions, number of links, **owner**, **group**, size, date modified, name.

## Reading Permission Codes

The **first character** is the type:

```
d = directory (folder)    - = regular file    l = symbolic link (shortcut)
```

The **next 9 characters** are three sets of three:

```
[owner] [group] [everyone else]
```

Each set can contain:

* `r` = read (open a file; list a folder's contents)
* `w` = write (change or delete a file; add, rename, or remove files in a folder)
* `x` = execute (run a file as a program; **enter** a folder)
* `-` = not allowed

A lowercase `s` in the group set (e.g. `rws`) means the folder has the "setgid" flag: new files and folders created inside inherit the folder's group instead of the creator's personal group. This is what keeps shared folders shared. A lowercase `s` also includes `x`. A capital `S` means the flag is set but `x` is missing.

Example: `drwxrws---`

```
d    = folder
rwx  = owner can read, write, and enter
rws  = group can read, write, and enter (new items inherit the group)
---  = everyone else is locked out
```

Example: `-rw-r--r--`

```
-    = regular file
rw-  = owner can read and edit
r--  = group can read only
r--  = everyone else can read only
```

### Important Rule: The Whole Path Matters

To reach a file, you need `x` on **every folder** leading to it. If a parent folder blocks you, it doesn't matter how open the file is. Check a full path with:

```
namei -l /full/path/to/folder
```

This lists the permissions, owner, and group of every folder along the path. Look for the first one that is missing `x` for you or your group.

## Changing Permissions with `chmod`

Format: `chmod [who][+ or -][what] [file or folder]`

```
who:   u = owner   g = group   o = everyone else   a = all
+      adds a permission
-      removes a permission
what:  r, w, x
```

Examples:

```
chmod g+r data.txt      let the group read the file
chmod g+w data.txt      let the group edit the file
chmod g-w data.txt      take away group editing
chmod o-rwx my_folder   lock everyone else out
chmod -R g+rwX folder   do it for the folder AND everything inside
```

In the last example, `-R` means recursive (everything inside the folder). Capital `X` adds "enter" to folders without making ordinary files executable.

Only the **owner** of a file or folder can change its permissions.

## Changing the Group with `chgrp`

Permissions only apply to the **one group** shown in `ls -l`. To share with your lab, the folder's group must be your lab group.

```
id -nG                       list the groups you belong to
id <username>                list another user's groups
chgrp -R hpc_allard folder   set the group (you must be a member of it)
```

`hpc_allard` is the Allard lab's group. Other labs should use their own group, which you can find with `id -nG` or by running `ls -ld` on your lab's folder. If a group name has a space, put it in quotes.

## Share a Folder with Your Lab

```bash
# 1. Define the directory you want to share
DIR=/path/to/folder

# 2. Set the folder's group to your lab group (including everything inside)
chgrp -R hpc_allard "$DIR"

# 3. Give the group read/write access (use g+rX for read-only)
chmod -R g+rwX "$DIR"

# 4. Make new subfolders inherit the group
find "$DIR" -type d -exec chmod g+s {} +
```

Then check it:

```bash
ls -ld "$DIR"        # should look like drwxrws--- ... hpc_allard
namei -l "$DIR"      # make sure every parent folder lets the group through
```

### Sharing from personal scratch

Your top-level scratch folder (`/n/scratch/users/<letter>/<your_id>`) may block everyone but you. To let others pass through to a shared subfolder, without being able to list your other files, run:

```bash
chmod o+x /n/scratch/users/<letter>/<your_id>
```

Scratch doesn't support ACLs (`setfacl` fails with "Operation not supported"), so you can only share with a whole group, not a single named user.

## Tips

* Read-only sharing is safer: use `g+rX` instead of `g+rwX`.
* Never use `chmod 777`. It gives everyone write access.
* Files created later may not be group-writable. Run `umask 002` in your session or job script, or re-run the `chmod` command afterward.
* `chgrp -R` and `chmod -R` don't follow symlinks. If a shared folder contains links to files elsewhere, the people you share with need access to the targets too.
* "Operation not permitted" usually means you don't own the file. Ask the owner or your PI.
* "Permission denied" means a permission is missing on the file or on a folder in its path. Run `namei -l` on the path to find which one.
* Scratch (`/n/scratch`) is temporary and not backed up. Files not modified for 45 days are deleted. Keep important data in `/n/data1` or `/n/groups`.