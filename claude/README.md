# getshellway for Claude

Let Claude work on **your own computers and servers** through getshellway:
run commands, read and edit files, search, and follow long jobs. You do not open any ports.

## Set up

1. Sign in to your getshellway dashboard and follow the steps shown there on the computer
   you want to use (Windows, macOS or Linux).
2. Install this plugin and sign in to getshellway when Claude asks.
3. Ask "Which of my computers are online?"

## Try

- "Find the biggest files in my Downloads folder"
- "Check why the nginx service on my server is failing"
- "Is there enough free space on all my computers?"

Some screens and commands still use the short name `shellway`. It is the same service.

## What it can do on your computer

Your assistant acts only on the computers you connect, as your own user account. Depending on your plan
and the settings on each computer, it can:

- **Read:** list folders, read files, search by name or by text, list running programs, and take a
  screenshot or list open windows (these only look).
- **Change files:** create, edit, overwrite, move and rename files, copy a file between your own
  computers, and undo changes it made. Through commands it can also delete them.
- **Run commands:** any shell command your account can run, including installing software,
  restarting services, sending data over the network, and stopping programs. Long jobs can keep running in the background.
- **Download and open:** save a file from a web address, and open files or links on the computer.
- **Jobs and schedules:** run steps in the background or on a schedule, and email you (the account
  owner) when a job ends if you ask for it. Webhook tools send a short signed message to a web address you set.
- **Several computers:** run a fix on several of your own computers after a preview, and add or remove
  people in your own Fleet View workspace.
- **Tally:** write an entry you prepared into your own Tally company, where Tally tools are on.

It does not post anything publicly, make payments or change access to anyone else's accounts.

**No browser or screen control.** The server address in this plugin is the getshellway address made for
the Claude directory. It has no tools that click, type, open websites in your browser or control apps on your screen.

You can set read-only mode, allowed folders and blocked commands on each computer, and remove a
computer from your dashboard at any time. The assistant cannot change these rules.

## Where your data goes

The plugin has no scripts, hooks or bundled programs. It contains text instructions and the address
of one server, the getshellway MCP server. Requests and results pass through that server over an
encrypted connection. It is not end-to-end encrypted: the server handles each request in memory to
deliver it. The getshellway privacy policy, linked from this listing, explains what is kept and for how long.

## Who runs it

getshellway is operated by Sandeep Kumar Saini and Vijendra Saini. The files in this plugin use the MIT license.
