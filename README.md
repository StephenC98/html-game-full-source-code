<div align="center">

# 🎮 HTML Game Full Source Code

**31 ready-to-play HTML5 games. Full source code. One file per game.**

[![Play now](https://img.shields.io/badge/%E2%96%B6%20PLAY%20NOW-online-ffcc33?style=for-the-badge)](https://stephenc98.github.io/html-game-full-source-code/)
![Games](https://img.shields.io/badge/games-31-ff5c8a?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-single%20file-e34f26?style=for-the-badge&logo=html5&logoColor=white)
![Mobile](https://img.shields.io/badge/mobile-ready-3dd68c?style=for-the-badge)

**English** · [Tiếng Việt](#tiếng-việt)

</div>

> 🚧 **Demo versions.** Every game in this repository is a demo and is not fully finished: you may find rough edges, missing features or bugs.
>
> 📩 **Want any game finished, fixed or customized?** Contact **[nguyenhoangchuong236@gmail.com](mailto:nguyenhoangchuong236@gmail.com)**

## ✨ Why this repo?

- 🕹️ **31 playable demo games:** arcade, shooters, adventure and puzzles, all playable right now.
- 📄 **One file = one game:** HTML, CSS and JavaScript together in a single `index.html`. No frameworks, no bundlers, no `npm install`.
- 📱 **Mobile-first:** built for touch screens, works on desktop too.
- 🧑‍💻 **Learn by reading:** game loops, canvas rendering, collision, timers, level systems, sound and touch controls in plain JavaScript.
- 🚀 **Easy to reuse:** copy one file, change the art and rules, ship your own game.

Originally built for the [Farcade](https://farcade.ai) mini-game platform.

▶️ **Play online:** https://stephenc98.github.io/html-game-full-source-code/

## Games

| Game | Category | Description |
|---|---|---|
| [Think Quick](games/think-quick/) | Arcade | Tap the tile whose color matches the word before the timer runs out. |
| [Tap 1 Then 2](games/tap-1-then-2/) | Arcade | Random numbers pop up. Tap them from smallest to largest, fast! |
| [Halo Jump](games/halo-jump/) | Arcade | Hop between glowing halos with perfect timing. |
| [Leap Rush](games/leap-rush/) | Arcade | A fast leaping runner: jump, dodge and keep going. |
| [Toss the Ball](games/toss-the-ball/) | Arcade | Flick the ball into the target and rack up points. |
| [Blob Runner](games/blob-runner/) | Arcade | Beat each 30-second score goal across 5 stages to win. |
| [Monster Dash](games/monster-dash/) | Arcade | Catch the monsters the board asks for before time runs out. |
| [Crazy Cube](games/crazy-cube/) | Arcade | Keep the crazy cube alive and chase a high score. |
| [Ocean Cleanup](games/ocean-cleanup/) | Arcade | Click falling trash before it reaches the ocean. |
| [Blade Feast](games/blade-feast/) | Arcade | Swipe to slice everything flying across the screen. |
| [Shoot Birds](games/shoot-birds/) | Arcade | Shoot birds out of the sky and watch for the rare special bird. |
| [Cryptogem](games/cryptogem/) | Arcade | Tap the matching color to hop to the next block before time runs out. |
| [Egg Catch](games/hung-trung-ga/) | Arcade | Move the basket to catch the falling eggs and dodge the bad drops. |
| [Sea Battle](games/sea-battle/) | Action | Pick a warship, sink enemy fleets and protect your base. |
| [Land Battle](games/land-battle/) | Action | Retro tank warfare with power-ups. |
| [Tank Battle](games/tank-battle/) | Action | Classic tank shooter: clear each level and defend the fortress. |
| [Bomb It](games/bomb-it/) | Action | Four-player bomber battle against AI opponents. |
| [Battle Number](games/battle-number/) | Action | A number-matching strategy duel against the AI. |
| [Monster Quest](games/monster-quest/) | Adventure | Underwater survival: eat, grow, level up and fight other fish. |
| [Mystic Tamer](games/mystic-tamer/) | Adventure | Draw shapes to catch mythical monsters, but never the princesses. |
| [Sea Adventure](games/sea-adventure/) | Adventure | Guide the pearl through underwater mazes and collect treasure. |
| [Crystal Keeper](games/crystal-keeper/) | Adventure | Collect every treasure while avoiding the shadow hunters. |
| [Forest of Echoes](games/forest-of-echoes/) | Adventure | A retro idle game: gather sticks, build a campfire and unlock the forest. |
| [Pet Match](games/pet-match/) | Puzzle | Connect matching pairs with a path of at most two corners. |
| [Farworld Matching](games/farworld-matching/) | Puzzle | Flip cards and find all the pairs before time runs out. |
| [Farworld Collect](games/farworld-nft-collect/) | Puzzle | Match three identical blocks; only the top blocks can be picked. |
| [Find It](games/find-it/) | Puzzle | Spot and match the items on the board against the clock. |
| [Gold Miner](games/gold-miner/) | Puzzle | Swing the claw, grab gold and hit the level target. |
| [Bầu Cua Tôm Cá](games/bau-cua/) | Puzzle | The Vietnamese folk dice game, played with virtual coins only. |
| [Merge Ball](games/merge-ball/) | Puzzle | Drop balls and merge matching ones into bigger balls for a high score. |
| [Balls](games/balls/) | Puzzle | A simple ball matching game: match the balls and keep your streak alive. |

## Run locally

Every game is a static page, so any static file server works:

```bash
# from the repository root
npx serve .
# or
python -m http.server 8000
```

Then open `http://localhost:8000/` (or the port shown). You can also double-click a game's `index.html`, but some browsers block audio or remote assets on `file://` pages.

## Publish with GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`.
3. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Project structure

```
.
├── index.html            # game gallery / home page
└── games/
    └── <game-name>/
        └── index.html    # the whole game in a single file
```

## Notes

- **Farcade SDK:** the games load `@farcade/game-sdk` from a CDN to report scores and "game over" events to Farcade. Outside Farcade the SDK calls do nothing (you may see a harmless `gameStart is not a function` message in the console) and the games play normally.
- **Remote assets:** most images and sounds are loaded from Farcade's asset storage (`*.public.blob.vercel-storage.com`) and other CDNs. If one of those links goes offline, that asset will stop loading.
- **Mobile first:** the games were designed for phone screens; on desktop some layouts look best in a narrow window or with the browser's device emulation.

---

## Tiếng Việt

> 🚧 **Bản demo.** Tất cả game trong repo này đều là bản demo, chưa hoàn thiện hoàn toàn: có thể còn lỗi hoặc thiếu tính năng.
>
> 📩 **Cần hoàn thiện, sửa lỗi hoặc tùy chỉnh game nào?** Liên hệ **[nguyenhoangchuong236@gmail.com](mailto:nguyenhoangchuong236@gmail.com)**

**31 game HTML5 chơi ngay, kèm đầy đủ mã nguồn — mỗi game chỉ một file.**

- 🕹️ **31 game demo:** arcade, bắn súng, phiêu lưu, giải đố, chơi được ngay.
- 📄 **Một file = một game:** HTML, CSS, JavaScript gói gọn trong một `index.html`. Không framework, không cần `npm install`.
- 📱 **Ưu tiên điện thoại:** chơi tốt trên màn hình cảm ứng, vẫn chạy trên máy tính.
- 🧑‍💻 **Học bằng cách đọc code:** vòng lặp game, vẽ canvas, va chạm, đếm giờ, tăng cấp, âm thanh, điều khiển cảm ứng bằng JavaScript thuần.
- 🚀 **Dễ tái sử dụng:** copy một file, đổi hình và luật chơi là có game mới.

Ban đầu được làm cho nền tảng mini game [Farcade](https://farcade.ai).

▶️ **Chơi online:** https://stephenc98.github.io/html-game-full-source-code/

### Danh sách game

| Game | Thể loại | Mô tả |
|---|---|---|
| [Think Quick](games/think-quick/) | Arcade | Chạm vào ô có màu đúng với chữ trước khi hết giờ. |
| [Tap 1 Then 2](games/tap-1-then-2/) | Arcade | Các số ngẫu nhiên hiện ra, bấm từ nhỏ đến lớn thật nhanh. |
| [Halo Jump](games/halo-jump/) | Arcade | Nhảy giữa các vòng sáng, căn thời gian thật chuẩn. |
| [Leap Rush](games/leap-rush/) | Arcade | Chạy và nhảy liên tục, né chướng ngại vật. |
| [Toss the Ball](games/toss-the-ball/) | Arcade | Ném bóng trúng đích để ghi điểm. |
| [Blob Runner](games/blob-runner/) | Arcade | Đạt điểm mục tiêu trong 30 giây ở mỗi màn, qua đủ 5 màn để thắng. |
| [Monster Dash](games/monster-dash/) | Arcade | Bắt đúng loại quái vật được yêu cầu trước khi hết giờ. |
| [Crazy Cube](games/crazy-cube/) | Arcade | Giữ cho khối lập phương sống sót và phá kỷ lục. |
| [Ocean Cleanup](games/ocean-cleanup/) | Arcade | Nhặt rác đang rơi trước khi nó rơi xuống biển. |
| [Blade Feast](games/blade-feast/) | Arcade | Vuốt để chém mọi thứ bay ngang màn hình. |
| [Shoot Birds](games/shoot-birds/) | Arcade | Bắn chim và săn con chim đặc biệt hiếm gặp. |
| [Cryptogem](games/cryptogem/) | Arcade | Bấm đúng màu để nhảy sang khối tiếp theo trước khi hết giờ. |
| [Hứng Trứng Gà](games/hung-trung-ga/) | Arcade | Di chuyển giỏ hứng trứng rơi, tránh những thứ không nên hứng. |
| [Sea Battle](games/sea-battle/) | Hành động | Chọn chiến hạm, đánh chìm hạm đội địch, bảo vệ căn cứ. |
| [Land Battle](games/land-battle/) | Hành động | Đấu xe tăng phong cách retro, có vật phẩm hỗ trợ. |
| [Tank Battle](games/tank-battle/) | Hành động | Bắn xe tăng cổ điển: qua màn và bảo vệ pháo đài. |
| [Bomb It](games/bomb-it/) | Hành động | Đặt bom đấu 4 người với máy. |
| [Battle Number](games/battle-number/) | Hành động | Đấu trí ghép số với AI. |
| [Monster Quest](games/monster-quest/) | Phiêu lưu | Sinh tồn dưới biển: ăn, lớn lên, lên cấp và chiến đấu. |
| [Mystic Tamer](games/mystic-tamer/) | Phiêu lưu | Vẽ hình để bắt quái vật, nhưng đừng bắt công chúa. |
| [Sea Adventure](games/sea-adventure/) | Phiêu lưu | Dẫn viên ngọc qua mê cung dưới đáy biển. |
| [Crystal Keeper](games/crystal-keeper/) | Phiêu lưu | Nhặt hết kho báu và tránh bọn thợ săn bóng tối. |
| [Forest of Echoes](games/forest-of-echoes/) | Phiêu lưu | Game idle phong cách retro: nhặt củi, dựng lửa trại, mở khóa khu rừng. |
| [Pet Match](games/pet-match/) | Giải đố | Nối các cặp giống nhau bằng đường gấp khúc tối đa 2 góc. |
| [Farworld Matching](games/farworld-matching/) | Giải đố | Lật thẻ tìm cặp trước khi hết giờ. |
| [Farworld Collect](games/farworld-nft-collect/) | Giải đố | Ghép 3 khối giống nhau, chỉ được chọn khối trên cùng. |
| [Find It](games/find-it/) | Giải đố | Tìm và ghép đồ vật trên bàn chơi trong thời gian giới hạn. |
| [Gold Miner](games/gold-miner/) | Giải đố | Thả móc gắp vàng để đạt chỉ tiêu mỗi màn. |
| [Bầu Cua Tôm Cá](games/bau-cua/) | Giải đố | Trò lắc bầu cua dân gian, chỉ dùng xu ảo. |
| [Merge Ball](games/merge-ball/) | Giải đố | Thả bóng, gộp các quả giống nhau thành quả lớn hơn để ghi điểm. |
| [Balls](games/balls/) | Giải đố | Game ghép bóng đơn giản, ghép đúng để giữ chuỗi điểm. |

### Chạy trên máy

Đây là các trang tĩnh, dùng server tĩnh bất kỳ:

```bash
# tại thư mục gốc của repo
npx serve .
# hoặc
python -m http.server 8000
```

Sau đó mở `http://localhost:8000/`. Cũng có thể mở trực tiếp file `index.html` của từng game, nhưng một số trình duyệt sẽ chặn âm thanh hoặc asset từ xa khi chạy bằng `file://`.

### Đăng lên GitHub Pages

1. Đẩy thư mục này lên một repo GitHub.
2. Vào **Settings → Pages**, chọn **Source** là *Deploy from a branch*, nhánh `main`, thư mục `/ (root)`.
3. Khoảng một phút sau trang sẽ chạy tại `https://<your-username>.github.io/<repo-name>/`.

### Lưu ý

- **Farcade SDK:** các game nạp `@farcade/game-sdk` từ CDN để gửi điểm và sự kiện "game over" về Farcade. Khi chạy ngoài Farcade, các lệnh SDK không có tác dụng (console có thể báo `gameStart is not a function`, không ảnh hưởng gì) và game vẫn chơi bình thường.
- **Asset từ xa:** phần lớn hình ảnh và âm thanh được tải từ kho lưu trữ của Farcade (`*.public.blob.vercel-storage.com`) và một số CDN khác. Nếu link nào ngừng hoạt động thì asset đó sẽ không hiện.
- **Ưu tiên điện thoại:** game được thiết kế cho màn hình điện thoại. Trên máy tính, một số giao diện sẽ đẹp hơn khi thu hẹp cửa sổ hoặc bật chế độ giả lập thiết bị của trình duyệt.
