## Crontab

To update dynamic address automatically I am using cron to do it on reboot and every 3 hours. I am using www.dy.fi service for dynamic DNS. That service is available for Finnish users only. There are similar services available and instructions how to use cron with them.

At the end of file add after following line
> # m h  dom mon dow   command

    # set DNS at bootup
    @reboot curl -D - --user xxx@email.fi:password -k https://www.dy.fi/nic/update?hostname=myhostname.dy.fi
    # update DNS every 3 hours
    00 */3 * * * curl -D - --user xxx@email.fi:password -k https://www.dy.fi/nic/update?hostname=myhostname.dy.fi

For some reason which I haven't been able to find out yet Raspberry Pi tend to freeze sometimes and to prevent that I reboot RPi every night at 05:00

    # reboot every day at 05:00
    00 5 * * * sudo reboot
