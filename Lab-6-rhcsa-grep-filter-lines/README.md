# RHCSA Lab — Filter Lines with grep

Used `grep -F 'abcde' /etc/testfile > /tmp/testfile` to save every line containing `abcde` in its original order.

Verified that `/tmp/testfile` contained two matching lines. The uppercase `ABCDE` was excluded because the search is case-sensitive.
