These steps haven't been verified to work correctly yet.

1. git clone the project
2. `git archive -o mywget.tar`
3. Unpack the tar and cd into it
4. create a `.tarball-version` and `.version` file with the version of the program
5. Run the `bootstrap.sh --copy`
6. Delete the `autom4te.cache` and `gnulib` directories
7. Repack the tar.