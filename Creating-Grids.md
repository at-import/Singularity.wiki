In Singularity, Grids are an expression of pieces of a whole. Grids are a combination of the `$grids` variable and the `$gutters` variable. Both `$grids` and `$gutters` should be expressed as unitless numbers; they represent relationships to each other. You can set `$grids` either as a single number to create that number of equal sized columns (which we will refer to as symmetric grids), or a list of numbers (including decimals) to describe the relational size of one column to another (which we will refer to as asymmetric grids). Gutters, on the other hand, can only be set to a single number (again, decimals included). The size for gutters is in relation to a column of size 1 in your grid; for symmetric grids, each column is considered a size 1 column, for asymmetric grids it's based on a calculated size 1 column, even if you do not have a column sized 1.

As an example to undersand the `$grids` and `$gutters`, let's take a look at a standard 12 column symmetric grid similar to the [12 column 960 grid](http://960.gs/demo.html). In the 960 grid, each column is 60px wide with 10px gutter on each side, giving it a total of 20px gutter. If we write that as a ratio, we've got 60px:20px, which can be reduced to a 3:1 ratio. So, the way we can write this using Singularity is as follows:

```scss
$grids: 12;
$gutters: 1/3;
```

This creates a beautiful grid for us that looks like this:

![12 Column a la 960gs](http://f.cl.ly/items/1G1Z1C092x00053A0r0Q/Screen%20Shot%202013-04-01%20at%207.01.38%20PM.png)

The slight difference between 960's grid and Singularity's grid is that Singularity doesn't make assumptions about your container, and the gutters on the far edges actually reduce the total container as opposed to being true gutters.

Now, imagine we wanted a triptych layout using that same 12 columns. We can imagine we'd want the two outer pieces to be the same size, and have the inner piece be larger. Now, instead of remembering what the span for each piece is of the triptych is, we can build a grid that has that built in! We can do it more effectively by using asymmetric grids! An example of an asymmetric grid for this could look like this:

```scss
$grids: 2 8 2;
$gutters: 1/3;
```

![12 "column" triptych asymmetric](http://f.cl.ly/items/1h2D3C3B3l1r1J3e3x3m/Screen%20Shot%202013-04-01%20at%207.16.38%20PM.png)