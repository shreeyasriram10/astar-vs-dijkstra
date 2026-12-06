# A* vs Dijkstra — Comparison Notes

A one-page HTML summary comparing Dijkstra's algorithm and A* search for shortest-path problems: how each one works, the key differences, complexity, and when to choose which.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)

## Contents
- Core mechanics: Dijkstra expands uniformly; A* ranks nodes by `f(n) = g(n) + h(n)`
- Comparison table (search type, efficiency)
- Complexity: Dijkstra is O(V²) with an array, or O((V + E) log V) with a binary heap
- Guidance on choosing an algorithm, with a reference link to GeeksforGeeks

This repo has write-up content only. There is no algorithm implementation or benchmark code.

## View
Open `shreeya.html` in a browser.

## Next step
Add runnable Python or JavaScript implementations on a grid, with a visualiser and measured node-expansion counts, to back up the comparison.

Related: [Djikstra-s-vs-A](https://github.com/shreeyasriram10/Djikstra-s-vs-A) holds the longer article version.

Built by [Shreeya S](https://github.com/shreeyasriram10). License: not yet specified.
