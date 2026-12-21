# Hi, I’m jun945

I build small projects that run offline. Two questions behind my recent work: how much game can fit in a browser without a game engine, and how much can one hour of data tell us about the rest of launch day?

用 JavaScript 做离线小游戏，用 Python 探索数据预测。下面两个项目都不需要安装第三方库。

## [Neon Breaker](https://github.com/jun945/neon-breaker) · JavaScript / Canvas / Web Audio

[![Neon Breaker gameplay](https://raw.githubusercontent.com/jun945/neon-breaker/main/screenshots/2-play.jpg)](https://github.com/jun945/neon-breaker)

A six-wave brick breaker with synthesized sound. Break four bricks in a row to increase your score multiplier. The final core takes 30 hits.

**[Play online · 在线试玩](https://jun945.github.io/neon-breaker/game/)** · [Run it locally](https://github.com/jun945/neon-breaker#play) · [Explore the physics](https://github.com/jun945/neon-breaker/blob/main/game/src/world.js) · [See how the sound works](https://github.com/jun945/neon-breaker/blob/main/game/src/audio.js)

## [GTA VI Twitch Forecaster](https://github.com/jun945/gta6-forecaster) · Python 3.13

A forecasting experiment for launch-day Twitch viewership. The model gives more weight to games with similar opening-hour viewer counts, then uses the first hour of live data to estimate a range of viewer counts for each following hour.

[Read the model](https://github.com/jun945/gta6-forecaster/blob/main/main.py) · [Run the included example](https://github.com/jun945/gta6-forecaster#run-it)

---

Feedback in English or Chinese is welcome. If you find a gameplay bug, please include your browser, device and the wave where it happened.
