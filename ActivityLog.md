#logset

###Options

@checks.is_owner()

pass_context = True

###Usage

    !logset <command> [command_options]

Change activity log settings.

>#dm
>
>###Usage
>
>>    !logset dm [on_off]
>>
>>Log direct messages?
>
>#everything
>
>###Usage
>
>>    !logset everything [on_off]
>>
>>Global override for all logging.
>
>#channel
>
>###Options
>
>>pass_context=True, no_pm=True
>
>###Usage
>
>>    !logset channel <on_off> [channel]
>>
>>Sets channel logging on or off.  Optional channel parameter. To enable or disable all channels at once, use `!logset >server`.
>
>#default
>
>###Usage
>
>>    !logset default [on_off]
>>
>>Sets whether logging is on or off where unset.  Server overrides, global override, and attachments don't use this.
>
>#server
>
>###Options
>
>>pass_context=True, no_pm=True
>
>###Usage
>
>>    !logset server <on_off>
>>
>>Sets logging on or off for all channels and server events.
>
>#attachments
>
>###Usage
>
>>    !logset attachments [on_off]
>>
>>Download message attachments?
>>
>>__I haven't examined this yet to make sure it's safe!!!__
>
>#events
>
>###Options
>
>>pass_context=True, no_pm=True
>
>###Usage
>
>>    !logset events <on_off>
>>
>>Sets logging on or off for server events.