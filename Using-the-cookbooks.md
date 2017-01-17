# Using the cookbooks

This section describes how to install and use Chake gem, a handler for Chef, to configure all the LAPPIS's services.

## Configuring workstation

The workstation is where you'll create and run any cookbook. You must have some packages and tricks to be able to use Chake. We'll describe here how to install, but you can check it out at [Chake's official repository](https://github.com/terceiro/chake)

#### Chake install

```bash
gem install chake
```

#### Generating SSH keys

The workstation's user must have a pair of keys. If you already have, skip this section.  
```bash
ssh-keygen
```
Then fill out the script questions.
Now you have a pair of keys on `~/.ssh` folder. It will be necessary to remotely access the server without typing your password.

#### Clone this repo
```bash
git clone https://github.com/lappis-tools/chef-lappis.git
```

We will explain how to use cookbooks later, now we have to configure the servers where the recipes will run.

## Configuring servers

The servers will be the place where Chef will run the specified cookbooks. Chake requires some configurations to access and run some commands inside the servers across ssh connection.  

Inside the virtual machine run the following commands

#### Create user
We use a common user named as lappis, so we have to create it first. Run as root.
```bash
adduser lappis
```

Skip the script's questions typing ```enter```

Add a passphrase to user lappis 
```bash
passwd lappis
```

#### Permissions for user lappis

User lappis must be a super user and the system should not ask for his passphrase when executing sudo commands.

```bash
cat >> /etc/sudoers << EOT
lappis ALL=(ALL) NOPASSWD:ALL
EOT
```

#### Only for RedHat like systems

You must comment requiretty at ```/etc/sudoers``` 
```bash
sed -i.bak 's/^\(Defaults\s*requiretty\)/#\1/' /etc/sudoers
```

#### Authorize workspace's lappis user to connect via ssh without typing passphrase
Into the workstation with lappis user, use the command ```ssh-copy-id``` to transfer its public key to the server virtual machine.

```bash
ssh-copy-id <virtual-machine-ip>
```

Type the passphrase for the user lappis of the virtual machine.To check if passwordless ssh is working for all machines, run:

```bash
rake check
```

If you want to login in a specific machine, run:

```bash
rake login:<machine_name>
```

#### Applying recipes to specific machine

On the lappis-chef project folder, run:

```bash
rake apply:<machine_name>
```

This will list all possible recipes to run on that machine. After that just type the recipe name, as show bellow 

```bash
chat::rocketchat
```

If you want to run all recipes, run:

```bash
rake converge
```

