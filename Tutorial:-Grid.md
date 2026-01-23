
# **Grid** Tutorial
## Basics

- [Introduction](#introduction)
<nobr>| |</nobr> [Introduction](#introduction)
<nobr>| |</nobr> [<nobr>Starting Point</nobr>](#starting-point)
<nobr>| |</nobr> [<nobr>First Steps</nobr>](#first-steps)
<nobr>| |</nobr> [<nobr>Second Grid</nobr>](#first-steps)
<nobr>| |</nobr> [<nobr>Third Grid</nobr>](#first-steps)
<nobr>| |</nobr> [<nobr>Z Order</nobr>](#z-order)
<nobr>| |</nobr> [<nobr>Active Grids</nobr>](#active-grids)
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
> If you have not already followed the First Steps tutorial, it would likely help understanding to follow that one first.

A Grid in Cheese Map is a map type that is specifically for drawing grid-style tile maps.

At its simplest, it's just a mosaic of tiles. However, customising a Grid can make it fall out of that rather strict definition.

Map (the main/control class in Cheese Map) holds a vector of Grids, allowing multiple separate grid-style tile maps to be defined and drawn together. They can be moved so they could be side-by-side, top-to-bottom, diagonally connected, not connected or otherwise positioned, including in front of each other and given 3D distance.

So, to create a Grid, we simply create one in the vector. At its core, it's simply a struct with many public members.  
> It also has a special type for transforming tiles but we'll discuss that later.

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
We need to create to create a Grid in the Map's vector, `grids`.  
> We'll create a new one here but won't go into a lot of details about each feature. Please see the First Steps tutorial for more information about the basic features of Grid if there's something not clear to you.

The Grid that we will first create will:
- use the same texture as in the First Steps tutorial, the 16 colours texture, along with its texture atlas.
- have a grid size of 16x16
- have a tile size of 16x16
- be filled with tile IDs that represent a red colour (either full red, or the darker red)
- not have any invisible tile ID
- be drawn to the window in the main loop (between clear and display)
- have everything else left set to default

> The tile size of 16x16 means that the entire map will be only 512x512 so will not take up the entire window, which will be useful later.

> With a grid size of 16x16, we need a total of 256 tile IDs and the row width is 16.

> [!NOTE]
> The term Grid Size is used often in Cheese Map and its tutorials and it refers to the size of the grid in the map, not the viewable size. This means that it represents the number of columns and rows of the grid.

We can use the following code to set up the Map, texture, and Grid with above settings:  
```cpp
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
map.grids[0u].tileSize = { 16.f, 16.f };
map.grids[0u].tileIds.resize(sizeOfGridMap.x * sizeOfGridMap.y);
// random red colours (2 or 10)
for (auto& tile : map.grids[0u].tileIds)
	tile = ((rand() % 2u) * 8u) + 2u; // trivially randomly choose between 2 or 10

// set invisible ID outside of range (0-15) so that no tiles are invisible
map.grids[0u].invisibleId = numberOfTilesInTexture;
```
> We set the grid's member "invisibleId" to the number of tiles in the texture (16) as this is outside of the range 0-15 that are available for all 16 of the tiles in the texture. This means that if a value of 16 is used, it is an invisible tile. However, we can now access all 16 tiles in the texture using the range 0-15.  

> The default value for invisibleId is 0 so, if we left it at its default, the black colour would be invisible (not drawn). It would be not noticeable in this case since we have a black background but would be noticeable if the background was not black or if tile 0 was not just a black square.

> [!NOTE]
> Remember to also draw the map using `window.draw(map);` in the main loop between `window.clear()` and `window.display()`.

You can run it already and it should look something like this:  
[<img alt="First Steps" src="https://images2.imgbox.com/a1/2b/GPvraSMl_o.png" width="482px">](https://images2.imgbox.com/a1/2b/GPvraSMl_o.png)

That red square is an entire map, a Grid!  
It's worth remembering that there are 2 main approaches for larger maps:
- 1 large Grid (simpler), like in the First Steps tutorial, or even larger!
- multiple smaller Grids (reduces tile data storage required by not storage parts of the map not visible so allows non-rectangular map shapes by piecing together multiple rectangular shaped maps.

### Second Grid
We have a Grid; it's red.
We can create a second Grid and have it also be drawn by Map.

First thing, we'll do is change the number of Grid created by resizing grids, the vector of Grids, to 2, instead of 1:  
`map.grids.resize(2u);`
> This should replace the `map.grids.resize(1u);`.

We now have 2 Grids. However, we need to set them both up.  
The first has already been set up, so we just need to set up the second one:  
```cpp
constexpr sf::Vector2<std::size_t> sizeOfGridMap2{ 16u, 16u };
map.grids[1u].rowWidth = sizeOfGridMap2.x;
map.grids[1u].tileSize = { 16.f, 16.f };
map.grids[1u].tileIds.resize(sizeOfGridMap2.x * sizeOfGridMap2.y);
```
and set its tile IDs:  
```cpp
for (auto& tile : map.grids[1u].tileIds)
	tile = ((rand() % 2u) * 8u) + 4u; // trivially randomly choose between 4 or 12 (green or dark green)
```
and finally, remember to set its invisible ID as well:  
```cpp
map.grids[1u].invisibleId = numberOfTilesInTexture;
```
> [!NOTE]
> Note that we are using 1 (in `map.grids[1u]`) as the index for grids instead of 0.  
> This is the vector index. The 1st Grid is grids[0u] and the 2nd Grid is grids[1u].

If you run at this point, you'll likely see a green Grid _instead_ of the red one. This is because they both at the same **position** so they overlap and the order of which is drawn on top is not predictable but is likely, in this case, to be the second Grid.

For this situation, we'll move its position so that it will be immediately to the right of the first Grid.

First, we need to know how large the first Grid is so we can move the second one by that width.  
This is the grid width (gridSize.x) multiplied by the tile width (tileSize.x):  
```cpp
const sf::Vector2f sizeOfGrid{ map.grids[0u].tileSize.x * sizeOfGridMap.x, map.grids[0u].tileSize.y * sizeOfGridMap.y };
```
> Here we calculated the size of the 1st Grid rather than just its width; we also now have its height.

Then we can move the 2nd Grid by setting its position from the size of the 1st Grid. We only need to set its x position to the size's x value (width) to put them side by side:  
```cpp
map.grids[1u].position.x = sizeOfGrid.x;
```

You can run it already and it should look something like this:  
[<img alt="Second Grid" src="https://images2.imgbox.com/10/16/hSdWQjLE_o.png" width="482px">](https://images2.imgbox.com/10/16/hSdWQjLE_o.png)

It's important to remember that these are 2 completely separate Grids with 2 entirely separate sets of data.  
If we wanted, we could have represented this with a single Grid that is twice as wide, using the same amount of data (256 x 2 = 512).

So, we will now move the second Grid to be 2 tiles lower. We will use the height of the 1st Grid's tile but both Grids have the same tile size in our setup here:  
```cpp
map.grids[1u].position.y = map.grids[0u].tileSize.y * 2.f;
```
And if run now, you can see something like this:  
[<img alt="Second Grid repositioned" src="https://images2.imgbox.com/1d/c2/gs5nX3Ua_o.png" width="482px">](https://images2.imgbox.com/1d/c2/gs5nX3Ua_o.png)

This is still 2 separate Grids and each has 256 values of data (tile IDs) each.  
If we were represent this map using a single Grid, we would need to cover the new height of both (now 16 + 2, due to the movement of the 2nd Grid) so instead of 512, it's now 32 x 18 = 576. That's 64 values that are unnecessary. On a larger scale and with larger gaps, the number of unnecessary values could be massive!

> In fact, even if just these 2 Grids were diagonally connected (corners touched), a single Grid would require 1024 values to represent that area, resulting in a waste of 50% of data.

### Third Grid
We now want another Grid, a third Grid.  
Normally, you'll know how many Grids you want in advance and can resize the vector as necessary before setting them up.  
However, in this case, we'll do something a bit different. Instead of increasing the resize amount and setting it up manually, we'll just copy the 2nd grid and make a 3rd grid out of it and then adjust it slightly to how we want it.

So, to copy a Grid and paste it onto the vector, we can do:  
```cpp
map.grids.push_back(map.grids[1u]);
```
To change the colour from green to blue (but keep the same pattern):  
```cpp
for (auto& tile : map.grids[2u].tileIds)
	tile -= 3u; // adjust from green to blue, keeping the same pattern
```
And, to move it into a position where the top half of it overlaps both the 1st Grid and the 2nd Grid:  
```cpp
map.grids[2u].position = sizeOfGrid / 2.f;
```

The result at this point should look something like this:  
[<img alt="Third Grid" src="https://images2.imgbox.com/11/6e/x9UKHJdB_o.png" width="482px">](https://images2.imgbox.com/11/6e/x9UKHJdB_o.png)

> It may not look identical to this. The order when Grids are overlapping is unpredictable. Each tile could be from a different Grid. However, in a simple set-up, it's likely to look like the shown screenshot. We will look into a way to be in control of the order ("z-order") next and should always be used if any maps are overlapping.

### Z Order
Z ordering is the process of deciding which things are in front or behind other things, resulting in deciding on an order to draw them (back first, to front last).

Each Grid has a public member called **zOrder**. This is of type std::size_t and is therefore an positive integer (or zero).

> The member is name "z" + "Order" (with a capital o, not a zero), to respresent the Grid's z-order.

When Map draws all the maps, Grids and Layers (we'll see more about these in a future tutorial) alike, it orders them by its zOrder value. The lower values are drawn first (behind) and the higher values are drawn last (in front).

> Any values (positive integer or zero) can be used for a z-order value. You could, for example, choose to overlap two maps using 0 and 1, or by using 50 and 10000. The effect is identical; only the order of the values is used, not the magnitude of the values.

> [!NOTE]
> The default value for all maps's z-order is zero. This means that they all have equal influence on how far "forward" they should be drawn. This is useful if maps don't overlap, which is common for many situations. However, if you need overlapping maps, they should all be given a z-order value (or, at least, the ones that should be in front of other maps should be given a higher z-order value.

We will give each Grid a z-order:  
```cpp
map.grids[0u].zOrder = 2u; // 1st Grid (front z-order, 2)
map.grids[1u].zOrder = 0u; // 2nd Grid (back z-order, 0)
map.grids[2u].zOrder = 1u; // 3rd Grid (middle z-order, 1)
```
> This lower values being drawn first, the 2nd Grid will be at the back, the 3rd Grid will be in the middle, and the 1st grid will at the front.

> Explicitly specifying z-orders for overlapping maps is crucial for predictable results.

With z-orders, the result should look something like this:  
[<img alt="Third Grid" src="https://images2.imgbox.com/a9/25/z1Y7CXCI_o.png" width="482px">](https://images2.imgbox.com/a9/25/z1Y7CXCI_o.png)

> You might want to think of zero as the background and other z-order values as either which position in a stack (from the bottom) or some simple version of distance from the background.  
> Remember, though, that z-order _only_ effects the order that they are drawn and nothing else.

### Active Grids
A Grid has a public member called `isActive`.

This is a very simple member; it's a boolean so it can be true or false.

This determines whether or not the Grid is active. If the Grid is active, it will be processed, updated and drawn as normal but, if it is not active, it will be completely ignored.

This allows you to manually switch individual Grids on or off by simply setting this value.

If a Grid is not-active, it will be entirely skipped, saving on processing if you have many Grids that you do not wish to use at once.

### Color
A Grid has a public member called `Color`.

This is of type `sf::Color` and its default value is `sf::Color::White`.

This gives every tile of the Grid this colour, which is multiplied with the colour in the texture when using the default shader.  
This means a white colour (the default) shows the texture without affecting it whereas a red colour would remove all green and blue components from the texture.

In fact, in our Map, we could have set the tiles to white and grey tiles and just set the Grid's colour to change them to red, green and blue.

This is useful for special effects and controls the entire Grid at once.

### Update
A Map _must_ be updated to show the latest state.

A call to update() informs Map that it needs to update, which it will do when drawn (immediately before drawing it) if required.

However, Map automatically calls update() when required whenever you use any of its "setter" methods.

Unfortunately, Map has no idea when you change any of its public members; this includes its Texture Atlas, and all of the Grids, Layers and Tile Templates.

So, if you change any of these things, you should call update() manually. You can do it immediately since the update won't occur until the Map is drawn so you can call it multiple times without causing any further delays.
> [!TIP]
> You may want to call update() in every update section of your loop, meaning that the Map gets updated every frame.

The update method can also take an `sf::View` as a parameter. This is a view to specify which part of the Map to actually consider drawing and how to draw it. There's be more information on how to use the view with Map in a future tutorial.

Basically, if you have things change in your loop (as you almost definitely will), you should call update().

### Final Result
Since we didn't actually change anything during the chapters for Active Grids, Color and Update, our final result hasn't change and will still look like this:  
[<img alt="Third Grid" src="https://images2.imgbox.com/a9/25/z1Y7CXCI_o.png" width="482px">](https://images2.imgbox.com/a9/25/z1Y7CXCI_o.png)

### Conclusion

Try toggling the Grid's active state (`isActive`), possibly by assigning keys to toggle them so that you can toggle them during the execution of the program. Remember, though, to call update every time you change something (or just every frame, preferably after event processing and other updates, but before window rendering/drawing).

You can also try different colours to give to the Grids to see what effect it has. Again, don't forget the update!

That concludes the Grid tutorial, teaching you how to work with multiple Grids, including positioning and z-ordering them.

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

	// add Grids and set their tile IDs
	map.grids.resize(2u);

	// set up Grids
	// 1st Grid
	constexpr sf::Vector2<std::size_t> sizeOfGridMap{ 16u, 16u };
	map.grids[0u].rowWidth = sizeOfGridMap.x;
	map.grids[0u].tileSize = { 16.f, 16.f };
	map.grids[0u].tileIds.resize(sizeOfGridMap.x * sizeOfGridMap.y);
	// 2nd Grid
	constexpr sf::Vector2<std::size_t> sizeOfGridMap2{ 16u, 16u };
	map.grids[1u].rowWidth = sizeOfGridMap2.x;
	map.grids[1u].tileSize = { 16.f, 16.f };
	map.grids[1u].tileIds.resize(sizeOfGridMap2.x * sizeOfGridMap2.y);

	// set Grids' tile IDs
	// 1st Grid
	for (auto& tile : map.grids[0u].tileIds)
		tile = ((rand() % 2u) * 8u) + 2u; // trivially randomly choose between 2 or 10 (red or dark red)
	// 2st Grid
	for (auto& tile : map.grids[1u].tileIds)
		tile = ((rand() % 2u) * 8u) + 4u; // trivially randomly choose between 4 or 12 (green or dark green)

	// set invisible ID outside of range (0-15) so that no tiles are invisible
	map.grids[0u].invisibleId = numberOfTilesInTexture;
	map.grids[1u].invisibleId = numberOfTilesInTexture;

	// calculate size of 1st Grid
	const sf::Vector2f sizeOfGrid{ map.grids[0u].tileSize.x * sizeOfGridMap.x, map.grids[0u].tileSize.y * sizeOfGridMap.y };

	// move 2nd Grid
	map.grids[1u].position.x = sizeOfGrid.x;
	map.grids[1u].position.y = map.grids[0u].tileSize.y * 2.f;

	// duplicate 2nd Grid to create 3rd Grid
	map.grids.push_back(map.grids[1u]);

	// adjust 3rd Grid's tild IDs
	for (auto& tile : map.grids[2u].tileIds)
		tile -= 3u; // adjust from green to blue, keeping the same pattern

	// move 3rd Grid to overlap 1st Grid and 2nd Grid
	map.grids[2u].position = sizeOfGrid / 2.f;

	// change 3rd Grid's z-order by changing its zOrder value
	map.grids[0u].zOrder = 2u; // 1st Grid (front z-order, 2)
	map.grids[1u].zOrder = 0u; // 2nd Grid (back z-order, 0)
	map.grids[2u].zOrder = 1u; // 3rd Grid (middle z-order, 1)

	// basic window loop
	constexpr sf::Vector2u windowSize{ 960u, 540u };
	sf::RenderWindow window(sf::VideoMode(windowSize), "Cheese Map tutorials");
	while (window.isOpen())
	{
		while (const auto event{ window.pollEvent() }) if (event->is<sf::Event::Closed>()) window.close();

		window.clear();
		window.draw(map); // draw the map in the main loop
		window.display();
	}
}

```

----
**[[Cheese Map Tutorials|Tutorials]]**

----
