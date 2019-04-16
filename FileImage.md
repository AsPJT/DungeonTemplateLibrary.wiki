# Sample

```cpp
#include <DTL.hpp>
#include <cstdint>
#include <cstddef>
#include <memory>
#include <new>

int main() {

	using shape_t = std::uint_fast8_t;
	constexpr std::size_t width{ 1025 };
	constexpr std::size_t height{ 1025 };
	constexpr dtl::storage::Image_Palette color_sub{ 12 };

	std::unique_ptr<shape_t[][width]> matrix(new(std::nothrow) shape_t[height][width]);

	const dtl::utility::Init<shape_t> init(0);
	const dtl::shape::DiamondSquareAverageIsland<shape_t> dsai(0, 160, 90);

	for (std::size_t i{}; i < 1; ++i) {

		init.draw(matrix, width, height);
		dsai.draw(matrix, width, height);

		dtl::storage::FileImage<shape_t, width, height, dtl::storage::primary_colors_rgb>(matrix,
			[color_sub](const shape_t value_, dtl::storage::Image_Palette * color) {
				color[dtl::storage::image_red] = static_cast<dtl::storage::Image_Palette>(28 + 120 * value_ / 255) / color_sub * color_sub;
				color[dtl::storage::image_green] = static_cast<dtl::storage::Image_Palette>(26 + 189 * value_ / 255) / color_sub * color_sub;
				color[dtl::storage::image_blue] = static_cast<dtl::storage::Image_Palette>(162 - 83 * value_ / 255) / color_sub * color_sub;
			}).writePNG("island1025_" + std::to_string(i) + ".png");

	}

	return 0;
}
```

