# Set up the shell file

To create nix-shell environment that has dependencies on kapack, start by ~~starring kapack on github~~...
cloning the repository on your local filesystem.

```boooouuhhhhh!!!
$ git clone https://github.com/oar-team/kapack/
```

The next step is to create a nix file that contains the dependencies, as usual.

```nix
# Setup the analysis environment by typing:
with import <nixpkgs> {};
with import <kapack> {}; # Invoke kapack 
mkShell {
  buildInputs = [
    (python.withPackages (ps: with ps; [
      execo # Execo is a kapack dependency
      pandas # Nixpgs dependency
    ]))
  ];
}
```
This file describe a shell containing a python environment, with pandas from nixpkgs and execo packaged in kapack. WARNING: As kapack uses a pinned version of nixpkgs, these two derivations will come from a different version of nixpkgs.
To run this shell, we need to use nix-shell with the following parameter `-I kapack=/path/to/kapack`

```javascript
$ nix-shell -I kapack=/path/to/kapack
```
