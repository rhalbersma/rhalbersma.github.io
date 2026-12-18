# ludi

Libraries for board games, all in namespace `ludi`. ludi-geom builds on xstd-bits for its bitboards; ludi-tree needs
nothing but the standard library.

```mermaid
flowchart BT
    geom["<b>ludi-geom</b><br/>board geometry"]
    tree["<b>ludi-tree</b><br/>game trees"]
    bits["<b>xstd-bits</b>"]
    geom --> bits
```

ludi-geom and ludi-tree are independent of each other: a game's move generator uses the board geometry, and the game
tree runs over whatever that generator produces.

## What crosses each edge

| From | To | What it uses |
| :--- | :- | :----------- |
| ludi-geom | xstd-bits | the fixed-width bit set behind a bitboard, and the shifts and alignment of its blocks |

xstd-bits brings xstd-ints and xstd-misc with it, as [the xstd page](xstd.md) shows.

## The libraries

| Library | What it holds |
| :------ | :------------ |
| [ludi-geom](https://github.com/rhalbersma/ludi-geom) | Boards as regions of a grid: squares, directions, rays, symmetries, square labels, and bitboards over any board shape |
| [ludi-tree](https://github.com/rhalbersma/ludi-tree) | The `transition` and `game` concepts over an implicit game graph, search-tree nodes and the path to them, and `perft` and `divide` |
