
# **First Steps** Tutorial
## Basics

- [Introduction](#introduction)
<nobr>| |</nobr> [<nobr>Starting Point</nobr>](#starting-point)
<nobr>| |</nobr> [<nobr>First Steps</nobr>](#first-steps)
<nobr>| |</nobr> [Drawing](#drawing)
<nobr>| |</nobr> [<nobr>Public Members</nobr>](#public-members)
<nobr>| |</nobr> [<nobr>Texture Atlas</nobr>](#texture-atlas)
<nobr>| |</nobr> [Grid](#grid)
<nobr>| |</nobr> [<nobr>First Result</nobr>](#first-result)
<nobr>| |</nobr> [<nobr>Specific Tile Data</nobr>](#specific-tile-data)
<nobr>| |</nobr> [<nobr>Final Result</nobr>](#final-result)
<nobr>| |</nobr> [<nobr>The Final Program</nobr>](#the-final-program)

----
**[[Cheese Map Tutorials|Tutorials]]**

----

### Introduction
Cheese Map is a drawable map object for use with SFML.

It can draw multiple maps of different types and automatically culls tiles that are out of range.

It updates automatically from an sf::View and uses this to define the visible portion.

It also has other features including:  
- each map can be given its own z-order value, which determines the draw order of the maps  
- each map can be given a depth, which determines it scaling and position; it's effectively a 3D depth.  
- maps can be rigid grid-style or a layer of completely free tiles  
- some abilities to aid with avoiding "tile splitting", the effect seen where tiles appear to show a gap between them when drawing at certain positions and sizes.

### Starting Point
We're going to need a basic program to use as a starting point. The following program includes SFML and then uses it to create a window with a loop that continues until the window is closed, also processing the window's events:  
```c++
#include <SFML/Graphics.hpp>

int main()
{
    // basic window loop
    constexpr sf::Vector2u windowSize{ 960u, 540u };
    sf::RenderWindow window(sf::VideoMode(windowSize), "Cheese Map tutorials: ");
	while (window.isOpen())
	{
		while (const auto event{ window.pollEvent() }) if (event->is<sf::Event::Closed>()) window.close();
		
		window.clear();
		window.display();
	}
}
```
This is a simple, working SFML render window used for graphical displays and is the minimal required. If you use SFML, you should already be aware of this "skeleton" program.

### First Steps
Cheese Map draw multiple "tiles". These tiles are rectangular portions of a texture, which is an image stored on the graphics card. Since Cheese Map uses SFML, this texture will be an sf::Texture.

So, the first thing we need to do is load a texture:  
```cpp
// load the texture
sf::Texture mapTexture{};
if (!mapTexture.loadFromFile("resources/16colours(16x16_4x4each).png"))
	return EXIT_FAILURE;
```
> We place all of the setup code before the create of the window. Here, this means it goes as the first lines of the main function.

> We could load - or create - an image (and possibly process it) and then create a texture from it when required but, since we want to use the image as it is saved, we can just load it straight into the texture.

> This texture is a simple grid of 16 colours; there a 4x4 colours and each colour is 4x4 pixels in size.  
> It's provided in the resources folder of the examples folder in the Cheese Map repository.

We also need to know some information about the texture and how the tiles are laid out in it, so we set some basic constants:  
```cpp
// some constants that define the format of the tiles inside the texture
constexpr std::size_t numberOfTilesInTexture{ 16u };
const sf::Vector2<std::size_t> sizeOfTilesInTexture{ 4u, 4u };
const std::size_t numberOfTilesPerRowInTexture{ 4u };
```

Finally, the next thing we need to do is start using Cheese Map.

To do this, we first need to include it:  
`#include <CheeseMap.hpp>`  
> To use it in this way, you need to make sure that it is accessible for includes. For example, you may need to add the Cheese Map folder to a list of include directories.
> Otherwise, you'll need to include it from wherever you have the Cheese Map folder.
> You can use either way but the tutorials will continue to use it this way for simplicity.

Then, we can create the Cheese Map object.  
`cm::Map map{};`  
> We create a Map, which is the main class in Cheese Map, and call it "map".
> Cheese Map's namespace is "cheesemap" but also creates a shortcut namespace alias of "cm" for ease of use, which we will use throughout the tutorials. However, if "cm" is a namespace you wish it not to use (for example, you are using that namespace already yourself), you can define "CHEESEMAP_NO_NAMESPACE_SHORTCUT" before including Cheese Map and the shortcut namespace alias will not be created and you can continue using the full namespace of "cheesemap" instead.

We also need to inform Map of which texture to use:  
`map.setTexture(texture);`  
> To 'reset' the texture to null, you can call this method without a parameter: setTexture()
> The default state of the Map object is a null texture, which results in the draw call immediately returning (and drawing nothing), so setting a texture is important to be able to see anything.

### Drawing
Obviously the map needs drawing to the window. Cheese Map can be drawn like any standard SFML drawable:  
`window.draw(map);`  
> It's important that this line is placed in the main window loop _between_ "window.clear();" and "window.display();" and not in the setup area with the rest of our code so far.

If you run the program so far, you will see only the empty black window. An empty Map is not a visible object. Recall that it shows parts of a texture as tiles. Although, we have informed the map which texture to use, we have not yet set it up nor the tiles that display it.

### Public Members
The Map has 4 public members:  
> Each member is a std::vector of different types.
- **grids**  
  this contains a vector of Grid type.  
  Grid is used for rigid grid-style tile maps.
- **layers**  
  this contains a vector of Layer type.  
  Layer is used for a layer of flexible 'free' tiles.
- **textureAtlas**  
  this contains a vector of sf::FloatRect type.  
  A texture atlas is collection of rectangle definitions that specify which rectangular part of a texture should be used. All tiles will require an entry here as this is what will be referenced from the individual maps.
- **tileTemplates**  
  this contains a vector of TileTemplate type.  
  TileTemplate is used for setting up a tile and then you can refer to it later and repeat it without having to set it up for each tile that uses it.

> For this, "first steps" tutorial, we will use only the grids and textureAtlas members.

### Texture Atlas
The texture atlas is a collection of rectangle definitions. These should state which parts of the texture should be used for each tile.  
> In a tile, we specify which tile image to use using an index (std::size_t). This is an index of this texture atlas vector.

We need to set up which part of the texture each tile (index) uses so let's set up the texture atlas first.  
To do so in this case - since the texture is laid out in an easy grid - we can easily calculate the rectangles from the constants we prepared earlier:  
```cpp
// set-up the texture atlas to contain all the tiles in the texture
map.textureAtlas.resize(numberOfTilesInTexture);
for (std::size_t i{ 0u }; i < map.textureAtlas.size(); ++i)
	map.textureAtlas[i] = { sf::Vector2f((i % numberOfTilesPerRowInTexture) * sizeOfTilesInTexture.x, (i / numberOfTilesPerRowInTexture) * sizeOfTilesInTexture.y), sf::Vector2f(sizeOfTilesInTexture) };
```

### Grid
The grid map is used to simply display a rigid grid-style tile map. This is what most people would likely refer to as a tile map: a Grid Map is a rectangle split into multiple columns and rows - similar to a table - and a tile is a rectangle that is drawn over each "cell" of the "table.  
> For example, if there are 20 columns and 10 rows, there would be 200 tiles.

First, we'll need to resize the grids vector so that we have one available:  
`map.grids.resize(1u);`  
> Multiple Grid maps can be created and given separate settings

Next, we need to set up that Grid that we just created...

To do that, we'll first need to know some information:
- the size of the grid map. This is the number of columns and rows.
- the size of a single tile. This is used for every tile in the Grid map.
- which value each tile should use. This value is the index of which rectangle in the texture atlas vector to use. All of these values together make up the "data" for the tile map.

We'll create a constant for the size of the grid map that we want to use (16 columns and 8 rows):  
`constexpr sf::Vector2<std::size_t> sizeOfGridMap{ 16u, 8u };`

Next, we'll use that constant to inform the map how many columns we want (this is the width - in cells/tiles - of a single row):  
`map.grids[0u].rowWidth = sizeOfGridMap.x;`  
> Note that we are using grids[0u], which is the first Grid in "grids" - the only one in this case.  
> A Grid has many public members. Most have default values but can be customised. Here, we are setting its "rowWidth" member to inform it how many columns we want. It infers the columnHeight - or number of rows - from the number of "tileIds" it has, which we will be creating very soon!

We can now also set the size of a single tile:  
`map.grids[0u].tileSize = { 50.f, 50.f };`  
> In this, tutorial, we'll use a size of 50x50 for each tile.  
> You can try to modify this value later - when we can see the map - to see how it affects the map.

Finally, we'll need the "map data". This is a vector of tile IDs. These IDs inform the map which texture rectangle to use from the texture atlas.  
> One of the tile IDs is _always_ invisible i.e. never drawn. This allows an invisible tile for layering. The invisible ID is, by default, 0 so a tile ID of 0 will never be shown. Which tile ID to use as invisible can be set in Grid's members.

First, we'll need to resize the vector of tile IDs to have enough to cover all of our tiles for our grid with the number of columns and rows that we decided earlier (and stored in "sizeOfGridMap"):  
`map.grids[0u].tileIds.resize(sizeOfGridMap.x * sizeOfGridMap.y);`  

And lastly, we need to set the tile IDs' values. Normally, we'd load/copy a prepared set of values to represent a designed map or produce a set of values procedurally but, to simply this code, we'll start with setting each tile ID to a (trivially) random value from 0 up to the number of tiles we have in the texture (16 in this case, so 0-15), using the constant we prepared earlier:  
```cpp
for (auto& tile : map.grids[0u].tileIds)
	tile = rand() % numberOfTilesInTexture; // trivially random, just for an example
```

### First Result
Now that we have map data (the vector of tile IDs), and everything (enough) set up, if we run the program at this point, you'll see a mosaic of random colours.  
> This example so far is very similar to the wiki's Simple Example 1. However, we have not yet set up any views or motion. We have also resized the grid size (columns and rows) so that it easily fits within the window.

At this point, it should look something like this:  
[<img alt="First Result" src="https://images2.imgbox.com/63/ec/gZ8heKHv_o.png" width="482px">](https://images2.imgbox.com/63/ec/gZ8heKHv_o.png)

### Specific Tile Data
As mentioned earlier, we can set the tile IDs to whichever value we like that represents a texture rectangle in the texture atlas. Since there are 16 texture rectangles in the texture atlas, we can use any tile ID from 0 to 15 and can set all of them however we see fit - at any time!

We'll adjust the tile map's settings. Our intention here is to make the map square but still fit in the window.

First, we'll set the grid size to 16x16 (16 columns and 16 rows):  
`constexpr sf::Vector2<std::size_t> sizeOfGridMap{ 16u, 16u };`  
> [!IMPORTANT]
> This line should _replace_ the previous line that sets the size of the grid map.

Then, we'll set the tile size to 25x25:  
`map.grids[0u].tileSize = { 25.f, 25.f };`  
> This is half of the previous size of 50x50 so that the grid can still fit into the window; we've halved the tile size since we've doubled the number of rows.  

> [!IMPORTANT]
> This line should _can_ the previous line that sets the tile size but, if not, it _must_ come after it.

We can also remove the lines that resize the tileIDs vector and set their IDs.  
> That is these 3 lines:  
> ```
> map.grids[0u].tileIds.resize(sizeOfGridMap.x * sizeOfGridMap.y);
> for (auto& tile : map.grids[0u].tileIds)
>   tile = rand() % numberOfTilesInTexture; // trivially random, just for an example
> ```

After removing those lines, we can set the tileIDs vector by initialising it with hard-coded values:  
```cpp
map.grids[0u].tileIds =
{
	0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u,
	1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u,
	2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u,
	3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u,
	4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u,
	5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u,
	6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u,
	7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u,
	8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u,
	9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u,
	10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u,
	11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u,
	12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u,
	13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u,
	14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u,
	15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u,
};
```

You can see that this is a pattern: 0-15 in the first row and is "shifted" left each row; this gives each value in a diagonal pattern.

Running this now shows this:  
[<img alt="Specific Tile Data result" src="https://images2.imgbox.com/b0/71/3yjuIbZ7_o.png" width="482px">](https://images2.imgbox.com/b0/71/3yjuIbZ7_o.png)

> [!IMPORTANT]
> Although, you can change the public data in Map at any time, Map has no idea that you have done that so you _must_ call Map's update() method whenever you change any of those public members. It doesn't update every time you call this method; it only updates if you've called this method (however many times) - or if you use a method that also modifies its result - when it is drawn.

### Final Result
Great! We now have a map of 16x16 tiles that we've set to be specific tile values by using tile IDs and setting them at initialisation.

However, it is just a simple pattern and could have been calculated quite simply in a loop so let's add some data that will show something specific - the SFML logo!

To do that, we'll keep the same settings (16x16 grid size, 25x25 tile size) but initialise the data (tile IDs) with different values:  
```cpp
map.grids[0u].tileIds =
{
	0u, 0u, 0u, 0u, 0u, 0u, 4u, 4u, 4u, 4u, 0u, 0u, 0u, 0u, 0u, 0u,
	0u, 0u, 0u, 0u, 12u, 4u, 4u, 7u, 7u, 4u, 4u, 12u, 0u, 0u, 0u, 0u,
	0u, 0u, 0u, 4u, 4u, 4u, 7u, 7u, 7u, 7u, 4u, 4u, 12u, 0u, 0u, 0u,
	0u, 12u, 4u, 4u, 7u, 7u, 4u, 7u, 7u, 4u, 7u, 7u, 4u, 4u, 0u, 0u,
	12u, 4u, 4u, 7u, 7u, 7u, 4u, 7u, 7u, 4u, 7u, 7u, 7u, 4u, 4u, 12u,
	4u, 4u, 7u, 7u, 7u, 4u, 4u, 7u, 7u, 4u, 4u, 7u, 7u, 7u, 4u, 4u,
	4u, 7u, 7u, 7u, 4u, 4u, 4u, 7u, 7u, 4u, 4u, 4u, 7u, 7u, 7u, 4u,
	4u, 7u, 7u, 7u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 7u, 7u, 4u, 4u,
	4u, 4u, 7u, 7u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 7u, 7u, 4u, 12u,
	12u, 4u, 7u, 7u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 7u, 7u, 7u, 4u, 0u,
	0u, 4u, 7u, 7u, 7u, 4u, 4u, 4u, 4u, 4u, 4u, 7u, 7u, 4u, 4u, 0u,
	0u, 4u, 4u, 7u, 7u, 4u, 4u, 4u, 4u, 4u, 4u, 7u, 7u, 4u, 12u, 0u,
	0u, 12u, 4u, 7u, 7u, 7u, 7u, 7u, 7u, 7u, 7u, 7u, 7u, 4u, 0u, 0u,
	0u, 0u, 4u, 4u, 7u, 7u, 7u, 7u, 7u, 7u, 7u, 7u, 4u, 4u, 0u, 0u,
	0u, 0u, 0u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 0u, 0u, 0u,
	0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u,
};
```

> This should replace the previous declaration and initialisation of tileIds (including all of its data) although, since we are _certain_ that it has the same settings (16x16 grid size and there are 256 values), we can actually just add it after the previous one and it will just change those values. In the provided final code, the bits to remove will be commented out instead.

Now, the final result should look something like this:  
[<img alt="Final Result" src="https://images2.imgbox.com/89/0a/Qr7h2Sm4_o.png" width="482px">](https://images2.imgbox.com/89/0a/Qr7h2Sm4_o.png)

There is common software out there that can help design grid-style tile maps and even provide you with the list of values separated by commas (CSV) that can be used in the initialisation of the tile ID "data". You could also load data from a file and copy the values into the vector (of tile IDs).

That concludes the first steps tutorial, providing you with enough to create a common grid tile map simply.

----
**[[Cheese Map Tutorials|Tutorials]]**

----

### The Final Program
```c++
#include <SFML/Graphics.hpp>
#include <CheeseMap.hpp>

int main()
{
	// load the texture
	sf::Texture mapTexture{};
	if (!mapTexture.loadFromFile("resources/16colours(16x16_4x4each).png"))
		return EXIT_FAILURE;

	// some constants that define the format of the tiles inside the texture
	constexpr std::size_t numberOfTilesInTexture{ 16u };
	constexpr sf::Vector2<std::size_t> sizeOfTilesInTexture{ 4u, 4u };
	constexpr std::size_t numberOfTilesPerRowInTexture{ 4u };

	// create the Cheese Map and set its texture
	cm::Map map{};
	map.setTexture(mapTexture);

	// set-up the texture atlas to contain all the tiles in the texture
	map.textureAtlas.resize(numberOfTilesInTexture);
	for (std::size_t i{ 0u }; i < map.textureAtlas.size(); ++i)
		map.textureAtlas[i] = { sf::Vector2f((i % numberOfTilesPerRowInTexture) * sizeOfTilesInTexture.x, (i / numberOfTilesPerRowInTexture) * sizeOfTilesInTexture.y), sf::Vector2f(sizeOfTilesInTexture) };

	// add a grid map and set tile IDs
	map.grids.resize(1u);
	constexpr sf::Vector2<std::size_t> sizeOfGridMap{ 16u, 16u };
	map.grids[0u].rowWidth = sizeOfGridMap.x;
	map.grids[0u].tileSize = { 25.f, 25.f };
	/*
	// random colours
	map.grids[0u].tileIds.resize(sizeOfGridMap.x * sizeOfGridMap.y);
	for (auto& tile : map.grids[0u].tileIds)
		tile = rand() % numberOfTilesInTexture; // trivially random, just for an example
	*/
	/*
	* // diagonal pattern
	map.grids[0u].tileIds =
	{
		0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u,
		1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u,
		2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u,
		3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u,
		4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u,
		5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u,
		6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u,
		7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u,
		8u, 9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u,
		9u, 10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u,
		10u, 11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u,
		11u, 12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u,
		12u, 13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u,
		13u, 14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u,
		14u, 15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u,
		15u, 0u, 1u, 2u, 3u, 4u, 5u, 6u, 7u, 8u, 9u, 10u, 11u, 12u, 13u, 14u,
	};
	*/
	// SFML logo
	map.grids[0u].tileIds =
	{
		0u, 0u, 0u, 0u, 0u, 0u, 4u, 4u, 4u, 4u, 0u, 0u, 0u, 0u, 0u, 0u,
		0u, 0u, 0u, 0u, 12u, 4u, 4u, 7u, 7u, 4u, 4u, 12u, 0u, 0u, 0u, 0u,
		0u, 0u, 0u, 4u, 4u, 4u, 7u, 7u, 7u, 7u, 4u, 4u, 12u, 0u, 0u, 0u,
		0u, 12u, 4u, 4u, 7u, 7u, 4u, 7u, 7u, 4u, 7u, 7u, 4u, 4u, 0u, 0u,
		12u, 4u, 4u, 7u, 7u, 7u, 4u, 7u, 7u, 4u, 7u, 7u, 7u, 4u, 4u, 12u,
		4u, 4u, 7u, 7u, 7u, 4u, 4u, 7u, 7u, 4u, 4u, 7u, 7u, 7u, 4u, 4u,
		4u, 7u, 7u, 7u, 4u, 4u, 4u, 7u, 7u, 4u, 4u, 4u, 7u, 7u, 7u, 4u,
		4u, 7u, 7u, 7u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 7u, 7u, 4u, 4u,
		4u, 4u, 7u, 7u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 7u, 7u, 4u, 12u,
		12u, 4u, 7u, 7u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 7u, 7u, 7u, 4u, 0u,
		0u, 4u, 7u, 7u, 7u, 4u, 4u, 4u, 4u, 4u, 4u, 7u, 7u, 4u, 4u, 0u,
		0u, 4u, 4u, 7u, 7u, 4u, 4u, 4u, 4u, 4u, 4u, 7u, 7u, 4u, 12u, 0u,
		0u, 12u, 4u, 7u, 7u, 7u, 7u, 7u, 7u, 7u, 7u, 7u, 7u, 4u, 0u, 0u,
		0u, 0u, 4u, 4u, 7u, 7u, 7u, 7u, 7u, 7u, 7u, 7u, 4u, 4u, 0u, 0u,
		0u, 0u, 0u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 4u, 0u, 0u, 0u,
		0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u, 0u,
	};

	// basic window loop
	constexpr sf::Vector2u windowSize{ 960u, 540u };
	sf::RenderWindow window(sf::VideoMode(windowSize), "Cheese Map tutorials");
	while (window.isOpen())
	{
		while (const auto event{ window.pollEvent() }) if (event->is<sf::Event::Closed>()) window.close();
		window.clear();
		window.draw(map);
		window.display();
	}
}

```

----
**[[Cheese Map Tutorials|Tutorials]]**

----
