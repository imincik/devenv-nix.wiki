# Devenv patches applied to Nix

List of Devenv patches applied to Nix in https://github.com/domenkozar/nix/commits/devenv-2.21 since Feb 15, 2024 .

* patches/138a98698dc76ea207c746f82db50eac70255755.patch: support .devenv.flake.nix using git 2, include git untracked files - SQUASH to "add devenv files support"
* patches/cf070a0323eb6993a1207712e4c869b3444d1679.patch: support .devenv.flake.nix and devenv.lock - SQUASH to "add devenv files support"
* patches/096bf7dbff979e59bb795fac4a00d3dd6ec84d2d.patch: include .devenv/flake.json and .devenv/devenv.json - SQUASH to "add devenv files support"
* patches/76f1f180f150ef7410daa1f560e5c8fec5a672ac.patch: properly include .devenv.flake.nix from subdirectories - SQUASH to "add devenv files support"
* patches/0705f3b8a4a018ee54f1f2a3716724f32da05284.patch: include devenv.local.nix and .env - SQUASH to "add devenv files support"
* patches/005e5a25e37cde0214dd1e5e0daa0725fbf94957.patch: flake.nix: remove libgit2 src override - DROP ?
* patches/bc52ad4b843f61630b36fa1a67b32647e5a80e84.patch: remove boehm patch since it's in nixpkgs - DROP or APPLY UPSTREAM (if not already)
* patches/1eedb7e803aaf182849baace48b2e742434b2c50.patch: make it compile - SQUASH to "add devenv files support"
* patches/d447ad83211f86deefa1a3d7c1f6ad02433f1570.patch: remove language restrictions on flakes - KEEP
* patches/84c3cf4ebeadbbe8e7ccfcece34c039b84880742.patch: Move the error message to the bottom when showing traces - KEEP or APPLY UPSTREAM
* patches/d250aad325d4060a6bf6d24f613f4a9b2d8419f9.patch: specialize to devenv - KEEP or SQUASH to "add devenv files support"
* patches/3b944df09a1d3606f094bd4b32c56846efc99ddf.patch: fix cwd paths - SQUASH to "add devenv files support"
* patches/ecd0af0c1f56de32cbad14daa1d82a132bf298f8.patch: Faster flake.lock parsing - DROP (should be upstream)
* patches/07a4ed080acccd2839624c3e7ef073131736d0bf.patch: curl: don't pull in Python - KEEP or APPLY UPSTREAM
* patches/b3b88ca5f67fcf40be9858793a5216c35664714d.patch: Allow garbage-collecting whithin a closure - DROP (should be upstream)
* patches/537b7de306a52ed4b35799cfc180e3aa39d0e07a.patch: Ensure best-effort compatibility with older daemon version - DROP (should be upstream)
* patches/d61bd1c0dda0ec7466079531547bbafdf538ed71.patch: include all paths that start with .env* - SQUASH to "add devenv files support" 
* patches/38cb8920d92029a26a7d56101f3f5e623bd36a29.patch: support devenv test - SQUASH to "add devenv files support" 
* patches/e92c1fb8a57fe2e0bee725b1e7c68cfd8ffd55dc.patch:  enable git submodules by default - KEEP or use nix flag to achieve the same
* patches/edecf0fc431c7624583456dc88d9ac6a638fcf4c.patch: Restore `builtins.pathExists` behavior on broken symlinks - DROP (should be upstream)
* patches/6709f08886cc6d240f546e4800dcffbd6b36beef.patch: Support empty Git repositories / workdirs - DROP (should be upstream)
* patches/10d5a3af9694a0d54d75e4450f95c8f6eb3f5e95.patch: Copy the output of fixed-output derivations before registering them - DROP (should be upstream)
* patches/c5bbf14ecbd692eeabf4184cc8d50f79c2446549.patch: permit a few nixpkgs configuration settings when in pure mode - KEEP
