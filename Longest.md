This option finds a maximum cost path from a source node to a destination through costed links.

**Note:**  This will only work on a directed acyclic graph ( DAG )

# Input

## format

The first line specifies the calculation required.  It must contain

`format longest`


## Links
| Column | Description |
|---|---|
1 | l for link
2 | src node name
3 | dst node name
4 | cost

## start

Specify start node.  If this AND the end line are missing, find longest path between any pair of nodes

| Column | Description |
|---|---|
1 | s
2 | starting node name


## end

Specify end node.  If this AND the start line are missing, find longest path between any pair of nodes

| Column | Description |
|---|---|
1 | e
2 | node name

## Examples

### Longest path between specified nodes

```
format longest
l a c 1
l b c 1
l c d 1
l d e 1
l d g 1
l g f 1
l g h 1
l h i 1
l h j 1
l b g 1
s b
e i
```

![image](https://user-images.githubusercontent.com/2046227/198837302-b2cbb6e1-153b-428e-9321-838cabdee63d.png)

### Longest path between any two nodes

```
format longest
l a c 1
l b c 1
l c d 1
l d e 1
l d g 1
l g f 1
l g h 1
l h i 1
l h j 1
l b g 1
l j k 1
```

![image](https://user-images.githubusercontent.com/2046227/198839555-bcab69eb-8ac7-47ee-b27e-21a917b78c9f.png)


