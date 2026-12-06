# GAME

브라우저에서 바로 여는 게임 두 가지.

Two small games that run in the browser. There is no account, no build step, and no server of their own.

## Magic Potion Sort

매직 포션 정렬. 색깔이 다른 물약을 같은 색끼리 모아 병을 정리하는 퍼즐이다.

A potion-sorting puzzle. Pour colored liquids until each bottle is a single color. The page is in Korean and can be installed on a phone.

Serve the folder so the offline worker can register:

```bash
cd sort/public
python3 -m http.server 8743
```

Open http://127.0.0.1:8743

## Bubble Turtles

한 파일로 된 아케이드 게임이다. 등장인물, 그림, 레벨, 음악은 직접 만든 것이다.

A single-file arcade game. The characters, art, levels, and music are original.

Open `bubble/public/index.html` in a browser. `bubble/bubble-turtles.html` is the same game.

Player 1 uses the arrow keys, Z to jump, and X for a bubble. Player 2 uses A and D, Space to jump, and Shift or F for a bubble. Enter starts, P pauses, and M mutes. On a phone, the on-screen buttons appear.

## License

MIT. See [LICENSE](LICENSE).
