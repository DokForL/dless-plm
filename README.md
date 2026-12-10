## Dless-PLM

Dless-PLM is a fork of [Plasma Login Manager](https://github.com/KDE/plasma-login-manager), which in turn is a fork of [SDDM](https://github.com/sddm/sddm). The main issue with PLM is its exclusivity with Systemd, and no support for other init systems. Thus this project will focus on adding support, rather than stripping away Systemd completely.

## Systemd

TODO: Add other init systems support.

### Motivation

The main motivation for this fork is, almost entirely, is for it to run on distros that do not use Systemd. For example, I use Gentoo with OpenRC. This poses as an issue, as I personally dislike other display managers, or starting sessions myself from the terminal. I fell in love with PLM ever since it got implemented into CachyOS, the distro I mainly use for gaming.

The second trigger was my deep uncontrollable anguish at being forced to use C++ in anything. Don't get me wrong, C++ is objectively a good language, I just do not like reading it, developing software with it, or managing source code written in it. In the process of learning Rust, I took multiple challenges in writing software entirely on my own (LLM intervention pending, when I get lost on what to do). Thus, PLM will be rewritten in everyone's favorite language. 

### Getting started

Absolutely, unequivocally, and extremely unlikely that this project will reach stability within the next year. I doubt 'rust rewrite' and 'systemd-less' would entice support for this little fork. Help is appreciated, as long as it is not LLM text-block slop. I will genuinely not even care to read your commits if I see a wall of text.

### TODO: Configuration

### Testing the greeter

TODO: Docker???

### Uh???

Am I unique yet? Look everyone! I am rewriting existing software in Rust!
