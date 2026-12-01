# iNeighbourHelper

A Java course project (Algorithms and Data Structures, VUB): a small neighbourhood platform where residents post
jobs, apply to each other's jobs, and get the shortest walking route to the jobs they applied for.

No Java collections are used for the core logic: the data structures are written by hand in `src/DataStructure/`.

## What it does

- **Users and jobs** are stored in a binary search tree keyed by ID (`DictionaryTree`), so lookups, inserts and
  deletes are O(log n) on average.
- **Available jobs** are listed with paid jobs first.
- **Applications** link a user to a job through direct object references, so checking whether a job is still
  open is O(1).
- **Routes**: streets are the vertices of a weighted graph (`Graph`), and Dijkstra's algorithm (array-scan
  version, O(V²)) gives the shortest path from a user's street to each job they applied for.

## Layout

```
src/
  iNeighbourHelper.java   the interface given by the course
  NeighbourHelper.java    the implementation
  User.java, Job.java     the two entities
  Main.java               a demo run
  DataStructure/          Vector, LinkedList, Stack, Queue, BinarySearchTree, DictionaryTree, Graph, ...
```

The assignment is in `A&D project - Neighbour Helpers - Part 1, 2, 3.pdf`.

## Run

```bash
javac -d out src/*.java src/DataStructure/*.java
java -cp out Main
```
