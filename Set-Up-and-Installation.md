# Set Up and Installation

Works under the assumption you have git, go, and mysql all set up and ready to use. So once the project is cloned you can follow along from here. Plus most of these instructions will be for Arch Linux. I have not confirmed the steps are the in any way shape or form the same or different for other *NIX distros. 

### MySQL
First make sure you have an running MySQL instance that you can hit with data in it. If it does not have data in it, we can still add data in it via POST requests (or manually). For local development we're using a .env file. You will have to source it with the required fields populated before you can make your connection to the MySQL instance.

- `DB_NAME`
- `DB_HOST`
- `DB_PORT`
- `DB_USER`
- `DB_PASSWORD`

then `source .env`

Now for MySQL


- Check Status
```
systemctl status mysqld
```

- If its not started then

```
systemctl start mysqld
```

- If you need to log in

```
mysql -u root -p
```

It should now be in a workable state for the Go API Server

### API Server

Build the project and run it

```
go build && ./go-server
```

And that's it. It's now running on 'localhost:8080'. You can go there in your browser and see some sort of "Welcome from Go-Server" message.

You can curl it via `curl -i localhost:8080` and get the same message

###### Lets get some data

So assuming you have data in your database this should work. Otherwise you can skip import your own data how ever you want, or skip to just posting the data.

```
curl -i localhost:8080/todo
```

That should return json of all your todo entries. Or you can visit it in your browser.


