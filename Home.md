# Intro/Warning

Welcome to the concentrate wiki! 
: the wiki about that hellish amount of bad code you just downloaded.

Trying to use this program is quite probably going to end your will to live. The only good part about it is that if you die you may be as memefied as Padmé.

It's rubbish in so many levels it would be better to despair rather than fix it. It may even compile on your machine. I wouldn't run it if it ever compiled

# Requirements

To run it you need a Linux OS. The program needs some POSIX functions and makes a bunch of system calls. It has run as correctly as it can in Ubuntu 18.04, 20.04, 20.10 and 21.04 and, as it stands it is only checked in 21.04, but I am planning on making some tests in older stuff and in other OSes.

The targes would be:
- [ ] Open Suse Leap 15.3
- [ ] Open Suse Tumbleweed (just to check on a rolling release platform)
- [ ] Ubuntu 20.04
- [X] Ubuntu 21.04
- [ ] Fedora 34 (I am not fan of)

# Running it

Build and install with [meson](https://mesonbuild.com). A makefile might be added in the future but I'm really doubtful I will get around to it.

I would run ./concentrate -h until a help appears, which should be twice.