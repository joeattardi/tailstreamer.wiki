TailStreamer includes support for user authentication. The usernames and passwords are stored in the `tailstreamer.yml` file. The passwords are stored in a hashed format, using the BCrypt hashing function.

# Encrypt Password
To add a new user, you must first encrypt the password. This can be done by launching TailStreamer with the `--encryptPassword` option, followed by the password you want to encrypt. TailStreamer will output the encrypted password:

    bin/tailstreamer --encryptPassword myPassword
    $2a$10$7iPPzIEGfV8NMXurZcWalOef6uwDC/AiJMXZOpDpqn4zeBh9m8JvW

# Add User
Copy the encrypted password to your clipboard, then edit `tailstreamer.yml`. If you haven't added any users yet, you will need to add an `auth` section containing a `users` section. After that, add a new user by specifying the user name and pasting the encrypted password. It should look like this:

    auth:
        users:
            -username: joe
            -password: $2a$10$7iPPzIEGfV8NMXurZcWalOef6uwDC/AiJMXZOpDpqn4zeBh9m8JvW

Restart TailStreamer, and you can log in as the newly added user. 

If no users are configured, then no login screen will be shown.
