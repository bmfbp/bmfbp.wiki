# NOTE

This is a draft.

# Requirements

## Absolute minimum

The IDE must be able to:

1. run on a local machine on any platform (Windows/Mac/Linux).
1. fetch from any Git repo for a Component's definition given a universally recognizable address to identify a particular Component.
1. produce a JS file that could be run with Node.js.
1. store metadata on the schematic: schematic name and mappings from Part alias to Part location (URL + entry point path + commit).

## Usable minimum

1. User is able to search for Components by keywords.
1. User is able to publish Components.
1. User is able to specify which commit of a Component to use.
1. User is able to put comments on the diagram (represented by some shape other than a rectangle).
1. Support for StateCharts
1. IDE allows users to define templates for Part alias mappings.

# Aspects to address

1. Fetching Components using Git

# References

* Discussion: https://github.com/bmfbp/bmfbp/issues/37