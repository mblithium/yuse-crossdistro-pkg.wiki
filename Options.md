# Yuse options

These options are at the beginning of the script as variables.

## Package Manager: 
Defines which package manager to use. 

```bash
packageManager="pacman"
```

## Native Package Update
Defines whether to use the native package manager or only the cross-platform ones (like flatpaks, appimages, snaps);

```bash
nativePKGUpdate="enabled"
```

## Flatpak updates
Defines whether to use the flatpak manager or not.

```bash
flatpakUpdate="enabled"
```

## Snap updates

```bash
snapUpdate="disabled"
```

## Name of the command that runs yuse 

If for some reason you want to put another name, change the alias and this variable (all dialogs will have this string changed). ( ツ  )

```bash
callName="yuse"
```