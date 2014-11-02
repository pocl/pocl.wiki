Currently the kernel compiler cache stores the cached compilation results to a directory which bloats over time. We need a script, similar to the 'ccache' program that can be used to prune its size below a wanted threshold. 

While the primary purpose is to help cleaning up the least recently used entries, script could produce interesting stats of the hit ratio later on.

Let's write it in python as it is well adopted and portable. Let's make a script that is compatible with Python 3.2 version and newer in the 3.x series. The current Debian stable ships Python 3.2 so let's have it as the lower limit.

The script could be called 'poclcache'.

The following switches (that follow the ccache convetion), in the order of importance should be added:

1. -M set the maximum size of the cache entries in megabytes (M) or gigabytes (G) (for the execution of the script, this needs not to be stored). The default could be 200M.
1. -c delete files until the the limit of -M is reached. Use "least recently used" policy to delete entries last that have been needed recently.
1. -C clear the cache completely.
