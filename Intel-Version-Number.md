To ensure we are able to track Intel's modifications, we are ensuring an "Intel Version Number" is embedded in the software. We are augmenting the existing version number.

* The first portion of the Intel version number is the library version number
* The middle portion of the Intel version number is a two-digit number that increments with each new release from an Intel branch
* The last portion of the Intel version number is just "Intel" to identify these are Intel's version numbers. This should never change.

# Incrementing Version
When doing a new release from an Intel branch, the Intel version number must be incremented. This is done by changing the middle field of the version number incrementing by one.

For example, `v1.2.3-01-Intel` would change to `v1.2.3-02-Intel` for a new release.

# Intel Version Number Location
To observe the change required to include Intel's suffix, please refer to the following commits: \
[f3008161691abf922bd66820ae3bfb9e3fd07fcc](https://github.com/joannaklimiuk/dellinger-02/commit/f3008161691abf922bd66820ae3bfb9e3fd07fcc)


# Embedding the Intel Version Number
If you are adding a new branch, add the new line explained in the Intel Version Number Location section with the new branch's version and 01 as the Intel version number. If you are a maintainer updating an existing branch, update the line explained in the Intel Version Number Location and increment the Intel version number.
