# Welcome to the signal-md wiki!

This is a regurgitation of my "[Signal to Markdown, anyone?](https://www.reddit.com/r/signal/comments/zecv0t/signal_to_markdown_anyone/)" post earlier today on r/signal.

`<disclaimer>`_I'm not a "real" Developer, more of a scripter in the dark_`</disclaimer>`

I'm creating this Signal to Markdown tool for myself but thinking it may (not) be useful to others.

## Why?

I wanted a way to keep my Signal chats within my notes folders where I use Obsidian and Markdown for everything.

I have a terrible memory so I rely on my notes a lot. I may also have ADHD (diagnosed decades ago) and love repetitive tasks that I can spend hours on. One such thing I do is manually archive my comms within my ego network into my own HAL tool built with PHP + MySQL. I know it's insane but I enjoy it. I don't use Facebook or Twitter to communicate with people in my ego network, mostly Signal, email, and LinkedIn messages (I'm older). Lately, I've been considering moving all of that network data into Markdown files and using [Obsidian](https://obsidian.md/) and/or [Dendron](https://www.dendron.so/)/VSCode to navigate since they are so fast.

## How did I get this silly idea?

A friend has a Matrix server and told me about https://signald.org/ which acts as a bridge to Signal. This got me thinking that I could use that to get my messages. It turns out that with its `subscribe` command, `signald` dumps everything to JSON and it exports the attachments too (without a file suffix).

## What have I done so far?

First, I installed `signald` on Docker on Unraid, pointing the output outside of the container to a mounted folder, and figured out how to link it to my "account". I then created a 2-line bash script that runs the `subscribe` command and then every 10 seconds moves the data to a sandbox. After studying a whack of the resulting `signald` JSON messages and comparing their contents, I was able to think how I could mark them up.

## How does it work?

This configurable Python script post-processes the JSON output and attachments from `signald`. 

## How do I use it?

This script doesn't do anything unless it has a JSON output file and attachments from [signald](https://signald.org/). So, that's the first place to start.

See the `docs\guide.md` for instructions on how to configure the script. 

## Final thoughts

This first version doesn't remove or edit the original `signald` JSON output file but my thinking is a future version of the script will remove rows as it processes them so any messages that need to be redacted/excluded are never seen again. 

This initial push is a cleaned-up version of a private one I've worked on for a few weeks. I created config files with example data which needs to be edited. Over time I think I can auto-populate some of this from messages to make it easier or provide a simple UI to do the config.

I'm not completely finished but it's working pretty well, i.e. I'm not moving the files to their final resting place and deleting the source JSON file just yet. I have it dealing with Signal groups as well. One feature I want to include is a way to keep some messages off-the-record maybe with a `#otr` tag.

The best part of this will be that I can use Signal's **Note-to-Self** future and this tool will treat those in a special way, i.e. by appending the messages and media into my Obsidian Daily Notes files.
