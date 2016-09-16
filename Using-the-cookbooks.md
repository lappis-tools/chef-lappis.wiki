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
TO DO