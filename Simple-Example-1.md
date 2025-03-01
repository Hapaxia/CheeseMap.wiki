## Description
A very basic example that shows the very short steps required to set up a simple grid map.

## Code
```cpp
#include <SFML/Graphics.hpp>
#include <Cheesemap.hpp>

int main()
{
	// load the texture
	sf::Texture mapTexture;
	if (!mapTexture.loadFromFile("resources/16colours(16x16_4x4each).png"))
		return EXIT_FAILURE;

	// some constants that define the format of the tiles inside the texture
	const std::size_t numberOfTilesInTexture{ 16u };
	const sf::Vector2<std::size_t> sizeOfTilesInTexture{ 4u, 4u };
	const std::size_t numberOfTilesPerRowInTexture{ 4u };

	// create the Cheese Map and set its texture
	cm::Map map;
	map.setTexture(mapTexture);

	// set-up the texture atlas to contain all the tiles in the texture
	map.textureAtlas.resize(numberOfTilesInTexture);
	for (std::size_t i{ 0u }; i < map.textureAtlas.size(); ++i)
		map.textureAtlas[i] = { sf::Vector2f(i % numberOfTilesPerRowInTexture * sizeOfTilesInTexture.x, i / numberOfTilesPerRowInTexture * sizeOfTilesInTexture.y), sf::Vector2f(sizeOfTilesInTexture) };
	
	// add a grid map with random tile IDs
	map.grids.resize(1u);
	const sf::Vector2<std::size_t> sizeOfGridMap{ 24u, 6u };
	map.grids[0u].rowWidth = sizeOfGridMap.x;
	map.grids[0u].tileSize = { 50.f, 50.f };
	map.grids[0u].tileIds.resize(sizeOfGridMap.x * sizeOfGridMap.y);
	for (auto& tile : map.grids[0u].tileIds)
		tile = rand() % numberOfTilesInTexture; // trivially random, just for an example

	// basic window loop
	sf::RenderWindow window(sf::VideoMode({ 960u, 540u }), "Cheese Map - simple example 1");
	sf::View mapView(window.getDefaultView());
	sf::Clock clock;
	while (window.isOpen())
	{
		while (const auto event{ window.pollEvent() }) if (event->is<sf::Event::Closed>()) window.close();
		const float time{ clock.getElapsedTime().asSeconds() };
		mapView.setCenter({ std::round(500.f + std::cos(time * 2.f) * 200.f), std::round(0.f + std::sin(time * 2.f) * 30.f) }); // move the view around based on the time
		map.update(mapView);
		window.clear();
		window.setView(mapView);
		window.draw(map);
		window.display();
	}
}
```

## Result
The above code produces this animation:  
![Simple Example 1 GIF](https://i.imgur.com/GF7UIg9.gif "Simple Example 1 GIF")  
Note: the texture for this example is available, along with more examples, in [the examples folder](https://github.com/Hapaxia/CheeseMap/tree/master/examples), although you can use your own images.