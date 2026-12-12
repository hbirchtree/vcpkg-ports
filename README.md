# How to add/update a port

In order to keep history compact, the suggested way to create or update a port is to do it in  one commit, amended.
The amend ensures we get an orderly list of changes.

1. `git add ports/<port>`
2. Make a commit
3. `./update-port.py <port>` to update the baseline
4. Add and amend the previous commit with the baseline changes
5. Take the final SHA to update the vcpkg config


