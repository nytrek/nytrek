# Erick (nytrek)

I'm from Monterrey, Mexico, and I do offensive security. Mostly that means
breaking things in CTFs and labs, then reading the vulnerable code until I can
say exactly why it broke and what the fix is.

So far that has been web apps, networks and anything with a model inside it.
Next on the list is cloud (AWS and Azure), with red teaming as the goal.

## Writeups

Everything goes into [security-writeups](https://github.com/nytrek/security-writeups).
The ones I'd point someone to first:

- [Cypheron](https://github.com/nytrek/security-writeups/tree/main/tryhackme/cypheron) (Insane). A trojaned PyTorch model that runs code the moment the server loads it, and a second room where the model is never touched and the pipeline around it is the target.
- [Operation Reroute](https://github.com/nytrek/security-writeups/tree/main/tryhackme/operation-reroute) (Hard). Announcing a more specific BGP prefix so a victim's DNS queries come to me instead of the real resolver.
- [Frankesqwen](https://github.com/nytrek/security-writeups/tree/main/tryhackme/frankesqwen) (Hard). A flag memorized in an LLM's weights. Asking for it is refused; asking what the model can do leaks it.
- [IronHold](https://github.com/nytrek/security-writeups/tree/main/tryhackme/ironhold) (Hard). Whitebox: default credentials, SQL injection, mass assignment, then RCE through Java deserialization.

Flags and room credentials are redacted. The method is all there.

## Things I built

- [spicetify-nebula](https://github.com/nytrek/spicetify-nebula): a glass theme for Spotify that takes its colors from the album cover, with karaoke-style lyrics.
- [mapache](https://github.com/nytrek/mapache): a terminal tool for Windows that frees up space, uninstalls programs cleanly, audits security settings and applies hardening you can undo. Python, no dependencies, English and Spanish.
- [caelestia-autoinstall](https://github.com/nytrek/caelestia-autoinstall): unattended installer for the Caelestia dots (Hyprland + Quickshell) on Arch-based distros.
- [subnet-calculator](https://github.com/nytrek/subnet-calculator): IPv4 subnetting in the terminal, showing the magic-number steps instead of only the answer.

## What I use

Linux with Hyprland, Bash and Python for almost everything, and Burp Suite,
Nmap and Wireshark when something has to be taken apart.

## Elsewhere

- TryHackMe: [nitrox](https://tryhackme.com/p/nitrox)
- Other links: [guns.lol/nytrek](https://guns.lol/nytrek)
