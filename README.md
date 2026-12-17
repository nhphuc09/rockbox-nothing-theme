<div align="center">

# Rockbox Nothing / CMF theme

[![release](https://img.shields.io/github/v/release/nhphuc09/rockbox-nothing-theme?label=release&color=D71921)](https://github.com/nhphuc09/rockbox-nothing-theme/releases/latest)
[![downloads](https://img.shields.io/github/downloads/nhphuc09/rockbox-nothing-theme/total?label=downloads&color=brightgreen)](https://github.com/nhphuc09/rockbox-nothing-theme/releases)
[![license](https://img.shields.io/github/license/nhphuc09/rockbox-nothing-theme?label=license&color=555)](LICENSE)
[![device](https://img.shields.io/badge/iPod%20Classic-Rockbox-1a1a1a)](https://www.rockbox.org/)
[![screen](https://img.shields.io/badge/screen-320×240-1a1a1a)](#)
[![font](https://img.shields.io/badge/font-dot--matrix%205×7-D71921)](#)
[![vietnamese](https://img.shields.io/badge/Tiếng%20Việt-supported-FF6A13)](#)

[![English](https://img.shields.io/badge/🇬🇧-English-1a1a1a?style=for-the-badge)](#english)
[![Tiếng Việt](https://img.shields.io/badge/🇻🇳-Tiếng%20Việt-D71921?style=for-the-badge)](#tiếng-việt)

![Preview](assets/preview.png)

</div>

---

## English

A Rockbox theme for the **iPod Classic (320×240)** in the style of Nothing and CMF phones.

### Features

- **Dot-matrix type everywhere**: a 5×7 dot font for the clock, the page titles, the menus and the track info. Vietnamese letters (ơ, ư, ạ, ầ, ổ…) are included.
- **Now Playing**: round "vinyl" album art, big dot-matrix elapsed time, dotted progress bar, shuffle · prev · play/pause · next · repeat.
- **Menus**: big dot clock and date on the main menu, dot-grid background, and a mini player card.
- **USB screen**: when the iPod is connected to a computer, Rockbox's own USB logo is replaced by a dot-matrix USB symbol, `CONNECTED / TO COMPUTER` and a `DO NOT UNPLUG` card.
- **Quick Screen and Pitch screen**: a dot-matrix `QUICK` / `PITCH` title and a layout with room for every item.
- **Glyph ring battery**: a ring of 12 dots that lights up clockwise with the real battery level, inspired by the Glyph lights. It turns to the accent colour at 20% or less, and gets a centre dot while charging. Next to it: the time, a dot-matrix bolt while charging and a dot-matrix lock when the Hold switch is on.
- **Effects**:
  - a blinking accent dot while music plays
  - animated dot-matrix equaliser
  - a volume popup with a dotted volume bar
  - a `NEXT > …` line in the last 15 seconds of a track
- **3 variants**:

| Theme | Background | Accent | Play button |
|---|---|---|---|
| `nothing` | black | red | round |
| `nothing-light` | white | red | round |
| `cmf` | graphite | orange | rounded square |

![Variants](assets/variants.png)

![USB and Quick Screen](assets/screens.png)

![Glyph ring battery](assets/status.png)

### Installation

1. Download `rockbox-nothing-theme.zip` from the [latest release](https://github.com/nhphuc09/rockbox-nothing-theme/releases/latest), or copy the `.rockbox` folder from this repository.
2. Extract it to the **root** of your iPod. The `.rockbox` folder merges into your existing `.rockbox` folder.
3. On the iPod: **Settings → Theme Settings → Browse Theme Files** → pick `nothing`, `nothing-light` or `cmf`.

For album art, put a `cover.jpg` in the album folder or embed the art in the music files. Use baseline JPEG, not progressive.

![Effects](assets/effects.gif)

---

## Tiếng Việt

Theme Rockbox cho **iPod Classic (320×240)** theo phong cách điện thoại Nothing và CMF.

### Tính năng

- **Toàn bộ chữ là chấm bi**: font chấm 5×7 cho đồng hồ, tiêu đề trang, menu và thông tin bài hát. Có đủ chữ tiếng Việt (ơ, ư, ạ, ầ, ổ…).
- **Màn hình đang phát**: ảnh bìa tròn kiểu đĩa than, thời gian đã phát bằng số chấm lớn, thanh tiến trình dạng chấm, các nút shuffle · lùi · phát/dừng · tới · lặp lại.
- **Menu**: đồng hồ chấm lớn và ngày ở menu chính, nền lưới chấm, thẻ mini player.
- **Màn hình USB**: khi cắm iPod vào máy tính, logo USB mặc định của Rockbox được thay bằng biểu tượng USB vẽ bằng chấm, chữ `CONNECTED / TO COMPUTER` và thẻ `DO NOT UNPLUG`.
- **Quick Screen và màn hình Pitch**: tiêu đề `QUICK` / `PITCH` chữ chấm, bố cục đủ chỗ cho mọi mục.
- **Pin dạng vòng Glyph**: vòng 12 chấm sáng dần theo chiều kim đồng hồ theo mức pin thật, lấy cảm hứng từ đèn Glyph. Vòng chuyển sang màu nhấn khi pin còn 20% trở xuống, và có thêm chấm ở giữa khi đang sạc. Bên cạnh là giờ, tia sét chấm khi đang sạc và ổ khoá chấm khi gạt nút Hold.
- **Hiệu ứng**:
  - chấm màu nhấp nháy khi đang phát nhạc
  - sóng nhạc dạng ma trận chấm chuyển động
  - popup âm lượng với thanh âm lượng dạng chấm
  - dòng `NEXT > …` trong 15 giây cuối bài
- **3 bản màu**:

| Theme | Nền | Màu nhấn | Nút play |
|---|---|---|---|
| `nothing` | đen | đỏ | tròn |
| `nothing-light` | trắng | đỏ | tròn |
| `cmf` | xám than | cam | vuông bo góc |

![Màn hình USB và Quick Screen](assets/screens.png)

![Pin dạng vòng Glyph](assets/status.png)

### Cài đặt

1. Tải `rockbox-nothing-theme.zip` ở [bản phát hành mới nhất](https://github.com/nhphuc09/rockbox-nothing-theme/releases/latest), hoặc chép thư mục `.rockbox` trong repo này.
2. Giải nén vào **thư mục gốc** của iPod. Thư mục `.rockbox` sẽ gộp vào thư mục `.rockbox` có sẵn.
3. Trên iPod: **Settings → Theme Settings → Browse Theme Files** → chọn `nothing`, `nothing-light` hoặc `cmf`.

Ảnh bìa: đặt `cover.jpg` trong thư mục album hoặc nhúng ảnh vào file nhạc. Dùng JPEG baseline, không dùng progressive.

---

## License · Giấy phép

- Theme files: [MIT](LICENSE). · File theme: [MIT](LICENSE).
- The dot-matrix fonts in `.rockbox/fonts` are built from [Doto](https://github.com/oliverlalan/Doto) and stay under the SIL Open Font License 1.1, see [`OFL-Doto.txt`](.rockbox/fonts/OFL-Doto.txt). · Các font chấm trong `.rockbox/fonts` được dựng từ Doto và giữ giấy phép SIL Open Font License 1.1.

Unofficial fan project, not affiliated with or endorsed by Nothing Technology Ltd. or CMF. · Dự án cá nhân, không liên quan và không được Nothing hay CMF bảo trợ.
