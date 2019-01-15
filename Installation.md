This guide will explain how to install OpenJVS onto a Raspberry Pi. The guide assumes you have some sort of Debian based distribution on your Pi, and that you have SSH/Physical access to the Pi and can type commands to it.

1. Install the required software on your Raspberry Pi to run OpenJVS

```
sudo apt install build-essential git evtest
```

2. Clone the OpenJVS repository where the code is stored.

```
git clone https://github.com/bobbydilley/OpenJVS
```

3. Install the OpenJVS project onto your system

```
cd OpenJVS/scripts
./install
```

That's it! Its that simple to install OpenJVS on your system. Please take a look at the configuration page, and the operation page to learn how to startup and use OpenJVS.