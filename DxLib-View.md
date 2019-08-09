### Rect

```cpp
#include <DTL.hpp>
#include <DxLib.h>

namespace System {
	bool Update() noexcept { return (DxLib::ScreenFlip() != -1 && DxLib::ProcessMessage() != -1); }
}

void Main();

int WINAPI WinMain(HINSTANCE, HINSTANCE, LPSTR, int) {
	DxLib::SetOutApplicationLogValidFlag(FALSE);
	DxLib::ChangeWindowMode(TRUE);
	DxLib::SetGraphMode(512, 256, 32);
	if (DxLib::DxLib_Init() == -1) return -1;
	DxLib::SetDrawScreen(DX_SCREEN_BACK);
	DxLib::SetMainWindowText("Sample");
	Main();
	return DxLib::DxLib_End();
}

constexpr std::size_t size_x{ 14 };
constexpr std::size_t size_y{ 11 };

void Main() {

	using shape_t = std::uint_fast8_t;

	shape_t draw_value{};

	std::unique_ptr<shape_t[][size_x] > matrix(new(std::nothrow) shape_t[size_y][size_x]);
	for (std::size_t row{}; row < size_y; ++row)
		for (std::size_t col{}; col < size_x; ++col)
			matrix[row][col] = 0;

	WaitKey();

	constexpr int update_fps{ 30 };
	int now_fps{ update_fps };
	while (System::Update()) {
		if ((++now_fps) < update_fps) continue;
		now_fps = 0;

		ClearDrawScreen();
		clsDx();
		dtl::shape::Rect<shape_t>(draw_value).draw(matrix, size_x, size_y);
		printfDx("\n dtl::shape::Rect<shape_t>(%02d).draw(matrix);\n\n ", (int)draw_value);
		for (std::size_t row{}; row < size_y; ++row) {
			for (std::size_t col{}; col < size_x; ++col) {
				printfDx("%02d,", (int)matrix[row][col]);
			}
			printfDx("\n ");
		}
		++draw_value;
	}
}
```