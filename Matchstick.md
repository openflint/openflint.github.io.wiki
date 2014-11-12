## [Matchstick](http://matchstick.tv)
Matchstick is the first reference product using [Flint](/openflint/openflint.github.io/wiki) technology, and also the product is the world's first open software and hardware HDMI streaming stick based on [Firefox OS](https://www.mozilla.org/en-US/firefox/os/). Flint using Firefox OS as its first supported OS is because of the great HTML5 web app support on Firefox OS.
### Matchstick Architecture
![Matchstick Architecture Chart](http://openflint.github.io/assets/images/matchstick-arch.png)  
* Matchstick provides settings apps on multiple platforms for [user setup](http://matchstick.tv/setup). The Config Daemon running in the dongle to serve the setting requests and forward it to the Home Screen to perform real settings.
* The Fling Daemon is the core service of [Flint](/openflint/openflint.github.io/wiki). Gaia System app communicates with it to perform the receiver app management.
* Receiver apps include common web apps, and privileged Firefox OS apps

### Developers Guide
* [Building Your Apps](Developers Guide for Flint)
* [Flashing Instructions](Flashing Instructions for Matchstick)
* [Build Your Matchstick](Build Your Matchstick)
* [Flashing Your Build](Flashing Your Build)
* [Setup USB Mode](Setup USB Mode for Matchstick)