# merge-queue-lab
Sandbox for trying GitHub merge queue. `ci` passes on pull requests, and inside the
merge queue it fails whenever `boom.txt` is in the tree, so one bad PR at the head
of the queue sends every PR behind it back to be re-tested.
