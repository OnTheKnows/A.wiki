net user (username) /expires:never
wmic useraccount where name=”username” set PasswordExpires=False