# HTML Mini Games

**English** · [Tiếng Việt](#tiếng-việt)

> 📩 **Want to buy a game or get in touch?** Contact **[nguyenhoangchuong236@gmail.com](mailto:nguyenhoangchuong236@gmail.com)**

A collection of **26 single-file HTML5 mini games**, originally built for the [Farcade](https://farcade.ai) platform. Each game is one self-contained `index.html` (HTML + CSS + JavaScript in a single file), so it's easy to open, read and learn from.

▶️ **Play online:** `https://<your-username>.github.io/<repo-name>/` (after enabling GitHub Pages, see below)

## Games

| Game | Category | Description |
|---|---|---|
| [Think Quick](games/think-quick/) | Arcade | Tap the tile whose color matches the word before the timer runs out. |
| [Tap 1 Then 2](games/tap-1-then-2/) | Arcade | Tap the numbered tiles in order, as fast as you can. |
| [Halo Jump](games/halo-jump/) | Arcade | Hop between glowing halos with perfect timing. |
| [Leap Rush](games/leap-rush/) | Arcade | A fast leaping runner: jump, dodge and keep going. |
| [Toss the Ball](games/toss-the-ball/) | Arcade | Flick the ball into the target and rack up points. |
| [Blob Runner](games/blob-runner/) | Arcade | Run, dodge and reach the target score in 30 seconds. |
| [Monster Dash](games/monster-dash/) | Arcade | Catch the monsters the board asks for before time runs out. |
| [Crazy Cube](games/crazy-cube/) | Arcade | Keep the crazy cube alive and chase a high score. |
| [Ocean Cleanup](games/ocean-cleanup/) | Arcade | Click falling trash before it reaches the ocean. |
| [Blade Feast](games/blade-feast/) | Arcade | Swipe to slice everything flying across the screen. |
| [Shoot Birds](games/shoot-birds/) | Arcade | Shoot birds out of the sky and watch for the rare special bird. |
| [Sea Battle](games/sea-battle/) | Action | Pick a warship, sink enemy fleets and protect your base. |
| [Land Battle](games/land-battle/) | Action | Retro tank warfare with power-ups. |
| [Tank Battle](games/tank-battle/) | Action | Classic tank shooter: clear each level and defend the fortress. |
| [Bomb It](games/bomb-it/) | Action | Four-player bomber battle against AI opponents. |
| [Battle Number](games/battle-number/) | Action | A number-matching strategy duel against the AI. |
| [Monster Quest](games/monster-quest/) | Adventure | Underwater survival: eat, grow, level up and fight other fish. |
| [Mystic Tamer](games/mystic-tamer/) | Adventure | Draw shapes to catch mythical monsters, but never the princesses. |
| [Sea Adventure](games/sea-adventure/) | Adventure | Guide the pearl through underwater mazes and collect treasure. |
| [Crystal Keeper](games/crystal-keeper/) | Adventure | Collect every treasure while avoiding the shadow hunters. |
| [Pet Match](games/pet-match/) | Puzzle | Connect matching pairs with a path of at most two corners. |
| [Farworld Matching](games/farworld-matching/) | Puzzle | Flip cards and find all the pairs before time runs out. |
| [Farworld Collect](games/farworld-nft-collect/) | Puzzle | Match three identical blocks; only the top blocks can be picked. |
| [Find It](games/find-it/) | Puzzle | Spot and match the items on the board against the clock. |
| [Gold Miner](games/gold-miner/) | Puzzle | Swing the claw, grab gold and hit the level target. |
| [Bầu Cua Tôm Cá](games/bau-cua/) | Puzzle | The Vietnamese folk dice game, played with virtual coins only. |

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

> 📩 **Muốn mua game hoặc liên hệ?** Email: **[nguyenhoangchuong236@gmail.com](mailto:nguyenhoangchuong236@gmail.com)**

Bộ sưu tập **26 game HTML5 một file**, ban đầu được làm cho nền tảng [Farcade](https://farcade.ai). Mỗi game là một file `index.html` duy nhất (gồm cả HTML, CSS và JavaScript) nên rất dễ mở ra đọc và tham khảo.

▶️ **Chơi online:** `https://<your-username>.github.io/<repo-name>/` (sau khi bật GitHub Pages, xem bên dưới)

### Danh sách game

| Game | Thể loại | Mô tả |
|---|---|---|
| [Think Quick](games/think-quick/) | Arcade | Chạm vào ô có màu đúng với chữ trước khi hết giờ. |
| [Tap 1 Then 2](games/tap-1-then-2/) | Arcade | Chạm các ô số theo thứ tự, càng nhanh càng tốt. |
| [Halo Jump](games/halo-jump/) | Arcade | Nhảy giữa các vòng sáng, căn thời gian thật chuẩn. |
| [Leap Rush](games/leap-rush/) | Arcade | Chạy và nhảy liên tục, né chướng ngại vật. |
| [Toss the Ball](games/toss-the-ball/) | Arcade | Ném bóng trúng đích để ghi điểm. |
| [Blob Runner](games/blob-runner/) | Arcade | Chạy, né và đạt điểm mục tiêu trong 30 giây. |
| [Monster Dash](games/monster-dash/) | Arcade | Bắt đúng loại quái vật được yêu cầu trước khi hết giờ. |
| [Crazy Cube](games/crazy-cube/) | Arcade | Giữ cho khối lập phương sống sót và phá kỷ lục. |
| [Ocean Cleanup](games/ocean-cleanup/) | Arcade | Nhặt rác đang rơi trước khi nó rơi xuống biển. |
| [Blade Feast](games/blade-feast/) | Arcade | Vuốt để chém mọi thứ bay ngang màn hình. |
| [Shoot Birds](games/shoot-birds/) | Arcade | Bắn chim và săn con chim đặc biệt hiếm gặp. |
| [Sea Battle](games/sea-battle/) | Hành động | Chọn chiến hạm, đánh chìm hạm đội địch, bảo vệ căn cứ. |
| [Land Battle](games/land-battle/) | Hành động | Đấu xe tăng phong cách retro, có vật phẩm hỗ trợ. |
| [Tank Battle](games/tank-battle/) | Hành động | Bắn xe tăng cổ điển: qua màn và bảo vệ pháo đài. |
| [Bomb It](games/bomb-it/) | Hành động | Đặt bom đấu 4 người với máy. |
| [Battle Number](games/battle-number/) | Hành động | Đấu trí ghép số với AI. |
| [Monster Quest](games/monster-quest/) | Phiêu lưu | Sinh tồn dưới biển: ăn, lớn lên, lên cấp và chiến đấu. |
| [Mystic Tamer](games/mystic-tamer/) | Phiêu lưu | Vẽ hình để bắt quái vật, nhưng đừng bắt công chúa. |
| [Sea Adventure](games/sea-adventure/) | Phiêu lưu | Dẫn viên ngọc qua mê cung dưới đáy biển. |
| [Crystal Keeper](games/crystal-keeper/) | Phiêu lưu | Nhặt hết kho báu và tránh bọn thợ săn bóng tối. |
| [Pet Match](games/pet-match/) | Giải đố | Nối các cặp giống nhau bằng đường gấp khúc tối đa 2 góc. |
| [Farworld Matching](games/farworld-matching/) | Giải đố | Lật thẻ tìm cặp trước khi hết giờ. |
| [Farworld Collect](games/farworld-nft-collect/) | Giải đố | Ghép 3 khối giống nhau, chỉ được chọn khối trên cùng. |
| [Find It](games/find-it/) | Giải đố | Tìm và ghép đồ vật trên bàn chơi trong thời gian giới hạn. |
| [Gold Miner](games/gold-miner/) | Giải đố | Thả móc gắp vàng để đạt chỉ tiêu mỗi màn. |
| [Bầu Cua Tôm Cá](games/bau-cua/) | Giải đố | Trò lắc bầu cua dân gian, chỉ dùng xu ảo. |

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
