# Upgrading from 0.5.x

Pull the image or download the new binary, and restart. The accounts file, the
environment variables and the index stay as they are.

Three tools answer differently, which can affect a script or a prompt that
depends on their output.

`show` and `thread` leave HTML bodies out. They return the headers, the
plain-text body and the list of parts, and a reply that left an HTML body out
starts with a note that says so. Set `html` to true to get the markup as
before.

`text` adds every HTML body that has no plain version, converted to text, after
the plain text. Before, it skipped the HTML body of a message that also had a
plain footer or a `.txt` attachment. In HTML messages it also keeps the headers
as they are, with the sender's address.

`show` and `text` no longer have the `include_excluded` parameter. They read
one message by its id, also from junk and trash, so it never had an effect
there. A call that still sends it fails with `unexpected additional
properties`. A client that keeps an old copy of the tool list has to load the
list again. The other tools that had the parameter keep it.

Coming from 0.4.x, read
[the notes for that upgrade](https://github.com/wildsurfer/your-mail-mcp/blob/v0.5.1/docs/upgrading.md)
too.
