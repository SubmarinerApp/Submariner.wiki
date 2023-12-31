Submariner and the Apple frameworks it relies on will print messages via structured logging. This is useful for helping developers determine possible cause of an issue.

## Narrowing down messages

When you open Console (it's in the Utilies folder, under Applications), you'll get a window like this:

![Screenshot 2023-12-30 at 11 31 38 PM](https://github.com/SubmarinerApp/Submariner/assets/3161292/bebb7b8a-af42-4bcc-b3a3-13616571fad8)

You'll want to start streaming, and already, you can see the output from every application on your system. This is obviously pretty unmanageable, so we'll want to filter to the messages we want. In the search box in the top right, the most obvious filter you'll want to add is `process:Submariner`. This will include everything Submariner does, including in Apple frameworks. Note when you add a parameter like that to the search, it'll become a token that's no longer plain text, like so:

![Screenshot 2023-12-30 at 11 42 59 PM](https://github.com/SubmarinerApp/Submariner/assets/3161292/23559130-2f8c-459b-baa1-bc85bf014282)

If the issue you're having is something specifically Submariner does, you'll want to filter further. We can specify Submariner's internal bundle ID (unique for each app/framework) with `subsystem:fr.read-write.Submariner`.

Messages have different severity levels. By default, only warnings and errors are shown. From the Action menu, you can include info and debug messages, the latter being even more verbose.

![Screenshot 2023-12-30 at 11 36 16 PM](https://github.com/SubmarinerApp/Submariner/assets/3161292/021a6472-d464-4f12-bb0a-e57a35056c9c)

## Sharing

To do something with these messages, you need to select them. You can just select specific messages, or do a select all. Then, you can copy the messages with Command+C.

If you're pasting into a GitHub comment, please put them in a code block - the Markdown syntax for that is to put a line with three grave characters above the first line and below the last line.

## What's with the `<private>`?

Some things are useful for developers to look at, but can include PII or other secrets like passwords. The structured logging framework in macOS lets you mark some strings as sensitive, so that they won't be included in logging for end users, but still useful for developers. This way, you should be able to safely copy things when you select all messages.

If you really want to see these, the output window in Xcode for a self-built version will always include the sensitive information.
