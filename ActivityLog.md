#dm

    !logset dm [on_off]

Log direct messages?

#everything

    !logset everything [on_off]

Global override for all logging.

#channel

    !logset channel <on_off> [channel]

Sets channel logging on or off.  Optional channel parameter. To enable or disable all channels at once, use `logset server`.

#default

    !logset default [on_off]

Sets whether logging is on or off where unset.  Server overrides, global override, and attachments don't use this.

#server

    !logset server <on_off>

Sets logging on or off for all channels and server events.

#attachments

    !logset attachments [on_off]

Download message attachments?

__I haven't examined this yet to make sure it's safe!!!__

#events

    !logset events <on_off>

Sets logging on or off for server events.