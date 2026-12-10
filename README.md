# Anime Power Draft

A 2 to 4 player browser game. Everyone gets $20 to draft anime characters, then the teams battle using each anime's power system.

## Put it online with GitHub Pages (free, about 5 minutes)

1. Sign in at https://github.com and click **New repository**. Name it `anime-power-draft`, set it to **Public**, and click **Create repository**.
2. On the new repository page, click **uploading an existing file**. Drag in all the files from this folder (`index.html`, `peerjs.min.js`, `PEERJS-LICENSE`, `README.md`) and click **Commit changes**.
3. Go to **Settings > Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, and click **Save**.
4. Wait a minute or two, then refresh that page. It shows your game's address, like `https://YOUR-NAME.github.io/anime-power-draft/`.

## Playing

- One person opens the game, types a name and clicks **Create game**. They are the host.
- The host clicks **Copy invite link** and sends it to friends. Friends open it on any phone or computer, type a name and click **Join**.
- When everyone is in, the host clicks **Start the draft**.
- The host must keep their tab open until the game ends, because the game runs in the host's browser. If anyone refreshes, they rejoin automatically.
- No accounts or sign-ups are needed.

## How the online part works

Players connect straight to the host's browser (peer to peer, using the open-source PeerJS library and its free public matchmaking server). There is no database, so nothing is saved after the game.

On a few strict networks (some school, office or mobile networks), a direct connection can fail. If a friend can never join, try a different Wi-Fi or mobile data.
