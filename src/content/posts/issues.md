---
title: 其他我遇到的问题
published: 2026-02-17
pinned: true
description: 各种linux遇到的小问题
tags: [Arch Linux, Installation, Guide, Linux]
category: Tutorial
draft: false
image: ''
---

### Flatpak 应用不吃 设置的fontconfig回退规则

50-user.conf 里一般保留了读取 ~/.fonts.conf 的规则（它不受 XDG_CONFIG_HOME 重定向影响），直接建个软链再全局只读放行即可：

让 Flatpak 既能看到 ~/.fonts.conf，也能跟到它指向的 ~/.config/fontconfig/fonts.conf
ln -s ~/.config/fontconfig/fonts.conf ~/.fonts.conf
flatpak override --user --filesystem=~/.fonts.conf:ro --filesystem=xdg-config/fontconfig:ro
