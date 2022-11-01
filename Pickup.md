The option finds a reasonable routes for drivers that must pickup cargos and deliver them to locations.

# Input

Input is accepted in space delimited text files.

### Format

The first line specifies the calculation required. It must contain

`format pickup`

### Locations

Each line thereafter specifies the name and type occupying a location

| Column | Description |
|---|---|
1 | 'd' for driver<br>'c' for cargo<br>'e' for end( destination )
2 | x location of start point
3 | y location of start point
4 | name


# Example

```
format pickup
d 1 3 start
e 6 5 end
c 1 1 c1
c 5 5 c2
c 3 3 c3
c 4 4 c4
c 2 2 c5
c 6 6 c6
```

![image](https://user-images.githubusercontent.com/2046227/179424324-96b184d6-985a-4fec-ade9-bf32bd992fe7.png)
