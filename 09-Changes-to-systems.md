Recently a customer engaged us to setup HTTPS on their system. I've done this before but normally at the installation stage of a project rather than after a system has been in production for some time. Change was drafted and accepted, I attempted the work late last year (Dec 2020). 

The change failed. One of the requirements was to disable all protocols apart from TLS1.2 which then stopped the Apache service from running. On closer investigation, the version we had installed didn't support this so another change was drafted to upgrade them to one that was, 2.2.29.

I attempted this change on Monday, for some bizare reason I went for the latest version of Apache I had rather than the one that I'd documented. This failed dramatically, removing access to a number of components of the gui and leaving me with a bit of a sweat. Support case raised with the manufacturer and through a combination of this and reviewing error/event logs I managed to fix it, removing the offending version and installing the correct version. I attempted to apply the update to the correct version but this failed, back to my support ticket.

I had a remote session with an engineer this morning, they identified that the update didn't have a command in it to update the version number. The upgrade had actually worked! However, the configuration still wouldn't support TLS1.2 as the required version of OpenSSL hadn't been bundled, leaving us at square 1.

The only way that this can now progress is for the latest version of Apache to be installed. For this to happen they have to update their base software. However, the pre-reqs for this exceed what their server is capable of so they need a hardware refresh, over the whole estate. Over to their account manager.

My learnings?
1) Follow the change control.
2) There may be dependencies you're not aware of, does it hurt to run it past the manufacturer as a RFI? No, it doesn't. It may add some time but that's time I'd have saved.
3) Don't panic, there's always a way to fix things. Even if it is going to be a significant piece of work. Better to resolve then leave it broken.