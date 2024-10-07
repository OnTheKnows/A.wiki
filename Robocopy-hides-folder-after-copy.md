This worked instead: attrib -h  -s  -a [ Drive : ][ Path ].

For example: attrib -h  -s  -a "C:\My hidden folder".

Use those commands in a command prompt to stop robocopy from hiding your folder.

Alternatively, use /A-:SHA in the robocopy command to prevent the issue in the first place.

![image](https://github.com/user-attachments/assets/443af929-10f0-4d59-b53d-1ee3544b521f)
