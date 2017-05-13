Welcome to the PreyRun wiki!

## Installation
- Download [PreyRun.rar](https://github.com/CppAndre/PreyRun/releases/download/V1.0.4/PreyRun.rar) or [PreyRun - without configs.rar](https://github.com/CppAndre/PreyRun/releases/download/V1.0.4/PreyRun.-.Without.config.files.rar)
- Extract the file from the archive somewhere (game00.pk4, description.txt, ...)
- In your Prey root folder (where Prey.exe and PreyDed.exe are located) create a new folder called 'PreyRun'
- Copy the files you have extracted previously to the newly created sub folder 'PreyRun'
- Your folders shoud look something like [this](https://imgur.com/a/4SxWX)

## Useful stuff
Open the console (*ctrl* + *alt* + *^*) and type `pr_hud_timer 1` and hit *ENTER* now when you load a map you shoud see the in-game timer, you can control the timer with `pr_timer_start`, `pr_timer_stop` and `pr_timer_reset`.

Setting `pr_timer_autostart` and `pr_timer_autostop` to 1 will automaticly start and stop the timer on run start and end which is defined by `pr_timer_methode`.

Setting `pr_disablejukeboxes` will mute all jukeboxes. Which shoud help if you plan to upload you runs to youtube especially if your living in Germany.

## Starting an RTA run
- Set `pr_timer_methode` to `0`
- Set `pr_timer_autostart` and `pr_timer_autostop` to `1`
- If you had your timer running you shoud reset it with `pr_timer_reset`
- Load a savegame which is **BEFORE** you gain control over tommy. You can use [this](http://www.file-upload.net/download-12027635/RunStart.rar.html) savegame if you want

To simplify this process you coud use a reset bind which coud look something like this:

`bind "o" "pr_autojump 0; pr_timer_autostart 1; pr_timer_autostop 1; pr_timer_methode 0; pr_timer_reset; loadgame runStart"`