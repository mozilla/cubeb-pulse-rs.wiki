To update the version of `cubeb-pulse-rs` in a Gecko tree:

1. Update a local checkout of `cubeb-pulse-rs` to the version that is required.
2. Change to the `cubeb-pulse-rs` folder inside Gecko. (Eg. `cd ~/path/to/gecko/media/libcubeb/cubeb-pulse-rs`)
3. Run the update shell script, passing location of source `cubeb-pulse-rs` (Eg. `sh update.sh ~/path/to/cubeb-pulse-rs`)
4. Update `Cargo.lock` by running `cargo update -p cubeb-pulse -p gkrust-shared`
