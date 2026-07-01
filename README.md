## multistow
...is a small script that leverages GNU Stow for per-device dotfiles

Use it by copying over the `multistow` script to the root of your dotfiles directory.\
Make sure your directory is set up as follows:
```
dotfiles
├── multistow        <- The thing you're here for!
├── base/            <- The core of your dotfiles. Always applied.
├── fallback/        <- Default profile if hostname match fails
└── <hostname>/      <- Custom profile matching your hostname. You can have as many of these as you like!
```
The gist of how the script works:
1. Check if the dry-run flag (-n/--dry-run) is active
	- Yes: Suffix every stow command with the dry-run flag
2. Stow the 'base' package
3. Check if your hostname is found as a folder here
	- Yes: Stow that package
	- No: Stow the 'fallback' package

<details><summary>Let's see an example.</summary>
Say my folder structure is like this:

```
dotfiles
├── base/
├── fallback/
├── thinkpad/
└── chromebook/
```
Now I've cloned my precious dotfiles to my laptop with the hostname `thinkpad` and ran multistow. Let's see what happens:
1. 'base' is stowed
2. 'thinkpad' is found and stowed

What would happen if I ran this on a computer with the hostname `ideapad`? This would happen:
1. 'base' is stowed
2. 'ideapad' not found in the directory, so 'fallback' is stowed

You may see [an older stable-ish version of my dotfiles](https://github.com/mham-z/sway-dotfiles/tree/e884b1ae9cd62816eba245fb1a65162b9fcd3d53) where I use this system, albiet a less fleshed-out version of it. You should get the general idea though.
</details>

---
This is just a personal script I made for my dotfiles, use at your own risk.\
I phased this out of my actual dotfiles since I no longer use a multi-device setup, so I've decided to pull it out to a separate repository for others to benefit from it.