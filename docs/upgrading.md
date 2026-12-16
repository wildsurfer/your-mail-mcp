# Upgrading from 0.6.x

Pull the image or download the new binary, and restart. The accounts file, the
environment variables and the index stay as they are.

`text` answers differently, which can affect a script or a prompt that depends
on its output.

When a message has both an HTML and a plain version, `text` returns the HTML
converted to text. Before, it returned the plain version, which in some mail is
only a stub or has errors in it. The plain version still comes back when it is
longer and has no style sheets or tags in it. `show` returns it in every case.

Links in converted HTML are numbered, and their addresses are listed at the
end of the result. Long runs of spaces are cut.

The headers and the part list have a simpler format. They no longer follow the
text output of notmuch, with lines such as `header{` and `part{ ID: 1`.

Coming from 0.5.x, read
[the notes for that upgrade](https://github.com/wildsurfer/your-mail-mcp/blob/v0.6.0/docs/upgrading.md)
too.
