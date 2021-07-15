# Intro/Warning

Welcome to the concentrate wiki!
The wiki about that hellish amount of bad code you just got your hands on.[^1]

It's rubbish in so many levels it would be better to despair rather than fix it. It may even compile on your machine. I wouldn't run it if it ever compiled

[^1]: Previously there was an insensitive suicide joke here. I apologize for it. If you are struggling with suicidal thoughts you may need to [get](https://ibpf.org/resource/list-of-international-suicide-hotlines/) [help](http://www.suicide.org/international-suicide-hotlines.html). Please do get it.

# Requirements

To run it you need a Linux OS. The program needs some POSIX functions and makes a bunch of system calls. I am planning on making some tests in older stuff and in other OSes.

The targets would be:
- [ ] Open Suse Leap 15.3
- [ ] Open Suse Tumbleweed (just to check on a rolling release platform)
- [ ] Ubuntu 20.04
- [X] Ubuntu 21.04
- [ ] Fedora 34 (I am not fan of)

# Running it

Build and install with [meson](https://mesonbuild.com). A makefile might be added in the future but I'm really doubtful I will get around to it.

I would run ./concentrate -h until a help appears, which should be twice.