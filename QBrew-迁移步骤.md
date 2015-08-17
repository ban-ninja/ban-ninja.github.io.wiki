# 老版本 qbrew 的工作原理

1. 对 Homebrew 进行了改造，使其支持环境变量 `HOMEBREW_BOTTLE_ROOT_URL`  （但是该 pull request 没有被官方接受，官方自己出了另外功能一样的环境变量 `HOMEBREW_BOTTLE_DOMAIN`）
1. 设置 Homebrew 仓库到 github.com/justmao945/Homebrew.git
1. 设置环境变量 `HOMEBREW_BOTTLE_ROOT_URL` 为 `http://7xk4h3.dl2.z0.glb.qiniucdn.com`

# 新版本镜像源工作原理

由于官方 Homebrew 已经支持了设置环境变量 `HOMEBREW_BOTTLE_DOMAIN` 来支持外部二进制镜像源，所以无需另外设置 Homebrew Git 仓库了。为了加快访问速度，可以使用国内的 GitCafe 源 `https://gitcafe.com/ban-ninja/Homebrew.git`.

# 迁移步骤

1. 假如之前没使用过 qbrew，则不需要迁移，则仅设置环境变量 `HOMEBREW_BOTTLE_DOMAIN` 就足够了
1. 直接使用 `brew update` 会失败，所以必须直接使用 git 进行操作
1.

  ```sh
# Homebrew 的元数据就是存储在 git 仓库当中，所以可以使用 git 命令操作
cd /usr/local

# 设置元数据仓库上游
git remote set-url origin https://gitcafe.com/ban-ninja/homebrew.git

# 同步上游数据，注意不要使用 git pull，会有冲突，这也是 brew update 会失败的原因，因为它正是使用 git pull 命令
git fetch --all

# 强制使用上游数据覆盖本地数据
git reset --hard origin/master

  ```