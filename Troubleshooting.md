I don't have any specific guidance to give today, but as users run into issues, I'll document the results here.

When you run into problems, enable [debug mode](https://github.com/johnwargo/pi-remind-hd-notify/wiki/Configuration#debug_mode) so you can watch what's happening as the application runs. Submit an [issue](https://github.com/johnwargo/pi-remind-hd-notify/issues) when you run into problems and I, or other users, will respond.

I also recently added a file logger which sends `debug` output to a file called remind_log. The app keeps 7 days of log files, rotating every day at midnight. Look in the project folder for the files.