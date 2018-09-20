# Set up the shell file

To create nix-shell environment that has dependencies on kapack, start by ~~starring kapack on github~~...
cloning the repository on your local filesystem.

```boooouuhhhhh!!!
$ git clone https://github.com/oar-team/kapack/
```

The next step is to create a nix file that contains the dependencies, as usual.

```nix
with import <kapack> {}; # Invoke kapack 
pkgs.mkShell {
  buildInputs = [
    (python.withPackages (ps: with ps; [
      execo # Execo is a kapack dependency
      pkgs.pythonPackages.pandas # Nixpgs dependency
    ]))
  ];
}
```
This file describe a shell containing a python environment, with pandas from nixpkgs and execo packaged in kapack. 

To run this shell, we need to use nix-shell with the following parameter `-I kapack=/path/to/kapack`

```javascript
$ nix-shell -I kapack=/path/to/kapack
```

Alternatively, the following shell.nix file works without cloning kapack or specifying path:
```nix
{
  kapack ? import
    (builtins.fetchTarball {
      url = "https://github.com/oar-team/kapack/archive/master.tar.gz";
    }) {}
}:
kapack.pkgs.mkShell {
  buildInputs = [
    (kapack.python.withPackages (ps: [
      kapack.execo # Execo is a kapack dependency
      ps.pandas # Nixpgs dependency
    ]))
  ];
}
```
usage:
```shell
nix-shell
```