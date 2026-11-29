# RHCSA Lab — Find and Copy Files by Owner

Used `find -type f -user harry` to locate regular files owned by `harry` on RHEL. Copied them to `/opt/dir` with `cp -p --parents` to preserve ownership and directory structure.

Verified that all five copies were present and still owned by `harry`.
