# FAQ & Troubleshooting (Servatrice server related)
This page will list all frequently asked questions by the admins of Cockatrice servers (Servatrice) with appropriate answers, supplemented by a section about troubleshooting.

**Frequently Asked Questions (FAQ)**
* *(nothing here yet)*

<br>

**Troubleshooting**
* [Newly created server rooms don't show up in the `Server` tab](https://github.com/Cockatrice/Cockatrice/wiki/Servatrice-FAQ---Troubleshooting/#newly-created-server-rooms-dont-show-up-in-the-server-tab)

___
## Newly created server rooms don't show up in the `Server` tab

After properly creating your room(s), they show up in the SQL database. You still need to restart the server to make Servatrice poll these new entries from the database. Now the server room list in the `Server` tab should include all new rooms.

## My server doesn't have enough entropy after installing `servatrice`

Servatrice does a lot of calculations with random numbers, which can decrease the amount of entropy available to the system. If your system has low entropy (less than 1000), you'll want to install [`rng-tools`](https://wiki.archlinux.org/index.php/Rng-tools), which uses your motherboard's [TPM](https://en.wikipedia.org/wiki/Trusted_Platform_Module) to generate new entropy. If your motherboard doesn't have a TPM (it probably has one if it's from 2006 or later) you can install [`haveged`](https://wiki.archlinux.org/index.php/Haveged).

You can check the amount of entropy available with `cat /proc/sys/kernel/random/entropy_avail`