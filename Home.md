Welcome to the mesh-llm wiki!

## ビルド手順

cargo, pnpm を使えるようにしておく

```sh
sudo apt update
sudo apt install -y sccache
cargo install just
git clone https://github.com/jimoto-no-llm/mesh-llm.git
cd mesh-llm
just build
```

## メッシュの起動

```sh
./target/debug/mesh-llm serve --model Qwen3-8B-Q4_K_M
```

## メッシュへの参加

```sh
./target/debug/mesh-llm serve --join <token>
```