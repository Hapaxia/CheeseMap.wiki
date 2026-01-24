
# **Layer** Tutorial
## Basics

- [Introduction](#introduction)
<nobr>| |</nobr> [Introduction](#introduction)
<nobr>| |</nobr> [<nobr>Starting Point</nobr>](#starting-point)
<nobr>| |</nobr> [<nobr>First Steps</nobr>](#first-steps)
<nobr>| |</nobr> [<nobr>Second Layer</nobr>](#second-layer)
<nobr>| |</nobr> [<nobr>Tile Template</nobr>](#tile-template)
<nobr>| |</nobr> [<nobr>Active Layers</nobr>](#active-layers)
<nobr>| |</nobr> [Color](#color)
<nobr>| |</nobr> [Update](#update)
<nobr>| |</nobr> [<nobr>Final Result</nobr>](#final-result)
<nobr>| |</nobr> [Conclusion](#conclusion)
<nobr>| |</nobr> [<nobr>The Final Program</nobr>](#the-final-program)

----
**[[Cheese Map Tutorials|Tutorials]]**

----

### Introduction
> [!TIP]
> If you have not already followed the First Steps tutorial, it would likely help understanding to follow that one first. Following the Grid tutorial first would likely also help.

A Layer in Cheese Map is a map type that is specifically for drawing groups of "free" tiles.

A free tile is one with independence from other tiles. Unlike a Grid, all the tiles in a layer can be independently sized or positioned.

Layers allow much more flexibility than Grids but come at a cost. Where Grids come with much more simplicity - setting an entire area with just a list of tile IDs, Layers require each tile to be set separately; this allows more control and visual flexibility (along with storage reduction) but requires slightly more work (setting up each tile's position and size manually).

At its simplest, a Layer is just a collection of Tiles, which are just rectangles with texture. This is, in fact, its essence and makes it still quite simple to use.

Map (the main/control class in Cheese Map) holds a vector of Layers, allowing multiple collections/groups of free Tiles to be defined and drawn together. The Layer as a whole can be moved into any position so multiple Layers can cover larger areas but as chunks. Layers can also occupy the same area since you don't need to place Tiles in one Layer overlapping with Tiles in another Layer. However, if they do need to overlap (or may do), you can position them in front or behind (using a z-order). Layers can, like Grids, be given a 3D distance, although details about this will be in a future tutorial.

So, to create a Layer, we simply create one in the vector. At its core, it's simply a struct with many public members.

> It also has a special type for transforming tiles but we'll discuss that later.

It can also use Tile Templates, which are stored in the Map so they are globally (amongst all maps within the one instance of Map, not multiple instances of Map) available to all Layers.  
We'll be discussing Tile Templates later in this tutorial.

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
Actually, the first step we're going to do in this tutorial is change the colour of the background in the window, so we'll add an `sf::Color` to `window.clear()`:  
```cpp
window.clear(sf::Color(64u, 48u, 32u));
```
> This is so that we clearly see which parts of the window are being drawn to and which bits aren't being affected (so we can still see the background colour).

Run it and you'll see an empty window with a plain-coloured background.
> It'll look like a sort of dark, greyish brown/yellow...

Now, we need to create a Layer in the Map's vector, `layers`.  
> We'll create a new one here but won't go into detail about the preparing the texture or texture atlas, as you can find details about that in the First Steps tutorial.

The Layer that we will first create will:  
- use the same texture as in the First Steps tutorial, the 16 colours texture, along with its texture atlas.
- have 8 Tiles
- be drawn to the window in the main loop (between clear and display)
- have everything else left set to default

The Tiles will:  
- be set to a size of 50x50
- be arranged diagonally
- have different tile IDs (that show different coloured parts of the texture)

> 8 tiles arranged diagonally will be within the area of what an 8x8 Grid would display. However, we only have to set up these 8 tiles, not all 64 in a Grid.
> The area that contains the layer would therefore be within a rectangle of size (8x50, 8x50) = 400x400.

We can use the following code to set up the Map, texture, and Layer with above settings:  
```cpp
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

	// create the Cheese Map (Map) and set its texture
	cm::Map map{};
	map.setTexture(mapTexture);

	// set-up the texture atlas to contain all the tiles in the texture
	map.textureAtlas.resize(numberOfTilesInTexture);
	for (std::size_t i{ 0u }; i < map.textureAtlas.size(); ++i)
		map.textureAtlas[i] = { sf::Vector2f((i % numberOfTilesPerRowInTexture) * sizeOfTilesInTexture.x, (i / numberOfTilesPerRowInTexture) * sizeOfTilesInTexture.y), sf::Vector2f(sizeOfTilesInTexture) };



	// add Layer
	map.layers.resize(1u);

	// add some tiles
	constexpr std::size_t numberOfTiles{ 8u };
	map.layers[0u].tiles.resize(numberOfTiles);

	// set up the tiles
	for (std::size_t i{ 0u }; i < numberOfTiles; ++i)
	{
		cm::Tile& tile{ map.layers[0u].tiles[i] };
		tile.size = { 50.f, 50.f };
		tile.position = { 50.f * i, 50.f * i };
		tile.id = i + 1u;
	}



	// basic window loop
	constexpr sf::Vector2u windowSize{ 960u, 540u };
	sf::RenderWindow window(sf::VideoMode(windowSize), "Cheese Map tutorials");
	while (window.isOpen())
	{
		while (const auto event{ window.pollEvent() }) if (event->is<sf::Event::Closed>()) window.close();

		window.clear(sf::Color(64u, 48u, 32u)); // slightly coloured background
		window.draw(map); // draw the map in the main loop
		window.display();
	}
}

```

> [!NOTE]
> Remember to also draw the map using `window.draw(map);` in the main loop between `window.clear()` and `window.display()`.

We resize `layers` to 1 so that we have a layer to work with.  
Then, we resize that layer's `tiles` vector to have 8 Tiles.  
We then iterate through those 8 tiles and set some of their public properties:  
- size (all tiles are set to size of 50x50)
- position (all tiles are positioned to be arranged in a diagonal pattern)
- id (all tiles are given a different ID from 1-8; we are avoid zero here as it is black, which will become more clear why later)

You can run it already and it should look something like this:  
[<img alt="First Steps" src="https://images2.imgbox.com/26/36/gJkFCYyn_o.png" width="482px">](https://images2.imgbox.com/26/36/gJkFCYyn_o.png)

That diagonal arrangement of coloured rectangles is an entire map, a Layer!  
It's worth remembering that there are 2 main approaches for larger maps:
- 1 large Layer (simpler)
- multiple smaller Layers (allows smaller areas - or "zones" - to be activated or deactivated separately)

### Second Layer
We have a Layer; it's some tiles arranged diagonally.
We can create a second Layer and have it also be drawn by Map.

First thing, we'll do is change the number of Layers created by resizing layers, the vector of Layers, to 2, instead of 1:  
`map.layers.resize(2u);`
> This should replace the `map.layers.resize(1u);`.

We now have 2 Layers. However, we need to set them both up.  
The first has already been set up, so we just need to set up the second one so we'll first resize the number of tiles in this 2nd layer:  
```cpp
map.layers[1u].tiles.resize(numberOfTiles);
```
And, since both layers have the same number of Tiles, we can set them both up within the same loop which can now iterate both of them together. So, this goes within the iterating loop, along with the setting up of the tiles for the 1st layer (it should go after setting up the first Layer's Tile since it uses "tile":  
```cpp
cm::Tile& tile2{ map.layers[1u].tiles[i] };
tile2.size = tile.size;
tile2.position = tile.position;
tile2.id = (i < 7u) ? i + 9u : 0u;
```
> The Tiles' sizes are the same as all the Tiles in the 1st Layer (it uses the 1st Layer's Tile's size).  
> The Tiles' positions are copied from the 1st Layer's Tiles' position.  
> The ID has some logic to determine its value. Basically, it's 8 higher than the 1st Layer's Tile's ID unless it's the last Tile where it sets it to 0.

Running it now should show something like this:  
[<img alt="Second Layer" src="https://images2.imgbox.com/61/0a/PzgwCVH1_o.png" width="482px">](https://images2.imgbox.com/61/0a/PzgwCVH1_o.png)

Oh, since all of the 2nd Layer's Tile are in exactly the same place as the Tiles in the 1st Layer, we can no longer see the 1st Layer's Tiles.

> It's possible that this is not the exact result; the order in which Tiles are drawn are not predictable and it's possible that any of these tiles could be from the 1st Layer or the 2nd Layer. In the above screenshot, however, the 2nd Layer's Tiles have fully replaced the 1st Layer's Tiles.

To move all of the Tiles in the 2nd Layer by the same amount, we _could_ add this amount to "offset" to each of the Tile's positions. However, a Layer has a member called `offset` and this is added to each Tile's position when drawn so we only need to set that offset once and it applies to all of that Layer's tiles:  
```cpp
map.layers[1u].offset = { 20.f, 10.f };
```

Now, with the 2nd Layer being offset, we should get a result like this:  
[<img alt="Second Layer offset" src="https://images2.imgbox.com/38/49/aQFi7p9E_o.png" width="482px">](https://images2.imgbox.com/38/49/aQFi7p9E_o.png)

> Again, it's possible that the 2nd Layer's Tiles are necessarily in front of the 1st Layer's Tiles.

We can see that the Tiles from each Layer are overlapping and in that screenshot, all of the 2nd Layer's Tiles are being drawn last (in front).

We want them behind the 1st Layer's Tiles though so we can use z-ordering.

Basically, a Layer's z-order value determines which order the Layers are drawn - the lower the value the earlier it drawn (the earlier drawn, the further back it appears).

A Layer's default z-order is zero so any different values are drawn in front of any default ones, and then the largest value of z-order is drawn last (at the front).

So, to fix our issue (we want the 2nd Layer to be behind the 1st Layer), we can set their z-orders: 1st Layer to 1 (front), 2nd Layer to 0 (back):  
```cpp
map.layers[0u].zOrder = 1u; // front
map.layers[1u].zOrder = 0u; // back
```

With the z-orders sorted so that the 2nd Layer is behind the 1st Layer, this is result we should see:  
[<img alt="Second Layer z order" src="https://images2.imgbox.com/5d/db/SxxbVcb5_o.png" width="482px">](https://images2.imgbox.com/5d/db/SxxbVcb5_o.png)

### Tile Template

It may now be clear why we used "strange" values for the tile IDs: we simply wanted the 2nd Layer's Tiles to have darker versions of the 1st Layer's Tiles and they aren't organised in way that would make it simply 0-7 and 8-15, with black being at 0, so we had to swap 0 and 8 to give a dark grey on the 1st Layer and black on the 2nd Layer.

A Tile Template is simply some of a tile's properties (tile ID, size - and also something called expand, which is not going to be discussed here - as well its own "active" boolean so that we can toggle it once in the template for many tiles) saved to a vector of templates that can be recalled using an index (for that vector).

This can actually help simplify the usage of our coloured tiles once set up. We'll set up a Tile Template for each colour but arrange them in the order we want them. Then, we can recall them with an index we like, instead of the order we were previous using from the texture atlas (the tile ID).

The vector of Tile Templates in a public member of the Map (`tileTemplates`) so they can be used in multiple Layers.

So, first, we'll resize the vector of Tile Templates to 16 so that we can have one for each colour:  
```cpp
map.tileTemplates.resize(16u);
```

Then, we can iterate through them and set their tile ID to match what we want them be (we basically just swap 0 and 8):  
```cpp
for (std::size_t i{ 0u }; i < map.tileTemplates.size(); ++i)
{
	map.tileTemplates[i].size = { 50.f, 50.f };
	map.tileTemplates[i].id = (i == 0u) ? 8u : (i == 8u) ? 0u : i;
}
```

Now we have the Tile Templates prepared, we can refer to them in our Tiles.

Within the loop iterating the Tiles where we set them up, we need to modify it slightly to use a Tile Template instead.  
To do this, we need to first tell the Tile that it is using a Tile Template using its `isTemplate` member, which is a boolean (defaults to false):  
```cpp
tile.isTemplate = true;
tile2.isTemplate = true;
```

Then, we simply need to set its "ID" to the index of the Tile Template instead. In this case, we simply set 1st Layer's Tiles to 0-7 and 2nd Layer's Tiles to 8-15:  
```cpp
tile.id = i;
tile2.id = i + 8u;
```

Using the Tile Templates to organise the values and put them in the order we want to simplify them, we can now see this:  
[<img alt="Tile Template" src="https://images2.imgbox.com/14/91/WHigSsXW_o.png" width="482px">](https://images2.imgbox.com/14/91/WHigSsXW_o.png)

The colours are also now in the (more logical) order.  
> (based on black, blue, red, magenta, green, cyan, yellow, white as in 3-bit RGB).

### Active Layers
A Layer has a public member called `isActive`.

This is a very simple member; it's a boolean so it can be true or false.

This determines whether or not the Layer is active. If the Layer is active, it will be processed, updated and drawn as normal but, if it is not active, it will be completely ignored.

This allows you to manually switch individual Layers on or off by simply setting this value.

If a Layer is not-active, it will be entirely skipped, saving on processing if you have many Layers that you do not wish to use at once.

### Color
A Layer has a public member called `Color`.

This is of type `sf::Color` and its default value is `sf::Color::White`.

This gives every Tile of the Layer this colour, which is multiplied with the colour in the texture when using the default shader.  
This means a white colour (the default) shows the texture without affecting it whereas a red colour would remove all green and blue components from the texture.

This is useful for special effects and controls the entire Layer at once.

### Update
A Map _must_ be updated to show the latest state.

If any public members are changed, map's update() must be called before drawing. It's fine to call it multiple times, or just once; this does not affect performance.

See the Grid tutorial for some more information on how to use update.

### Final Result
Since we didn't actually change anything during the chapters for Active Grids, Color and Update, our final result hasn't change and will still look like this:  
[<img alt="Tile Template" src="https://images2.imgbox.com/14/91/WHigSsXW_o.png" width="482px">](https://images2.imgbox.com/14/91/WHigSsXW_o.png)

### Conclusion

Try toggling a Layer's active state (`isActive`), possibly by assigning keys to toggle them so that you can toggle them during the execution of the program. Remember, though, to call update every time you change something (or just every frame, preferably after event processing and other updates, but before window rendering/drawing).

You can also try different colours to give to the Layers to see what effect it has. Again, don't forget the update!

Consider also assigning a key to swap the z-orders of the two Layers. Update!

That concludes the Layer tutorial, teaching you how to work with a Layer's Tiles, multiple Layers, including positioning and z-ordering them, as well as using Tile Templates.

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

	// create the Cheese Map (Map) and set its texture
	cm::Map map{};
	map.setTexture(mapTexture);

	// set-up the texture atlas to contain all the tiles in the texture
	map.textureAtlas.resize(numberOfTilesInTexture);
	for (std::size_t i{ 0u }; i < map.textureAtlas.size(); ++i)
		map.textureAtlas[i] = { sf::Vector2f((i % numberOfTilesPerRowInTexture) * sizeOfTilesInTexture.x, (i / numberOfTilesPerRowInTexture) * sizeOfTilesInTexture.y), sf::Vector2f(sizeOfTilesInTexture) };



	// add Layers
	map.layers.resize(2u);

	// offset the 2nd Layer
	map.layers[1u].offset = { 20.f, 10.f };

	// specify z-order for layers
	map.layers[0u].zOrder = 1u; // front
	map.layers[1u].zOrder = 0u; // back

	// add some tile templates
	map.tileTemplates.resize(16u);
	for (std::size_t i{ 0u }; i < map.tileTemplates.size(); ++i)
	{
		map.tileTemplates[i].size = { 50.f, 50.f };
		map.tileTemplates[i].id = (i == 0u) ? 8u : (i == 8u) ? 0u : i;
	}

	// add some tiles
	constexpr std::size_t numberOfTiles{ 8u };
	map.layers[0u].tiles.resize(numberOfTiles);
	map.layers[1u].tiles.resize(numberOfTiles);

	// set up the tiles (using tile templates)
	for (std::size_t i{ 0u }; i < numberOfTiles; ++i)
	{
		cm::Tile& tile{ map.layers[0u].tiles[i] };
		tile.isTemplate = true;
		tile.position = { 50.f * i, 50.f * i };
		tile.id = i;

		cm::Tile& tile2{ map.layers[1u].tiles[i] };
		tile2.isTemplate = true;
		tile2.position = tile.position;
		tile2.id = i + 8u;
	}



	// basic window loop
	constexpr sf::Vector2u windowSize{ 960u, 540u };
	sf::RenderWindow window(sf::VideoMode(windowSize), "Cheese Map tutorials");
	while (window.isOpen())
	{
		while (const auto event{ window.pollEvent() }) if (event->is<sf::Event::Closed>()) window.close();

		window.clear(sf::Color(64u, 48u, 32u)); // slightly coloured background
		window.draw(map); // draw the map in the main loop
		window.display();
	}
}

```

----
**[[Cheese Map Tutorials|Tutorials]]**

----
