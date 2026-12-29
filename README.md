# Example static site

A small static site you can put online from your own computer with
[Ductly](https://ductly.io), without a hosting provider. It is three HTML pages,
one stylesheet and a few SVG images, with no build step.

![A laptop on a desk at night, with a cable running from it out of the window](site/images/desk.svg)

## Put it online

You need Git and a macOS, Linux or Windows computer. A free Ductly account is
created along the way if you don't have one.

### 1. Clone the repository

```bash
git clone https://github.com/ductly/example-static-site.git
cd example-static-site
```

To look at the site first, open `site/index.html` in your browser.

### 2. Install Ductly

On macOS or Linux:

```bash
curl -fsSL https://app.ductly.io/install | sh
```

If the installer prints a line to add to your `PATH`, do that and open a new
terminal.

On Windows, with Python 3.10 or newer (this also works on macOS and Linux):

```bash
pip install ductly
```

Check that it worked:

```bash
ductly --version
```

### 3. Serve the site

```bash
ductly files ./site
```

The first time, Ductly opens your browser so you can sign in or create an
account, then approve the command line tool. With a new email and password
account, you also click a link in a verification email. After that the tunnel
starts by itself, and you won't need to sign in again on this computer.

### 4. Open your address

Ductly prints a public address:

```text
Ductly   ● Online
Forwarding   https://brave-otter.via.ductly.io  →  localhost:52431
```

Yours will have a different name. Open it on your phone or send it to a friend:
the site is online. Each request appears in the terminal as it arrives.

This is your account's permanent URL, so it is the same each time you run
`ductly`. If you already have a tunnel running on it, the second one gets a
temporary URL instead.

### 5. Change something

Edit the heading in `site/index.html`, save the file and reload the page. The
change is already live.

### 6. Take it offline

Press `Ctrl+C` in the terminal. Run `ductly files ./site` to bring it back.

## Good to know

- **The site is online only while the command is running.** If your computer
  sleeps or disconnects, visitors can't reach it. To keep a site up, run the
  command on a machine that stays on.
- **Everything in the folder you share is public, including hidden files.**
  That is why the pages are in `site/`. Sharing the repository root would also
  publish its `.git` folder.
- **The free permanent URL includes 1 GB of data transfer a month.** See
  [pricing](https://app.ductly.io/pricing) for more.

## Options

**No browser on the machine?** Create an API key in the
[Ductly portal](https://app.ductly.io), then sign in with it before step 3:

```bash
ductly auth login --with-key
```

**Only for certain people?** Use a temporary URL with a password:

```bash
ductly files ./site --temporary --password "choose-a-password"
```

**Want to choose the name?** Buy a permanent URL in the portal (a one-time
charge), then pass it:

```bash
ductly files ./site --hostname myapp.via.ductly.io
```

Custom domains and password protection on permanent URLs are covered in the
[documentation](https://app.ductly.io/docs).

## What's in here

```text
site/
├── index.html           Home
├── how-it-works.html    How a request reaches your computer
├── make-it-yours.html   Editing the site or serving your own
├── style.css
└── images/
    ├── desk.svg
    ├── request-path.svg
    └── favicon.svg
```

To serve a different site, point the command at its folder, for example
`ductly files ./dist`.
