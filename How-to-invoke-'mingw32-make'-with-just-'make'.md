1. open up a new command prompt by `Run as administrator`

2. `cd` to the MinGW-W64 install's bin directory (something like `...\mingw-w64\x86_64-version-posix-seh-revision\mingw64\bin`)

3. enter `mklink make.exe mingw32-make.exe`

    b. 🚪 you may close this command prompt

4. open up `Run terminal` under the start menu link for MinGW-W64 project

5. enter `make` and you should see the following result:

    `make: *** No targets specified and no makefile found. Stop.`
