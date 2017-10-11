Pogo supports multiple user accounts, and while there is no way (currently) to cordon off sections of the admin interface or marking who published which episode (these are coming), you can safely add users without giving everyone a single password.

Users are stored in the `assets/config/users.json` file, with plaintext usernames and bcrypt-encrypted passwords. Until user management is implemented, these need to be manually inserted - luckily due to the way the authentication method is constructed, this can be done on the fly without restarting Pogo.

I recommend using [this bcrypt calculator](https://www.dailycred.com/article/bcrypt-calculator) to generate your password hash while user management is implemented - use 4 rounds for the time being. Then add it to your `users.json` file.

```json
{
    "admin": "$2a$04$lXg/.mHGlilJH2ASz5aOfOSCo.fphC2hA2yp4f4ZmoKk9FJmh.Vfy"
}
```