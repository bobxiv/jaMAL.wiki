# Managing Accounts

In jaMAL you can manage all the users accounts that you want at the same time. Each user account have the user's anime list and manga list.

The users account information will be saved in the default application's folder for the given platform inside a folder named "userCredentials". Each user account informatiion will be stored in an encrypted filed (acc extension) named with the username of the account that it stores. The stored information consists of the username and password.

***
## Create new account
To create a new account you need the username and password of the user. Note that from jaMAL you cannot create a new MAL user account! Only use an existing one.

```C#
Account user = new Account("username", "password");
```

***
## Verify account
To verify the account information use VerifyAccount method.

```C#
if( user.VerifyAccount() )
    Console.WriteLine("Verification accomplish!!! :D");
else
    Console.WriteLine("Verification failed :(");
```

***
## Load saved accounts
To load all the sored accounts use the static method LoadCredentials. You will have to give the method the same key used to save all the accounts.

```C#
IList<Account> accounts = await Account.LoadCredentials("your application key");

foreach(Account account in accounts)
    Console.WriteLine(account.ToString());
```

***
## Save account
To save a user account information call the SaveCredentials method. Remember to give the same application key that will be used to load the account.

```C#
user.SaveCredentials("your application key");
```