# Concurrency
Bookie currently lacks mechanisms to ensure safety when multiple systems try to send (or summarize!) data concurrently, so don't do it!

# Backups
It's wise to keep backups of the process accounting files which Bookie processes. Bookie doesn't process every field in the file, and some of that information may become useful later.