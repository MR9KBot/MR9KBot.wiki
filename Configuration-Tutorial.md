# Configuration Tutorial
This tutorial will teach you to set up the config.py file MR9KBot needs to log in to whatever server you will run it on.

## Step 1: Create config.py
Run:

    cp config-skel.py config.py

## Step 2: Editing the configuration
The values in this file are loaded by MR9KBot at startup.

### SERVER
The domain name of the server, i.e; "irc.badnik.net"

### PORT
The port the server is listening on, ususlly 6667.

### NICK
The nick the bot will use.

### PASS
The password the bot will use. If you don't use a password to log in to IRC, leave this blank.

### USER
The ident the bot will use, i.e; "SmugMugs"

### REALNAME
The realname the bot will use, i.e; "Yo, wassup?"

### CHANNELS
A Python list of channels, minus the "#" at the beginning.

### OWNER
The nickname of the owner.
