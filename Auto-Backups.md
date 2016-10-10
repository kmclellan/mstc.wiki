## Use Case: Auto Backups

### Summary

### Rationale

The database should be backed up automatically at regular intervals both on site and off site.  Off site dumps/back ups should be encrypted and password protected.  Some form of incremental back up could be beneficial in order to identify small corruptions in the database.

### Users

### Preconditions

### Basic Course of Events

### Alternative Paths

### Postconditions

### Related User Stories

### Notes

1. Git could be used for local incremental backups.  For example, regular cron job dumps database to a directory (without timestamps), git is then used to track changes/differences (cron job for the git user to add and commit changes after each dump).

1. Git commits could be pushed to a remote repository as a secure off site back up.